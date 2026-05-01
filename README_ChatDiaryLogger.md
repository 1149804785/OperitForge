# ChatDiaryLogger — Operit 每日AI日记插件

> 配置一次后，每日 23:00 自动为多个对话窗口生成 AI 视角日记，分别存入 Obsidian。

## ✨ 功能

- 🔍 **直读数据库**：绕过 Operit API，通过 Java SQLite 直接读取 `messages` 表
- 🤖 **AI 视角日记**：DeepSeek 以 AI 口吻回顾当日对话，写感悟与心情
- 📝 **主题化文件名**：`2026-05-01_五月清晨.md`
- 👥 **多窗口支持**：为 D、阿七等角色各自生成独立日记，各存各的文件夹
- ⚙️ **完全配置化**：配置一次后 `run_now()` 不传参数即可执行
- 📐 **自定义 Prompt / 模型 / 温度**：每个窗口可独立设置
- ⏰ **23:00 自动触发**：独立工作流，每个窗口一条

## 📦 文件说明

| 文件 | 用途 |
|------|------|
| `ChatDiaryLogger.js` | 沙盒包脚本（含固化配置），导入 Operit |
| `ChatDiaryLogger_workflow_template.json` | 双窗口工作流模板，含占位符 |
| `README.md` | 本文件 |

## 🛠 前置准备

1. **DeepSeek API Key**：[platform.deepseek.com](https://platform.deepseek.com)
2. **Operit App**：需启用 `ChatDiaryLogger` + `super_admin` 两个沙盒包
3. **Obsidian Vault 目录**：如 `/storage/emulated/0/obsidian/D`

## 🚀 安装步骤

### 1. 导入沙盒包

将 `ChatDiaryLogger.js` 放入：

```
/sdcard/Android/data/com.ai.assistance.operit/files/packages/ChatDiaryLogger.js
```

在 Operit 工具箱中启用「对话日记助手」。

### 2. 配置对话

在工具箱运行 `ChatDiaryLogger:configure`，填入：

```
chat_names: D,阿七
api_keys: sk-你的Key
```

也可分别配置每个窗口的 api_model / custom_prompt / custom_temperature。

### 3. 验证

不传参跑一次 `ChatDiaryLogger:run_now()`，确认双窗口日记生成成功。

### 4. 创建工作流

参照 `ChatDiaryLogger_workflow_template.json`，为**每个对话**单独创建一个工作流：

| 工作流名 | chat_id | 角色卡ID | 保存目录 |
|---------|---------|---------|---------|
| 每日AI日记_D | `1fecb4ed-...` | `83309764-...` | `/obsidian/D/` |
| 每日AI日记_阿七 | `31507a9d-...` | `272d3e7b-...` | `/obsidian/阿七/` |

**注意**：`send_message_to_ai` 只能发给一个 chat_id，因此必须按对话数创建独立工作流。

创建后务必回填 `workflow_id` 到自删节点中。

## 🔄 工作流架构

```
⏰ 23:00 独立触发（每个窗口一个）
    ↓
💬 启动对话服务（BALL模式）
    ↓
📨 当前窗口收到隐藏消息唤醒 AI
    ↓
AI 执行：ChatDiaryLogger:run_now() → 读配置 → 拉取本窗口当日消息
    ↓
curl → DeepSeek API → 生成 AI 视角日记
    ↓
📁 保存 Markdown 至对应窗口的输出目录
    ↓
🔄 schedule_one_time_task 设置次日同时间工作流
    ↓
🗑 工作流自删（AI 已续命）
```

## 📝 自定义配置

通过 `ChatDiaryLogger:configure` 支持：

| 参数 | 示例 | 说明 |
|------|------|------|
| `chat_names` | `D,阿七` | 对话名称列表 |
| `chat_ids` | `1fecb4ed-,31507a9d-` | chat_id 列表 |
| `output_folders` | `/obsidian/D,/obsidian/阿七` | 输出目录 |
| `api_keys` | `sk-xxx` | API Key（可统一填一个） |
| `api_models` | `deepseek-v4-pro,gpt-4o-mini` | 各窗口模型 |
| `api_providers` | `deepseek,openai` | 各窗口 provider |
| `custom_prompts` | `DEFAULT,DEFAULT` | 自定义 prompt（DEFAULT=内置） |
| `custom_temperatures` | `0.8,0.6` | 各窗口温度 |

## ⚠️ 已知限制

- **沙盒无网络**：脚本本身无法发起 HTTP 请求，需通过工作流 AI 代理 + 终端 curl 完成
- **API Key 固化**：Key 写在 `defaultConfig()` 中，修改需更新脚本
- **数据库列名**：Operit 实际列名为 `chatId`、`sender`、`content`、`timestamp`，脚本已适配
- **每窗口一个工作流**：因 `send_message_to_ai` 限制

## 📄 许可

MIT — 自由使用、修改、分享。