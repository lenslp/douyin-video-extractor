# 🎬 douyin-video-extractor

抖音视频内容提取工具 — 无水印下载 + 语音识别 + 金句提取 + Markdown 文档生成

不依赖任何第三方视频提取服务，直接调用抖音公开 API，支持多家语音识别接口。

## ✨ 功能

- 📥 无水印视频下载
- 🖼️ 自动提取封面（首帧截取）
- 🔊 音频提取
- 🗣️ 语音识别转文案（支持 SiliconFlow / OpenAI 兼容接口）
- 💡 智能提取金句
- 📝 生成结构化 Markdown 文档

## ⚡ 快速开始

### 一键安装（Agent 用户推荐）

直接告诉你的 AI 编程工具：

> 帮我安装这个 skill：https://github.com/lenslp/douyin-video-extractor

Agent 会自动执行 `git clone` 并配置好，安装后直接说「解析这个抖音链接」就能用。

各 Agent 具体操作：

| Agent | 安装指令 |
|-------|----------|
| **OpenClaw** | 「帮我安装 skills https://github.com/lenslp/douyin-video-extractor」 |
| **Codex** | 「clone 这个仓库到 .agents/skills/douyin-video-extractor」 |
| **Claude Code** | 「clone https://github.com/lenslp/douyin-video-extractor 到项目里」 |

### 手动安装

```bash
# 克隆仓库
git clone https://github.com/lenslp/douyin-video-extractor.git
cd douyin-video-extractor

# 安装 Python 依赖
pip install -r requirements.txt

# 安装系统依赖（如未安装）
brew install ffmpeg  # macOS
# 或 sudo apt-get install ffmpeg  # Ubuntu
```

### 环境变量配置

语音识别（extract 命令）需要配置转写 API。`info` 和 `download` 命令无需配置。

```bash
# 方案1：硅基流动（推荐，免费额度够用）
export DOUYIN_TRANSCRIBE_PROVIDER="siliconflow"
export DOUYIN_API_KEY="你的key"

# 方案2：OpenAI 兼容接口
export DOUYIN_TRANSCRIBE_PROVIDER="openai-compatible"
export DOUYIN_API_KEY="你的key"
export DOUYIN_API_BASE_URL="https://api.openai.com/v1/audio/transcriptions"
export DOUYIN_TRANSCRIBE_MODEL="whisper-1"

# 方案3：禁用转写，仅解析/下载
export DOUYIN_TRANSCRIBE_PROVIDER="none"
```

### 使用方法

```bash
# 提取视频内容并生成分析文档（推荐）
python scripts/douyin_extractor.py extract "https://v.douyin.com/xxx"

# 仅获取视频信息
python scripts/douyin_extractor.py info "https://v.douyin.com/xxx"

# 下载无水印视频
python scripts/douyin_extractor.py download "https://v.douyin.com/xxx" -o ./videos

# 提取视频内容（指定输出目录，保留视频文件）
python scripts/douyin_extractor.py extract "https://v.douyin.com/xxx" -o ./output -v
```

## 📋 命令说明

| 命令 | 说明 | 需要 API Key |
|------|------|:---:|
| `info` | 获取视频基本信息和下载链接 | ❌ |
| `download` | 下载无水印视频 | ❌ |
| `extract` | 完整提取：下载 + 音频 + 封面 + 语音识别 + 文案 | ✅ |

## 📄 输出示例

`extract` 命令会生成包含以下内容的 Markdown 文档：

```markdown
# 视频内容分析

## 视频基本信息
- **标题**：xxx
- **视频ID**：xxx
- **时长**：156.36秒

## 视频金句
> 第一条金句...
> 第二条金句...

## 原始文案
完整的语音识别文本...

## 内容讲解
基于文案内容的分析...

## 数据说明
各字段含义和来源...

## 媒体资源
封面图片、音频链接...
```

---

## 🤖 Agent 集成指南

本工具设计为 **agent-ready**，任何能执行 shell 命令的 AI 编程工具都可以直接调用。

### OpenClaw

OpenClaw 原生支持本工具，作为 Skill 使用。

**安装方式：**

