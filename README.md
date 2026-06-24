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

### 系统依赖

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt-get install ffmpeg
```

### Python 依赖

```bash
pip install -r requirements.txt
```

### 环境变量配置

```bash
# 方案1：硅基流动（推荐，免费额度够用）
export DOUYIN_TRANSCRIBE_PROVIDER="siliconflow"
export DOUYIN_API_KEY="your-api-key"

# 方案2：OpenAI 兼容接口
export DOUYIN_TRANSCRIBE_PROVIDER="openai-compatible"
export DOUYIN_API_KEY="your-api-key"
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
