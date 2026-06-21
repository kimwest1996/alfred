# Alfred

本地 coding agent harness。把模型从一次一答变成有状态、可恢复、可复盘、可评测的执行链。

## 它做什么

- 在当前仓库里排查测试失败、搜索代码结构、提出修改建议
- 用受约束的工具去读文件、改文件、跑命令，而不是自由聊天
- 会话状态持续落盘，中断后 `--resume` 能接着上次继续
- 每次运行产出独立审计工件，支持回溯复盘

## 安装

Python 3.10+，推荐 uv：

```bash
uv sync
```

或直接 pip：

```bash
pip install -e .
```

## 快速开始

拷贝环境变量模板，填上你要用的 provider key：

```bash
cp .env.example .env
```

默认走 DeepSeek，只填 key 就行：

```bash
ALFRED_DEEPSEEK_API_KEY="your-key"
```

启动交互模式：

```bash
uv run alfred
```

直接跑一次性任务：

```bash
uv run alfred "检查 tests/test_auth.py 为什么挂了"
```

## 模型后端

不传 `--provider` 默认 DeepSeek。支持四条 provider 路径：

| provider | 接口 | 默认模型 |
|----------|------|---------|
| deepseek | Anthropic-compatible | deepseek-v4-pro |
| openai | OpenAI-compatible | gpt-5.4 |
| anthropic | Anthropic-compatible | claude-sonnet-4-6 |
| ollama | Ollama | qwen3.5:4b |

显式切换 provider：

```bash
uv run alfred --provider openai
uv run alfred --provider anthropic
uv run alfred --provider ollama --model qwen3.5:4b
```

环境变量统一用 `ALFRED_*` 前缀，详见 `.env.example`。

## 交互命令

| 命令 | 作用 |
|------|------|
| `/help` | 帮助 |
| `/memory` | 查看工作记忆 |
| `/session` | 会话文件路径 |
| `/reset` | 清空会话 |
| `/exit` | 退出 |

## 设计要点

**上下文分层。** 稳定部分固定为前缀做指纹复用，动态部分按变化频次拆段注入。

**分层压缩与预算控制。** 四层瘦身——工具结果入口截断、记忆层写时限额、对话新旧分层、分段预算兜底。用户请求作为锚点永不裁剪。

**结构化会话记忆。** 工具钩子自动写入四字段——任务摘要、最近文件、文件摘要、情景笔记。SHA256 标记新鲜度，写即失效、读即重建。tag 召回，不调模型。

**断点恢复。** 工具步级 checkpoint，记录文件 SHA256 与运行时身份。中断后逐项比对恢复，识别 workspace 漂移，不盲目接续。

**工具受控执行。** 每条调用过参数校验、路径锚定、重复拦截与风险审批。违规返回错误码而非静默拒绝。

零 AI SDK 依赖，四个后端全用手写 HTTP。所有基础设施管理不用 LLM。

## 审批与持久化

高风险操作（shell 执行、文件写入）受审批模式控制：

```bash
--approval ask    # 每次确认（默认）
--approval auto   # 自动放行
--approval never  # 全拒
```

每次运行产出独立审计工件到 `.alfred/runs/<run_id>/`：

- `task_state.json` — 运行状态终结态
- `trace.jsonl` — 事件时间线（追加写，中途崩溃不丢）
- `report.json` — 聚合摘要

## 开发

```bash
uv run pytest tests -q
uv run ruff check alfred tests scripts
```
