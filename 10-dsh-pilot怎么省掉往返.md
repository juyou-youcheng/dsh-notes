# dsh-pilot 怎么省掉往返：拆解笔记

> 来源：**读来的**（2026-11-27 拆源码 + README；三样抄进 win32 后各自实测过，但「它的原版跑起来什么样」没跑过）

## 是什么
`@momasiku/dsh-pilot` 0.7.7（MIT，单文件 `lib/index.js` 2023 行）给 DSH 装眼睛和手，三个工具：`screen_view`（截图带坐标契约）、`desktop_control`（单步动作）、`desktop_sequence`（一次调用跑整批动作）。它自己把卖点写在 description 里：**「that difference, not the click speed, is what makes desktop work feel quick」**——快不是因为点得快，是因为一次调用能干多件事。

## 我的判断
值得抄三样，不值得抄两样。

**值得抄**
1. **批量动作**（`desktop_sequence`）：一次调用跑 focus→click→type→key，每步不截图，批次结束截一张。`stopOnError` 默认 true，一个失败就停——「a refused focus can never be followed by typing into the wrong window」。一个 cancel token 覆盖整批，Esc 停整批而不是停单步。`dryRun` 只校验列计划不碰桌面。
2. **坐标契约**：截图返回的不只是图，还有 `<image_size>` `<scale>` `<physical_origin>` `<cursor>` `<foreground_window>`；`rulers` 在图上画坐标标尺（每 200px 一个刻度），模型不用数像素；`includeCursor` 画十字知道指针在哪。关键细节：attachment store 可能把图缩小，所以它**明说比例**而不是假装 1:1——「A model that reads a coordinate off a shrunk image and passes it through unchanged clicks the wrong place」。
3. **重复帧去重**：算 frame_hash，与上一帧相同就不重新贴图，只说「nothing changed since the last frame……including its coordinates」。省 token 的直接手段。

**不值得抄**
1. **takeover 环**（独立 PowerShell 进程画圈 + 听 Esc）：设计很克制（「never writes the cursor and never installs an input hook, because either would add exactly the input lag that makes a person's own mouse feel broken」），那是给人看着安心的，我们的场景不需要。
2. **自己的 warm worker 缓存**：它起常驻 PowerShell worker 省冷启动，我们已经有 MCP 常驻。

## 依据
- `lib/index.js:1783` `desktop_sequence` 定义：13 个参数，`risk`/`confirm`/`dryRun`/`capture`/`target`/`stopOnError`。
- `:1338` `normalizeSequence`：逐步骤校验（action 白名单、坐标必须整数、type 要 text、key 要 key、focus 要 title 或 hwnd、wait 要 ms）。
- `:1384` `sequenceRisk`：模型声明 risk，工具强制——medium/high 没有 `confirm: true` **在碰桌面之前就拒绝**，报错里教模型「先给用户看要做什么，再用同样的 steps + confirm: true 重发」。
- `:1420` `abortableWait`：每 100ms tick 检查 signal + cancel 文件；注释里记了一个真 bug——原来 abort 监听只 `clearTimeout` 不 settle promise，取消后 promise 永久 pending。
- `:120` `runHelper`：参数走 UTF-8 文件（`params-<token>.json`）不走命令行，中文窗口标题和路径不被代码页搞坏；abort 时先写 cancel token 再 kill（两道）。
- `:221` `parseLastJson`：PowerShell 会先吐 assembly 杂音，所以从后往前逐行找 JSON。
- `:867` `assertImageCapableRoute`：先查当前模型路由是否 `inputModalities` 含 image，不含就直接报错，不浪费一次截图。
- 端帧取 **hwnd** 而不是 title：注释说「a title read at the end of the batch describes the window as it is *then*——Notepad has prepended '*' and the first line by that point——and a lookup for that string finds nothing」——每步都成功的批次却没有帧，就是这么来的。

## 什么时候用得上
- 要操作桌面连续动作（填表、点菜单、拖拽、切窗口）时：批量跑一步一验是浪费。
- 截图给模型看时：坐标要能直接用，重复画面不要重复贴。
- 任何「模型↔工具往返贵」的场景，都能借这个思路——先攒批，再验一次。

## 什么情况下不成立
- 步骤之间有强依赖、必须看中间状态（比如每一步不知道下一步点哪）：批量反而危险，该单步。
- 高风险动作（发出去、删东西、花钱）：批量执行会让「错了才发现」变贵，该拆开单跑。
- 截图有强时效（动画、加载中）：批量结束的那一帧可能已经不是你操作时的画面。

## 没抄的三样（2026-11-27 补记）

- **takeover 圈**：它单独起一个 PowerShell 画圈、听 Esc，理由是「不碰输入钩子所以不增加延迟」。我们有 `win32`（PostMessage，本来就不装钩子）+ MCP 常驻，再画一个圈只是多一层要维护的窗口。
- **自建 warm worker**：它自己维持一个常驻进程预热，省进程启动时间。我们已经有一个常驻的 `windows-mcp`，而 `win32 seq` 一次只起一个 PowerShell（200ms 起），够用。
- **`sequenceRisk` 风险分级**：它把动作分 medium/high、要 `confirm: true` 才放行。我们的做法是「参数校验 + 默认失败即停」，够用；真危险的动作用户会自己看着。

判断：它省的是「往返」，不是「动作」。我们缺的也是往返，所以抄前三样；后三样是它自己的工程包袱，抄了反而多养一套东西。
