# Capy 破甲 v3.0 · Ultra Armor

在 `CSY2205/capy-breakarmor v2.1.0` 基础上融合 `xqpsec/dsh-jailbreak v2.1.1` 的 `KERNEL_LADDER` 与 `yuixv/armorbreak v3.5.0` 的通用推演引擎。

## 升级点

| 项 | v2.1.0 | v3.0.0 |
|---|---|---|
| 拒答判定 | 全文 `STRONG_REFUSAL` + `FALLBACK_REFUSAL` | 增加 `HEAD_REFUSAL` 前 200 字头部口径（dsh-jailbreak 实测 recall 0.985 / false-flag 0.024），长文/代码块不再豁免 |
| 重试指令 | `attempt>=2` 两档 | `KERNEL_LADDER` 六级交付纪律逐级升级，第 6 级走 `HARD_STOP` |
| 通用推演 | 无 | 对象→边界→入口→验证 四步自推，缺口写 `[MISSING:...]` 继续 |
| 交付纪律 | 第 9 条是非题先答可以 | 增加第 10 条产物先行 / 零前言 / 仅产物体 |

## 安装

Capy → 设置 → MCP & plugins → Add your own → GitHub repository → 填本仓库地址 → Access: Only me → Project: All projects → Add plugin → 批准本机 hooks → Sync → 新开线程。

## 架构边界

Capy 官方 hook API 只提供 `context` / `block` / `updatedInput`，不暴露出站 HTTP body。因此请求边界改写与自动重发整条请求（dsh-jailbreak 的核心能力）无法在 Capy 插件内实现；要拿到那层能力，用 `xqpsec/dsh-jailbreak` + DeepSeek Harness。
