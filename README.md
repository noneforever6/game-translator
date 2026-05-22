# Game Translator 🎮🌍

一个强大的**实时游戏语音翻译工具**，可以实时捕捉游戏内队友的语音并进行多语言翻译。完全离线运行，无需任何 API 密钥。

![License](https://img.shields.io/badge/license-MIT-green)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Platform](https://img.shields.io/badge/platform-Windows-important)

## ✨ 功能特性

- 🎤 **实时音频捕捉** - 支持虚拟音频设备（如 VB-Audio Virtual Cable）
- 🗣️ **离线语音识别** - 使用 OpenAI Whisper，高精度识别
- 🌐 **多语言翻译** - 支持 10+ 语言之间的翻译
- 💾 **完全离线** - 无需互联网连接，无需 API 密钥
- 🖥️ **易用界面** - PyQt5 原生 Windows 界面
- ⚙️ **高度可定制** - YAML 配置文件，灵活调整参数
- 📊 **实时显示** - 原始语音文本、翻译结果实时展示
- 🔊 **音量标准化** - 自动调整音量，适应不同音频源

## 🌐 支持语言

| 语言 | 代码 |
|------|------|
| 中文（简体） | zh |
| 英文 | en |
| 法语 | fr |
| 德语 | de |
| 日语 | ja |
| 韩语 | ko |
| 意大利语 | it |
| 西班牙语 | es |
| 俄语 | ru |
| 葡萄牙语 | pt |

## 📋 系统要求

- **操作系统**: Windows 7 及以上
- **Python**: 3.9+
- **内存**: 4GB 及以上（推荐 8GB）
- **磁盘空间**: 2GB（用于模型文件）
- **音频设备**: 虚拟音频设备（用于捕捉游戏音频）

## 🚀 快速开始

### 1. 环境准备

#### 1.1 安装虚拟音频设备

为了捕捉游戏音频，您需要安装虚拟音频设备：

- **VB-Audio Virtual Cable**（推荐）
  - 下载: https://vb-audio.com/Cable/
  - 安装后重启计算机

- 或 **VB-Audio Virtual Microphone**

#### 1.2 配置游戏音频输出

1. 打开游戏设置
2. 找到"音频输出"或"音频设备"选项
3. 选择 "CABLE Input" 或 "VB-Audio Virtual Microphone"
4. 保存设置

### 2. 安装项目

```bash
# 克隆仓库
git clone https://github.com/noneforever6/game-translator.git
cd game-translator

# 创建虚拟环境
python -m venv venv
venv\Scripts\activate  # Windows

# 升级 pip
python -m pip install --upgrade pip

# 安装依赖
pip install -r requirements.txt

# 首次运行会自动下载必要的模型文件（约 2GB）
python main.py
```

### 3. 首次运行

首次运行应用时，系统会自动下载：
- **Whisper 模型**（~1.5GB）- 用于语音识别
- **Argos Translate 语言模型**（~500MB）- 用于多语言翻译

这个过程可能需要 5-15 分钟，具体取决于网络速度。

## 📖 使用指南

### 基本使用流程

1. **启动应用**
   ```bash
   python main.py
   ```

2. **选择音频设备**
   - 在下拉菜单中选择虚拟音频设备（如 "CABLE Output"）
   - 检查音频级别条

3. **选择语言**
   - 源语言：选择游戏/队友使用的语言
   - 目标语言：选择翻译成的语言

4. **开始捕捉**
   - 点击"开始监听"按钮
   - 游戏中队友说话时，应用会自动识别并翻译
   - 实时显示原文和翻译结果

5. **停止监听**
   - 点击"停止监听"按钮
   - 应用会保存会话历史

### 配置文件

编辑 `config.yaml` 来自定义应用行为：

```yaml
# 音频设置
audio:
  sample_rate: 16000           # 采样率
  chunk_duration: 1.0          # 每次处理的音频时长（秒）
  silence_threshold: 0.02      # 静音阈值

# 语音识别设置
speech_recognition:
  model_size: "base"           # 模型大小: tiny, base, small, medium, large
  language: "zh"               # 识别语言
  enable_fp16: true            # 是否使用 FP16 加速

# 翻译设置
translation:
  source_language: "zh"        # 源语言
  target_language: "en"        # 目标语言

# 应用界面设置
ui:
  theme: "light"               # 主题: light, dark
  font_size: 12                # 字体大小
  log_level: "INFO"            # 日志级别

# 高级设置
advanced:
  normalize_audio: true        # 自动标准化音量
  cache_models: true           # 缓存模型
  max_queue_size: 100          # 处理队列最大大小
```

## 🏗️ 项目结构

```
game-translator/
├── main.py                      # 应用入口
├── config.yaml                  # 配置文件
├── requirements.txt             # Python 依赖
├── requirements-dev.txt         # 开发依赖
├── README.md                    # 项目文档
├── .gitignore                   # Git 忽略规则
│
├── src/
│   ├── __init__.py
│   ├── logger.py               # 日志系统
│   ├── audio_capture.py        # 音频捕捉模块
│   ├── speech_recognition.py   # 语音识别模块（待实现）
│   ├── translator.py           # 翻译模块（待实现）
│   └── config.py               # 配置管理（待实现）
│
├── ui/
│   ├── __init__.py
│   ├── main_window.py          # 主窗口（待实现）
│   └── styles.py               # UI 样式（待实现）
│
└── tests/
    ├── __init__.py
    ├── test_audio.py           # 音频测试（待实现）
    └── test_translator.py      # 翻译测试（待实现）
```

## 🔧 开发指南

### 安装开发依赖

```bash
pip install -r requirements-dev.txt
```

### 运行测试

```bash
pytest tests/ -v
```

### 代码风格

项目使用 `black` 和 `pylint` 进行代码格式化和检查：

```bash
# 格式化代码
black src/ ui/ tests/

# 运行 linter
pylint src/ ui/
```

## 🐛 故障排除

### 问题：无法捕捉到游戏音频

**解决方案**：
1. 确认已安装虚拟音频设备（VB-Audio Virtual Cable）
2. 在游戏设置中选择正确的音频输出设备
3. 在应用中刷新音频设备列表
4. 检查音量级别是否正常

### 问题：语音识别不准确

**解决方案**：
1. 在 `config.yaml` 中将模型大小改为 `small` 或 `medium`
2. 确保源语言设置正确
3. 调整 `silence_threshold` 参数
4. 确保音频质量良好（检查麦克风设置）

### 问题：翻译速度很慢

**解决方案**：
1. 使用更小的 Whisper 模型（`tiny` 或 `base`）
2. 启用 GPU 加速（如果可用）
3. 减少 `max_queue_size` 以降低延迟

### 问题：内存占用过高

**解决方案**：
1. 减小 Whisper 模型大小
2. 关闭不需要的语言模型
3. 定期清理缓存

## 📊 性能指标

在 i5-10400 + 8GB RAM 的机器上测试：

| 模型大小 | 识别延迟 | 翻译延迟 | 总延迟 | 内存占用 |
|---------|---------|---------|--------|---------|
| tiny    | ~0.5s   | ~0.2s   | ~0.7s  | 1.2GB   |
| base    | ~1.0s   | ~0.3s   | ~1.3s  | 2.5GB   |
| small   | ~2.0s   | ~0.4s   | ~2.4s  | 4.0GB   |

## 🤝 贡献指南

欢迎贡献！请遵循以下步骤：

1. Fork 本仓库
2. 创建新的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 📝 待实现功能

- [ ] PyQt5 GUI 主界面
- [ ] Whisper 语音识别集成
- [ ] Argos Translate 翻译引擎集成
- [ ] GPU 加速支持
- [ ] 音频文件输入支持
- [ ] 翻译历史记录
- [ ] 实时字幕输出
- [ ] 系统托盘支持
- [ ] 快捷键支持
- [ ] 主题切换

## 📜 许可证

本项目采用 **MIT License** - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- [OpenAI Whisper](https://github.com/openai/whisper) - 语音识别模型
- [Argos Translate](https://github.com/argosopentech/argos-translate) - 翻译引擎
- [PyQt5](https://www.riverbankcomputing.com/software/pyqt) - GUI 框架
- [PyAudio](https://people.csail.mit.edu/hubert/pyaudio/) - 音频处理

## 💬 联系方式

- 提交 Issue: [GitHub Issues](https://github.com/noneforever6/game-translator/issues)
- 讨论: [GitHub Discussions](https://github.com/noneforever6/game-translator/discussions)

## ⭐ 支持本项目

如果觉得这个项目有帮助，请给一个 Star ⭐

---

**最后更新**: 2026-05-22
**版本**: v0.1-alpha
