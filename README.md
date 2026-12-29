# 零基础保姆级实战：用无限五代 IG5 v1.6.0（已更新适配 dsh 0.4.0.rc.2）跑通脱壳、去虚拟化与 PE 修补

- 来源：O站（OpenOrigin） https://openorigin.link/msg?id=995
- 作者：Yuki（Lv4）
- 首次发布：2026-12-09 23:44 ｜ 内容更新：2026-12-29 23:05
- 浏览：750 ｜ 需求等级：Lv1 及以上
- 标签：脱壳
- 附件：IG5-1.6.0-dsh0.4.0-rc.2.zip（ZIP，421.06 MiB，6 次下载，压缩包首次下载 1 O币）

> 摘要：免商业 IDA、双击 install.bat 即用！专为 DeepSeek Harness（DSH）新手打造的无限五代 IG5 v1.6.0 超详细闭环教程：从 11 个基础术语、10 标签工作台认路、三类保护分型，到脱壳、Mergen/轨迹去虚、expected 防误写 PE 修补导出与回滚签收，附 5 张高清速查图、可直接复制的话术与 6 大翻车急救方案。

---

## 正文


## 安装包下载

- [IG5 v1.6.0（适配 DSH 0.4.0.rc.2，O站附件）](https://github.com/opusmm/ig5-v1.6.0-guide/releases/tag/v1.6.0) — `IG5-1.6.0-dsh0.4.0-rc.2.zip`，421.06 MiB
- [IG5 v1.7.0（上游最新版）](https://github.com/opusmm/ig5-v1.6.0-guide/releases/tag/v1.7.0) — `IG5-1.7.0-Windows-x64-portable.zip`，414.75 MiB

---

## 目录

- [一、DSH 一键安装与 10 标签工作台速览](#一dsh-一键安装与-10-标签工作台速览)
  - [1.1 安装前两件必做小事](#11-安装前两件必做小事)
  - [1.2 双击安装与冷启动校验](#12-双击安装与冷启动校验)
  - [1.3 认识 DSH 右侧的 10 标签 Pro RE IDE 工作台](#13-认识-dsh-右侧的-10-标签-pro-re-ide-工作台)
- [二、DSH 斜杠命令与 8 大原生技能速查](#二dsh-斜杠命令与-8-大原生技能速查)
- [三、DSH 四阶段闭环实操：照抄话术就能跑通](#三dsh-四阶段闭环实操照抄话术就能跑通)
  - [阶段 1 · 静态查壳与脱壳](#阶段-1--静态查壳与脱壳先离线仿真强壳切无头-x64dbg)
  - [阶段 2 · 去混淆与去虚拟化](#阶段-2--去混淆与去虚拟化cffmba--mergen-提升--高速轨迹)
  - [阶段 3 · PE 精准修补与导出](#阶段-3--pe-精准修补与导出expected-防误写--独立导出)
  - [阶段 4 · 闭环验证、回滚演练与双栏实录](#阶段-4--闭环验证回滚演练与双栏实录)
- [四、DSH 专属 4 大高频排坑](#四dsh-专属-4-大高频排坑遇到直接照做)
- [五、DSH 实操高频问题（FAQ）](#五dsh-实操高频问题faq)
- [附件下载](#附件下载-1)

> 配套速查表：[CHEATSHEET.md](./CHEATSHEET.md)

---


很多新手把 无限五代 IG5 v1.6.0 装进 DeepSeek Harness（DSH）以后，最容易卡在下面这四个地方：

- **安装黑窗等不及直接叉掉**：install.bat 要做全量 SHA-256 校验与双引擎部署（约 5–10 分钟），中途关窗导致 DSH 启动后找不到插件。
- **盯着聊天框不知道怎么开口**：以为要自己手敲一堆复杂 JSON 参数，其实 DSH 原生支持 `/ig5 *` 斜杠命令和 8 个 `/ig5-*` 技能，照抄几句中文就能全自动跑通。
- **右侧 10 个工作台标签眼花缭乱**：不知道脱壳看哪一页、去混淆看哪一页、补丁回滚点哪个按钮。
- **遇到权限拦截或额度锁死就重开会话**：其实一句 `/permission workspace-write` 或点一下工作台「🔓 解除额度限制」就能原地恢复。

在 DeepSeek Harness（DSH）里用 IG5，正确姿势是「左手聊天框发斜杠命令和中文指令，右手 10 标签 Pro RE IDE 工作台实时盯证据、点回滚」。

这篇教程专为 DSH 桌面端新手编写，全程基于 IG5-1.6.0-Windows-x64-portable.zip 与 DSH v0.2.2-rc.5 实测界面和源码核验，带你从零跑通 安装自检 → 查壳脱壳 → 去混淆/去虚拟化 → PE 修补导出 → 闭环验证与回滚 完整流程。

> 重要｜合规与安全前提：本教程仅用于 自有软件、开源靶场或已获明确书面授权的目标。面对未知二进制，优先使用 IG5 内置 Unicorn 离线仿真（不执行宿主机进程），动态调试一律在隔离虚拟机内进行。

## 一、DSH 一键安装与 10 标签工作台速览

### 1.1 安装前两件必做小事

1. **确认 DSH 版本并先启动过一次**：IG5 v1.6.0 声明兼容 DeepSeek Harness >=0.2.0-rc.1 <0.3.0-0（已实测 v0.2.2-rc.5）。请务必先打开过一次 DSH，让系统自动初始化 `%USERPROFILE%\.dsh\profiles` 目录。
2. **解压到纯英文无空格路径**：把 IG5-1.6.0-Windows-x64-portable.zip 完整解压（例如 `D:\Tools\IG5-1.6.0`），确保根目录保留 `install.bat`、`plugin/` 和 `manifest.json`，不要单独删减 `plugin/runtimes/`。

### 1.2 双击安装与冷启动校验

直接双击根目录的 `install.bat`（或在解压根目录 PowerShell 执行 `& .\plugin\install.ps1`）：

- 脚本会自动关闭运行中的 DeepSeek Harness.exe，使用 C# 多核并行校验 4,700+ 个文件 SHA-256，部署 Ghidra 12.1.4 + x64dbg + Unicorn + Mergen 运行时，并自动重新拉起 DSH。
- **切勿中途关闭黑色命令行窗口！** 完整安装大约需要 5–10 分钟，看到 `[OK] Setup complete!` 且 DSH 自动重启后再开始操作。

DSH 启动后，在聊天框里依次发这两条命令完成开机体检：

```text
/ig5 engines
/ig5 toolset full
```

- `/ig5 engines`：确认内置 Ghidra 12.1.4 与 x64dbg 就绪（无需本机商业 IDA）。
- `/ig5 toolset full`：把当前会话工具面从默认 Core 8 展开到 Full 44。在 DSH 里整场保持 Full 44 不来回切换，可以获得 94%–97% 的 KV Prefix Cache 命中率，响应更快更省流。

### 1.3 认识 DSH 右侧的 10 标签 Pro RE IDE 工作台

IG5 在 DSH 里以 Cordis 原生插件形式运行，零进程转发开销。新手不需要一次记全 10 个标签页，按四阶段闭环 **先盯住标色的 5 个核心标签**就够了：

- **顶部快捷栏**（不用打字直接点）：一键载入样本、快速 EA 跳转、关闭会话、「🔓 解除额度限制」、一键导出补丁与「↩ 立即撤销上一步修改 (ig5_undo)」。
- **核心 5 标签**：熵光谱与指纹 (scan)、智能脱壳与解包 (unpack)、动态调试 (x64dbg) (runtime)、函数/双栏/ImHex (funcs)、补丁审计与回滚 (patches)。

## 二、DSH 斜杠命令与 8 大原生技能速查

在 DSH 里操控 IG5，**不要自己手写 JSON 工具调用**。记住「斜杠命令直通宿主 + 8 大技能挂载工作流」就够了：

> 技巧｜什么时候用 `/ig5 xxx`，什么时候用 `/ig5-xxx`？
> - 带空格的 `/ig5 open`、`/ig5 status`、`/ig5 toolset full`、`/ig5 deobfuscate`、`/ig5 export` 是 DSH 宿主斜杠命令，发送后立刻执行，不消耗模型思考轮次。
> - 带短横线的 `/ig5-triage`、`/ig5-debug-live`、`/ig5-deep-dive`、`/ig5-patch-and-sign` 是原生工作流技能，会自动给模型装上完整的防错纪律和验收清单。

## 三、DSH 四阶段闭环实操：照抄话术就能跑通

下面把 脱壳 → 去混淆/去虚拟化 → PE 修补导出 → 闭环验证 拆成 4 个阶段，每阶段直接给你可复制到 DSH 聊天框的指令/话术，以及工作台该看哪一页：

### 阶段 1 · 静态查壳与脱壳（先离线仿真，强壳切无头 x64dbg）

1. 在 DSH 聊天框发送：

```text
/ig5 open --engine ghidra C:\lab\sample.exe
```

这一步只做静态解析，绝不会运行样本。接着发送：

```text
/ig5-triage 请检查当前样本是否加壳。如果是 UPX/ASPack 等压缩壳，优先用 Unicorn 离线仿真 W->X 脱壳并重建 .ig5iat；如果是 PyInstaller/ASAR 容器，直接静态解包；如果是 VMP/SP 强壳，请在隔离环境下挂 scyllahide-vmp-sp 设页执行断点，遇 SEH/VEH 异常用 unhandled 透传，到 OEP 后 dump_mem 导出 -rebuilt.bin 并重新打开。
```

2. 去右侧工作台核对：
   - 点「熵光谱与指纹」标签：看节段熵光谱条（红区高熵 > 7.0 且导入表极少通常是壳）和 packing 判定（plain / suspected / protected / packed）。
   - 点「智能脱壳与解包」标签：查看 Unpack Studio 产出的脱壳文件与 `.ig5iat` 状态。
   - 强壳动调时点「动态调试 (x64dbg)」标签：可以直接看到寄存器矩阵、Start / Cont / StepOver / StepIn / Bpt / Regs / Stop 控制状态和 64 MiB Dump 结果。

### 阶段 2 · 去混淆与去虚拟化（CFF/MBA + Mergen 提升 / 高速轨迹）

拿到脱壳后的 `sample-rebuilt.bin`（或未加壳但被混淆的样本）后，定位到关键函数地址（例如 `0x140001800`）：

1. 在 DSH 聊天框发送：

```text
/ig5 deobfuscate --engine ghidra 0x140001800 C:\lab\sample-rebuilt.bin
```

再发一句深度分析指令：

```text
/ig5-deep-dive 请结合双栏反编译和 CFG 分析 0x140001800 的控制流平坦化与 MBA 混淆；若存在损坏跳转表，先 preview 再修复。如果函数内部进入 VM 虚拟化逻辑，请先跑 Mergen 静态提升（initial_flags="0x200", max_blocks=512）并如实汇报 211/411/503 诊断；若静态提升受限，请改用 x64dbg fast_trace=true 录制轨迹并用 ig5_recovery 切分 Handler。
```

2. 去右侧工作台核对：
   - 点「函数/双栏/ImHex」标签，顶部子页可以在 双栏 (C+ASM)、双栏 (C+CFG)、Ghidra p-code 和 十六进制 (ImHex) 之间无缝切换。
   - 看懂双栏联动：在 双栏 (C+ASM) 里点左边一行 C 伪代码，右边彩色 x64 汇编自动同步高亮；在 双栏 (C+CFG) 里可以拖拽缩放 SVG 基本块拓扑图，一眼看出平坦化是否已折叠干净。

### 阶段 3 · PE 精准修补与导出（expected 防误写 + 独立导出）

确认目标修补点（例如 `0x14000243A`）后，**千万别手动拿十六进制编辑器改原件**，直接用 `/ig5-patch-and-sign` 技能走全自动护栏流程：

1. 在 DSH 聊天框发送：

```text
/ig5-patch-and-sign 请先用 ig5_workspace 建立补丁调查任务并保存目标函数的 dossier 卷宗；读取 0x14000243A 原始字节并核对静态 VA 与文件偏移；带 expected 前置校验写入补丁字节，再用 ig5_export_diff 导出修补后的 PE 副本和逐字节差异报告。
```

也可以在补丁写入后，随时在聊天框发宿主斜杠命令一键导出：

```text
/ig5 export --engine ghidra C:\lab\sample-rebuilt.bin
```

2. 去右侧工作台核对：
   - 点「调查状态」标签：确认任务账本和改前 dossier 快照已保存。
   - 点「补丁审计与回滚」标签：逐条核对修改地址（EA）、文件偏移、修改前字节与修改后字节，确认原文件纹丝未动。

### 阶段 4 · 闭环验证、回滚演练与双栏实录

1. 在 DSH 聊天框发送：

```text
请对刚才导出的修补后 PE 重新执行 /ig5 open 静态重载，核对目标函数伪代码与 CFG；用 Unicorn 仿真或在隔离环境跑一次回归验证；然后演练一次 ig5_undo 回滚再恢复，最后输出原件与导出成品的真实 SHA-256 以及已知未覆盖边界。
```

2. 去右侧工作台核对：
   - 可以在「补丁审计与回滚」标签直接点「立即撤销上一步修改 (ig5_undo)」按钮体验一键回滚，再回到「函数/双栏/ImHex」验证字节是否恢复原貌。

下面这张深色双栏实录卡，直观展示了 左手 DSH 对话框发指令、右手 10 标签工作台看证据 的完整同步过程：

## 四、DSH 专属 4 大高频排坑（遇到直接照做）

> 注意｜坑 1：install.bat 跑了一半关掉黑窗，导致 DSH 里打 `/ig5` 没反应
> install.bat 会对 4,700+ 文件做全量 SHA-256 校验并注册 Profile，通常需要 5–10 分钟。如果中途误关，直接重新双击 install.bat 跑完直到出现 `[OK] Setup complete!` 即可；若曾装过旧版，更新后请冷启动 DSH。

> 注意｜坑 2：旧版配置下调用 ig5_dbg 或 ig5_patch_bytes 被直接拒绝、不弹审批框
> IG5 v1.5+/v1.6.0 默认启用 `approvalMode="auto"` 全自动免审批直连。如果你手动切过严格模式（`approvalMode="strict"`），同时 DSH 又开着完全权限把弹窗设成了 never，就会触发拒绝。解决方法：在 DSH 聊天框发一句 `/permission workspace-write`（或在输入框旁切到「工作区内修改」档位）即可正常弹窗审批。

> 注意｜坑 3：长程逆向或子代理协作时提示触发 20 次共享额度上限
> IG5 v1.6.0 默认已为无限共享额度（Unlimited）。如果你在旧任务里误开启过调用上限，不需要重开 DSH 会话——直接在工作台点「🔓 解除额度限制」，或在聊天框让 AI 执行 `ig5_profile collaboration={action:"clear"}` 即可原地解锁。

> 注意｜坑 4：把 Mergen 提升退出码 0 或外层脱壳成功当成“VMP 全程序已恢复”
> IG5 官方明确标注：`ig5_ir level=lift` 固定返回 `status=partial` 和 `wholeBinaryVerified=false`；如果诊断出现 211（未知控制目标）、411（未知写入）或 503（块数封口），说明仍有未闭合路径。另外，`ig5_switch_repair` 的 apply 不在 `ig5_undo` 回滚范围内，修复跳转表前务必先 preview。

## 五、DSH 实操高频问题（FAQ）

**Q1：在 DSH 里每次新开对话，都要重新发 `/ig5 toolset full` 吗？**

是的。为了控制默认上下文开销，`/ig5 toolset full` 的作用域绑定在当前 Agent 会话且不持久化。建议每次进入逆向会话的第一句话就发 `/ig5 toolset full`，整场保持不变还能吃满 DSH 的 94%–97% KV 缓存命中率。

**Q2：我不小心改坏了工作台里的函数名或补丁，怎么撤销？**

直接点工作台「补丁审计与回滚」页的「立即撤销上一步修改 (ig5_undo)」，或在 DSH 聊天框发「帮我执行 ig5_undo 回滚上一步并重新核对字节」。同时所有操作都记录在 approvals.jsonl 里，且原样本文件始终只读不会被覆盖。

**Q3：DSH 跑着跑着弹出 Windows 错误 4551，拦住了 headless.exe 或 SLEIGH 怎么办？**

这是 Windows 智能应用控制（代码完整性策略）拦截未签名开源可执行文件的常见提示。请不要靠改名或乱拷系统目录强行绕过，建议在专门用于逆向研究的隔离测试机或虚拟机中按合规方式配置好测试环境再运行。

**Q4：以后想卸载 IG5，会弄乱我原来的 DSH 配置吗？**

不会。解压目录自带 uninstall.bat（及 plugin/uninstall.ps1），双击即可干净卸载插件并清理注册项；你的个人分析项目和 DSH 其他插件不会受影响。

---

如果你在 DSH 里跑某一步时遇到具体报错，或者不确定某个样本该走 Unpack Studio 还是 x64dbg 动调，欢迎把 `/ig5 status` 或 ig5_scan 的脱敏摘要发在评论区一起排查！

## 附件下载 (1)

- IG5-1.6.0-dsh0.4.0-rc.2.zip — ZIP，421.06 MiB，6 次下载
- 压缩包首次下载 1 O币（永久解锁）· MD / TXT 免费
- 下载链接：https://openorigin.link/attachment?id=50166be58e9b379e284ef4fa79980bdd&dl=1