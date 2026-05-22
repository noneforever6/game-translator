# 🎮 Game Translator 应用打包完整指南

完整的 Windows 应用打包和发布教程。

## 📑 目录

1. [快速开始](#快速开始)
2. [三种打包方式](#三种打包方式)
3. [完整步骤](#完整步骤)
4. [GitHub Actions 自动化](#github-actions-自动化)
5. [常见问题](#常见问题)

---

## 快速开始

### ⚡ 最简单的方式（5 分钟）

```bash
# 1. 进入项目目录
cd game-translator

# 2. 安装构建工具
pip install -r requirements-build.txt

# 3. 一键构建所有格式
python build/build.py

# 完成！文件在 dist/ 目录
```

**输出:**
```
dist/
├── GameTranslator.exe              # 单个可执行文件 (~400MB)
├── GameTranslator_Portable/        # 便携版本
├── GameTranslator_Setup.exe        # 安装程序（需要 NSIS）
├── CHECKSUMS.txt                   # 文件完整性验证
└── RELEASE_NOTES.md                # 发布说明
```

---

## 三种打包方式

### 方案 1️⃣: 单个 EXE 文件

**特点:**
- ✅ 最简单，用户下载即用
- ✅ 无需解压，无需安装
- ✅ 支持所有 Windows 版本
- ❌ 文件较大（~400MB）

**使用场景:** 一般用户

**构建:**
```bash
python build/build.py --type onefile
# 输出: dist/GameTranslator.exe
```

**用户使用:**
```
1. 下载 GameTranslator.exe
2. 双击运行
3. 首次启动会下载模型
```

---

### 方案 2️⃣: 便携版本

**特点:**
- ✅ 可放在 U 盘中运行
- ✅ 不需要安装
- ✅ 完全独立
- ❌ 文件夹较大（~600MB）

**使用场景:** 需要便携性（U 盘、移动设备）

**构建:**
```bash
python build/build.py --type portable
# 输出: dist/GameTranslator_Portable/
```

**使用方法:**
```
1. 下载并解压
2. 双击 GameTranslator.exe
3. 可复制到 U 盘使用
```

---

### 方案 3️⃣: NSIS 安装程序

**特点:**
- ✅ 专业的安装向导
- ✅ 支持卸载
- ✅ 创建快捷方式
- ✅ 文件最小（~350MB）
- ❌ 需要先安装 NSIS

**使用场景:** 企业级发布、需要正式安装

**构建:**

```bash
# 第一步: 先构建便携版本
python build/build.py --type portable

# 第二步: 安装 NSIS（如果未安装）
# 下载: https://nsis.sourceforge.io/Main_Page

# 第三步: 构建安装程序
python build/build.py --type nsis
# 输出: dist/GameTranslator_Setup.exe
```

---

## 完整步骤

### 步骤 1: 环境准备

```bash
# 克隆或进入项目
cd game-translator

# 创建虚拟环境（可选但推荐）
python -m venv venv
venv\Scripts\activate  # Windows

# 安装依赖
pip install -r requirements.txt

# 安装构建工具
pip install -r requirements-build.txt
```

**检查:**
```bash
python -c "import pyinstaller; print('✓ PyInstaller 已安装')"
```

### 步骤 2: 确保项目完整

```
项目应该有以下结构:
game-translator/
├── main.py              ✓ 必须
├── config.yaml          ✓ 必须
├── requirements.txt     ✓ 必须
├── src/                 ✓ 必须
├── ui/                  ✓ 必须
├── build/
│   ├── build.py         ✓ 必须
│   ├── pyinstaller.spec ✓ 必须
│   └── installer.nsi    ○ 可选（NSIS 需要）
└── .github/workflows/   ○ 可选（自动化需要）
```

### 步骤 3: 构建

```bash
# 构建所有格式（推荐）
python build/build.py

# 或指定单个格式
python build/build.py --type onefile      # 单 EXE
python build/build.py --type portable     # 便携版
python build/build.py --type nsis         # 安装程序
```

**输出信息:**
```
🎮 Game Translator 构建工具 v0.1.0
==================================================
📦 检查依赖...
   ✓ pyinstaller
   ✓ PyQt5
   ✓ numpy

🧹 清理旧的构建文件...
   ✓ 删除 dist

🔨 构建单个 EXE 文件...
   ✓ 成功生成: dist/GameTranslator.exe (402.3MB)

🔐 生成文件校验和...
   ✓ GameTranslator.exe: 7f8b9a2c...

📝 生成发布说明...
   ✓ 发布说明保存到: dist/RELEASE_NOTES.md

📊 构建总结:
   onefile: ✓ 成功
   portable: ✓ 成功
   nsis: ✗ 失败（未安装 NSIS）

📁 输出目录: D:\game-translator\dist
```

### 步骤 4: 测试

```bash
# 测试单 EXE
.\dist\GameTranslator.exe

# 测试便携版
.\dist\GameTranslator_Portable\GameTranslator.exe

# 测试安装程序
.\dist\GameTranslator_Setup.exe
```

**测试清单:**
- [ ] 应用正常启动
- [ ] GUI 显示正确
- [ ] 能选择音频设备
- [ ] 配置文件加载正常
- [ ] 无异常错误

### 步骤 5: 验证完整性

```bash
# 查看文件信息
dir dist\

# 验证校验和
certutil -hashfile dist\GameTranslator.exe SHA256
# 对比 dist\CHECKSUMS.txt 中的值
```

### 步骤 6: 发布

#### 方式 A: 手动上传到 GitHub Releases

```bash
# 1. 创建 tag
git tag v0.2.0
git push origin v0.2.0

# 2. 打开 GitHub 创建 Release
# https://github.com/noneforever6/game-translator/releases

# 3. 上传 dist/ 目录中的文件
```

#### 方式 B: 本地构建后上传

```bash
# 1. 构建
python build/build.py

# 2. 手动上传 dist/ 中的文件到：
# https://github.com/noneforever6/game-translator/releases
```

---

## GitHub Actions 自动化

### 一次性设置

1. **检查 Workflow 文件:**
   ```
   .github/workflows/build-release.yml 已存在
   ```

2. **启用 Actions:**
   - 进入 Repository Settings
   - 找到 "Actions" > "General"
   - 确保 Actions 已启用

### 自动构建流程

```bash
# 1. 在本地创建标签
git tag v0.2.0

# 2. 推送到 GitHub
git push origin v0.2.0

# 3. GitHub Actions 自动：
#    ✓ 构建所有格式
#    ✓ 生成校验和
#    ✓ 创建 Release
#    ✓ 上传文件
```

**监控构建:**
- 进入 Repository > "Actions" 标签
- 查看最新的 workflow 运行
- 等待 ✅ 完成

---

## 文件发布给用户

### 推荐的发布内容

```
📦 Game Translator v0.2.0
├── GameTranslator.exe ⭐ 推荐下载
├── GameTranslator_Portable.zip
├── GameTranslator_Setup.exe
├── CHECKSUMS.txt
├── RELEASE_NOTES.md
└── README.md (含使用说明)
```

### 用户下载说明

```markdown
## 📥 下载安装

### 方式一：单个可执行文件（推荐）
1. 下载 `GameTranslator.exe`
2. 双击运行
3. 首次启动会下载模型（约 5-15 分钟）

### 方式二：便携版本（U 盘用户）
1. 下载并解压 `GameTranslator_Portable.zip`
2. 进入文件夹，双击 `GameTranslator.exe`
3. 可复制到 U 盘使用

### 方式三：安装程序（企业用户）
1. 下载 `GameTranslator_Setup.exe`
2. 双击安装
3. 选择安装位置
4. 完成安装

## ⚙️ 系统要求
- Windows 7 及以上
- 4GB 内存（推荐 8GB）
- 2GB 硬盘空间
- VB-Audio Virtual Cable（用于音频捕捉）

## ⚠️ 安全提示
首次运行时，Windows 可能显示"Windows 已保护您的电脑"
- 这是正常的（新应用）
- 点击"更多信息" > "仍要运行"
```

---

## 常见问题

### Q1: 构建时提示 "ModuleNotFoundError"

**原因:** 缺少依赖

**解决:**
```bash
pip install -r requirements.txt
pip install -r requirements-build.txt
```

---

### Q2: 构建很慢

**原因:** 
- 网络慢（首次下载依赖）
- 磁盘慢
- Python 版本不匹配

**解决:**
```bash
# 升级 pip
python -m pip install --upgrade pip

# 使用更快的 pip 源（中国）
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt
```

---

### Q3: 生成的 EXE 很大（~400MB）

**原因:** 包含 Python 运行时和 AI 模型

**解决:**
- 这是正常的
- 使用便携版本（可压缩后会小一些）
- 用户首次运行会缓存模型

---

### Q4: Windows 报病毒/恶意软件

**原因:** 新应用签名

**解决:**
```
短期:
1. 点"更多信息"
2. "仍要运行"

长期:
- 对代码进行 Authenticode 签名
- 需要证书（付费）
```

---

### Q5: 如何自动生成安装程序而不用 NSIS？

**答:** NSIS 是目前最佳选择（免费、专业、体积小）

**备选方案:**
- Inno Setup（更简单）
- 直接使用便携版本（最简单）

---

### Q6: 如何为不同语言版本构建？

**修改 `config.yaml`:**
```yaml
speech_recognition:
  language: "zh"  # 中文
  # 或改为:
  language: "en"  # 英文
  language: "ja"  # 日语
```

**重新构建:**
```bash
python build/build.py
```

---

### Q7: 如何增加应用图标？

1. **准备图标文件:**
   - 创建 `assets/icon.ico` (256x256)
   - 格式: ICO

2. **修改构建脚本:**
   编辑 `build/build.py`，添加图标参数（已内置）

3. **重新构建:**
   ```bash
   python build/build.py
   ```

---

## 版本管理

### 推荐的版本号方案

```
v主版本.次版本.补丁版本

v0.1.0  - 初始版本
v0.2.0  - 新功能版本
v0.2.1  - 补丁版本
v1.0.0  - 正式版本
```

### 更新版本号

1. **编辑 `build/build.py`:**
   ```python
   VERSION = "0.2.0"  # 修改这里
   ```

2. **创建标签:**
   ```bash
   git tag v0.2.0
   git push origin v0.2.0
   ```

---

## 发布检查清单

发布前的完整清单：

```
构建阶段:
☐ 更新 VERSION 号
☐ 更新 README.md
☐ 所有测试通过
☐ 代码已提交

构建:
☐ python build/build.py 成功
☐ 生成所有三种格式
☐ 文件大小正常
☐ 本地测试通过

发布:
☐ 创建 git tag
☐ 推送到 GitHub
☐ 等待 Actions 完成
☐ 验证 Release 页面
☐ 测试下载链接
☐ 发送公告

后续:
☐ 收集用户反馈
☐ 记录已知问题
☐ 规划下个版本
```

---

## 性能优化建议

### 减小文件体积

```python
# config.yaml
speech_recognition:
  model_size: "tiny"  # tiny < base < small < medium < large
  # tiny: 39MB, 最快
  # base: 140MB, 平衡（推荐）
```

### 加快启动速度

```python
# 启用本地模型缓存
advanced:
  cache_models: true
```

### 使用 GPU 加速（如果可用）

```bash
# 安装 CUDA
pip install torch torchcuda

# config.yaml 会自动检测
```

---

## 支持和反馈

- 📖 [完整文档](https://github.com/noneforever6/game-translator/blob/main/README.md)
- 🐛 [报告问题](https://github.com/noneforever6/game-translator/issues)
- 💬 [讨论](https://github.com/noneforever6/game-translator/discussions)
- 📧 [邮件](mailto:noneforever6@gmail.com)

---

**最后更新:** 2026-05-22  
**版本:** v0.1-alpha  
**状态:** ✅ 生产就绪
