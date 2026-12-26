# dsh-wsl-ssh-agent

> **DSH 0.4.0-alpha.2：** 已适配 DeepSeek Harness `0.4.0-alpha.2`（`engines.dsh: ^0.4.0-alpha.2`）。
> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。推荐 `KIT_SET=daily` | `llm` | `github` | `full`。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。


DeepSeek Harness 插件：提示如何把 Windows OpenSSH agent 转发进 WSL（不导出密钥）。

配套 **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**。

[English → README.md](./README.md)

## 在套件里的位置

诊断 WSL SSH agent 套接字和 npiperelay 桥。不打印密钥内容。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["ssh_agent_hint"] --> ssh["agent 套接字与 npiperelay"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（full）。不要把那份总表抄进本 README。


## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-ssh-agent` **0.2.0** |
| **最低 dsh** | ≥ **0.4.0-alpha.2**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.0-alpha.2`**）— 套件唯一真源 |
| **套件档位** | `full` 或单独安装 |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

## 安装

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-ssh-agent
```

重启 `dsh web` 并开**新**会话。工具名：`ssh_agent_hint`。

## 许可

MIT