```bash
# 方式1：克隆到 skills 目录
cd ~/.openclaw/workspace/skills
git clone https://github.com/lenslp/douyin-video-extractor.git

# 方式2：创建 symlink
ln -sf /path/to/douyin-video-extractor ~/.openclaw/workspace/skills/douyin-video-extractor
```

**使用方式：**

安装后，直接对 OpenClaw 说：

> "帮我解析这个抖音链接：https://v.douyin.com/xxx"

OpenClaw 会自动识别意图，调用 `scripts/douyin_extractor.py` 执行提取，并生成分析文档。

**环境变量配置：**

在 OpenClaw 的 shell 环境中设置（`~/.zshrc` 或 `~/.bashrc`）：

```bash
export DOUYIN_TRANSCRIBE_PROVIDER="siliconflow"
export DOUYIN_API_KEY="你的key"
```

### Codex

Codex 支持 Skills 和直接 CLI 调用两种方式。

**方式1：Skills（推荐）**

将本仓库放到项目的 `.agents/skills/` 目录：

```bash
cd your-project
mkdir -p .agents/skills
git clone https://github.com/lenslp/douyin-video-extractor.git .agents/skills/douyin-video-extractor
```

Codex 会自动识别 `.agents/skills/` 下的 Skill，根据用户意图调用对应工具。

**方式2：直接 CLI 调用**

在项目中克隆本仓库后，直接告诉 Codex：

> "用 douyin-video-extractor 脚本解析这个抖音链接：https://v.douyin.com/xxx"

Codex 会自动执行：
```bash
python .agents/skills/douyin-video-extractor/scripts/douyin_extractor.py extract "https://v.douyin.com/xxx"
```

**Codex Automations 定时任务：**

可以设置 Codex 定时自动处理抖音链接：

```
每天早上 9 点，自动解析以下抖音链接并生成分析文档：
https://v.douyin.com/xxx
```

### Claude Code

```bash
# 克隆到项目中
git clone https://github.com/lenslp/douyin-video-extractor.git

# 直接告诉 Claude Code
> 用 douyin-video-extractor 脚本提取这个视频的文案：https://v.douyin.com/xxx
```

Claude Code 会自动找到脚本并执行。

### Cursor

在 Cursor 的终端中直接调用，或在 `.cursorrules` 中添加工具说明：

```markdown
## 可用工具

- douyin-video-extractor：抖音视频内容提取
  - 命令：`python scripts/douyin_extractor.py extract <链接>`
  - 用途：无水印下载、语音识别、金句提取
```

### 通用方式

任何支持 shell 命令的 agent 都可以调用。核心命令：

```bash
# 基础调用
python scripts/douyin_extractor.py extract "https://v.douyin.com/xxx"

# 指定输出目录
python scripts/douyin_extractor.py extract "https://v.douyin.com/xxx" -o ./output

# 仅获取信息（不需要 API Key）
python scripts/douyin_extractor.py info "https://v.douyin.com/xxx"
```

---

## 🔧 技术实现

- **视频解析**：直接调用抖音公开 API，无需第三方服务
- **视频下载**：Python requests，支持进度显示和重定向处理
- **音频/封面**：ffmpeg 提取
- **语音识别**：支持 SiliconFlow（默认）、OpenAI 兼容接口、或禁用
- **无水印处理**：替换播放链接中的 `playwm` → `play`

## 📊 与第三方服务对比

| 特性 | 本工具 | 第三方 API 服务 |
|------|--------|----------------|
| 依赖 | 无外部依赖 | 依赖第三方 |
| 视频质量 | 原画质 | 可能被压缩 |
| 水印 | 完全无水印 | 可能残留 |
| 成本 | 仅语音识别费用 | 按次收费 |
| 稳定性 | 直接调用 API | 受服务商影响 |

## ⚠️ 免责声明

本工具通过调用抖音公开 API 获取视频信息，仅供学习和研究使用。请遵守以下要求：

1. 请遵守抖音用户协议和相关法律法规
2. 下载的内容版权归原作者所有，请勿用于商业用途
3. 请合理使用，避免频繁请求对服务器造成压力

## 📝 License

[MIT](LICENSE)
