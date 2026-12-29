# IG5 v1.6.0 速查表（DSH / DeepSeek Harness）

> 整理自 O站帖子 https://openorigin.link/msg?id=995（作者 Yuki），IG5-1.6.0 适配 DSH 0.4.0.rc.2。

## 安装

1. DSH 版本 `>=0.2.0-rc.1 <0.3.0-0`，先启动过一次 DSH。
2. 完整解压 `IG5-1.6.0-Windows-x64-portable.zip` 到纯英文无空格路径（如 `D:\Tools\IG5-1.6.0`）。
3. 双击 `install.bat`（或 `& .\plugin\install.ps1`），等 5–10 分钟，看到 `[OK] Setup complete!`，**别中途关黑窗**。
4. DSH 重启后依次发：

| 命令 | 作用 |
|---|---|
| `/ig5 engines` | 确认 Ghidra 12.1.4 + x64dbg 就绪 |
| `/ig5 toolset full` | 工具面 Core 8 → Full 44（只对当前会话生效，新会话要重发） |

## 命令 vs 技能

| 类型 | 例子 | 说明 |
|---|---|---|
| 宿主斜杠命令 | `/ig5 open` `/ig5 status` `/ig5 toolset full` `/ig5 deobfuscate` `/ig5 export` | 发送即执行，不耗模型轮次 |
| 原生技能（8 个） | `/ig5-triage` `/ig5-debug-live` `/ig5-deep-dive` `/ig5-patch-and-sign` | 自动带防错纪律和验收清单 |

## 四阶段话术

### 阶段 1 · 静态查壳与脱壳

```text
/ig5 open --engine ghidra C:\lab\sample.exe
```

```text
/ig5-triage 请检查当前样本是否加壳。如果是 UPX/ASPack 等压缩壳，优先用 Unicorn 离线仿真 W->X 脱壳并重建 .ig5iat；如果是 PyInstaller/ASAR 容器，直接静态解包；如果是 VMP/SP 强壳，请在隔离环境下挂 scyllahide-vmp-sp 设页执行断点，遇 SEH/VEH 异常用 unhandled 透传，到 OEP 后 dump_mem 导出 -rebuilt.bin 并重新打开。
```

### 阶段 2 · 去混淆与去虚拟化

```text
/ig5 deobfuscate --engine ghidra 0x140001800 C:\lab\sample-rebuilt.bin
```

```text
/ig5-deep-dive 请结合双栏反编译和 CFG 分析 0x140001800 的控制流平坦化与 MBA 混淆；若存在损坏跳转表，先 preview 再修复。如果函数内部进入 VM 虚拟化逻辑，请先跑 Mergen 静态提升（initial_flags="0x200", max_blocks=512）并如实汇报 211/411/503 诊断；若静态提升受限，请改用 x64dbg fast_trace=true 录制轨迹并用 ig5_recovery 切分 Handler。
```

### 阶段 3 · PE 精准修补与导出

```text
/ig5-patch-and-sign 请先用 ig5_workspace 建立补丁调查任务并保存目标函数的 dossier 卷宗；读取 0x14000243A 原始字节并核对静态 VA 与文件偏移；带 expected 前置校验写入补丁字节，再用 ig5_export_diff 导出修补后的 PE 副本和逐字节差异报告。
```

```text
/ig5 export --engine ghidra C:\lab\sample-rebuilt.bin
```

### 阶段 4 · 闭环验证

```text
请对刚才导出的修补后 PE 重新执行 /ig5 open 静态重载，核对目标函数伪代码与 CFG；用 Unicorn 仿真或在隔离环境跑一次回归验证；然后演练一次 ig5_undo 回滚再恢复，最后输出原件与导出成品的真实 SHA-256 以及已知未覆盖边界。
```

## 10 标签工作台（先盯 5 个核心）

- 熵光谱与指纹 (scan)
- 智能脱壳与解包 (unpack)
- 动态调试 (x64dbg) (runtime)
- 函数/双栏/ImHex (funcs)
- 补丁审计与回滚 (patches)

顶部快捷栏：一键载入样本 / 快速 EA 跳转 / 关闭会话 / 「🔓 解除额度限制」/ 一键导出补丁 / 「↩ 立即撤销上一步修改 (ig5_undo)」

## 四大坑

1. `install.bat` 跑到一半关黑窗 → DSH 里 `/ig5` 没反应，重跑直到 `[OK] Setup complete!`
2. `ig5_dbg` / `ig5_patch_bytes` 被直接拒绝不弹审批 → 发 `/permission workspace-write`
3. 提示 20 次共享额度上限 → 点「🔓 解除额度限制」或 `ig5_profile collaboration={action:"clear"}`
4. Mergen 提升永远返回 `status=partial`、`wholeBinaryVerified=false`；诊断 211/411/503 说明还有未闭合路径；`ig5_switch_repair` 的 apply 不在 `ig5_undo` 范围内，先 preview

## FAQ 要点

- `/ig5 toolset full` 不持久，每次新会话首句重发
- 改坏东西 → `ig5_undo` 回滚；原样本只读，操作记录在 approvals.jsonl
- Windows 错误 4551 = 智能应用控制拦截未签名 exe，别硬绕
- 卸载：`uninstall.bat` 或 `plugin/uninstall.ps1`