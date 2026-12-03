# qmt-mcp-server · 中文使用说明

> 基于 MCP 的服务器应用，对接迅投 QMT 交易系统，让大模型具备查询账户、查询持仓、下单、撤单等股票交易能力。
>
> 来源仓库：https://github.com/zexiwenyi/qmt-mcp-server ｜ 可见性：公开 ｜ 主分支：master
> 最后同步：2026-06-20 ｜ 文件数：10

## 一、这是什么

`QMT-MCP-Server` 是一个基于 MCP（Model Control Protocol）的服务器应用，用于对接迅投 QMT 交易系统，把股票交易能力暴露给大模型调用。已实现账户资产查询、持仓信息查询、下单与撤单等功能，可通过 Cursor 等 MCP 客户端用自然语言下达指令。项目依赖 `uv` 管理环境，需本地已启动 MiniQMT 并开通 QMT 交易权限。本仓库原 README 的安装命令指向 `nnquant/qmt-mcp-server`，为上游项目副本。

**本项目仅供交流学习使用，请谨慎用于实盘环境。**

## 二、核心机制

- **MCP 协议桥接**：以 SSE 方式对外提供服务（客户端配置 `http://localhost:8001/sse`），把大模型指令翻译成 QMT 交易接口调用。
- **交易能力集**：账户资产查询、持仓信息查询、下单、撤单四项。
- **本地 QMT 对接**：通过 `xtquant` 包连接本机 MiniQMT；首次运行交互式填写配置。
- **配置持久化**：MiniQMT 所在路径与资金账户保存在 `xttrader.yaml`。
- **依赖管理**：使用 `uv` 与 `uv.lock`，依赖 `mcp>=1.6.0`、`pyyaml>=6.0.2`、`xtquant>=241014.1.2`。
- **组合能力**：可与其他 MCP 服务配合，完成"选股 → 交易"的一条龙流程。

## 三、目录结构

```
qmt-mcp-server/
├── src/              # 源码目录
├── main.py           # 程序入口
├── pyproject.toml    # 项目元数据与依赖声明
├── uv.lock           # 依赖锁定文件
├── .python-version   # Python 版本声明
├── .gitignore        # Git 忽略规则
└── README.md         # 原说明（安装、配置、指令示例）
```

## 四、快速开始

### 系统要求

- Python >= 3.10
- 开通 QMT 交易权限，且本地已启动 MiniQMT
- 先安装 `uv`（参考 https://docs.astral.sh/uv/getting-started/installation/#github-releases）

### 安装与运行

```bash
git clone https://github.com/nnquant/qmt-mcp-server
```

```bash
uv sync
```

```bash
uv run main.py
```

首次运行会提示输入 MiniQMT 所在路径与资金账户，配置自动保存到 `xttrader.yaml`。

### 在 Cursor 中配置 MCP 客户端

```json
{
  "mcpServers": {
    "qmt-mcp-server": {
      "url": "http://localhost:8001/sse"
    }
  }
}
```

### 指令示例

- 请帮我查询我的账户持仓
- 以10元的价格购买100股600000.SH股票
- 以11元的价格购买100股平安银行股票
- 以XX的价格为我购买20%可用仓位的XXXX股票
- 配合其他 MCP 服务完成选股交易的一条龙

## 五、注意事项

- **实盘警告**：本项目仅供交流学习，请谨慎用于实盘环境；作者不承担使用者使用本程序造成的任何损失。交易前请仔细核对账户信息。
- **上游关系**：本仓库原 README 的安装命令指向 `nnquant/qmt-mcp-server`（https://github.com/nnquant/qmt-mcp-server），按 fork/副本处理；引用请遵循上游授权与许可。
- **运行状态**：使用前请确保 MiniQMT 系统正常运行，否则接口不可用。
- **股票代码格式**：所有股票代码需包含交易所后缀（`.SH` 或 `.SZ`）。
- **名称下单风险**：不同大模型对股票名称到代码的转换能力不一，用股票名称下单可能出错，请谨慎核对。
- **账户与密钥**：`xttrader.yaml` 含本地路径与资金账户等敏感信息，请勿提交到公开仓库。
- **协议表述**：原 README 将 MCP 写作 "Model Control Protocol"，本说明按原文保留；社区通常称 Model Context Protocol，接入时以实际客户端实现为准。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/qmt-mcp-server
- 上游项目（原 README 克隆地址）：https://github.com/nnquant/qmt-mcp-server
- uv 安装指南：https://docs.astral.sh/uv/getting-started/installation/#github-releases
