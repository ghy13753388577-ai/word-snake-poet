# 诗意贪吃蛇 (Word Snake Poet)

一个融合了传统贪吃蛇游戏、AI 诗歌创作和图像生成的创意项目。

## 🌟 功能特点

### 📦 单词收集
- 蛇吃到的是中文诗歌词汇（如：月亮、星光、海洋等）
- 收集的单词会显示在右侧的单词盒子中
- 进度条实时显示收集进度

### 📝 AI 诗歌创作
- 收集满 8 个单词后，自动触发 AI 创作
- 支持 OpenAI API (GPT-3.5) 生成优美诗歌
- 如果没有 API Key，使用内置模板生成
- 诗歌会自然融入收集的 8 个单词

### 🎲 诗歌重新混合
- 提供重新混合功能，基于相同单词生成不同风格的诗歌

### 🎨 图像生成
- 诗歌完成后，自动根据诗歌内容生成图像
- 使用 Pollinations AI 免费图像生成服务
- 水彩画风格，梦幻诗意氛围

### 🔄 多轮游戏
- 支持多轮游戏，保留每轮的诗歌和图像
- 可随时重置游戏重新开始

## 🚀 如何使用

### 1. 本地运行
```bash
# 克隆仓库
git clone <仓库地址>

# 启动本地服务器
python3 -m http.server 8080

# 浏览器访问
http://localhost:8080
```

### 2. 配置 API Key (可选)
- **OpenAI API Key**：用于生成更好的诗歌
- **图像 API Key**：可选，用于图像生成

### 3. 游戏操作
- 使用方向键 ↑ ↓ ← → 控制蛇移动
- 点击「开始游戏」按钮开始
- 收集 8 个单词触发创作

## 🎮 游戏截图

![游戏界面](https://neeko-copilot.bytedance.net/api/text2image?prompt=a%20snake%20game%20with%20chinese%20poetry%20words%20and%20artistic%20UI&size=1024x1024)

## 📁 项目结构
```
├── index.html          # 主游戏文件
├── .gitignore          # Git 忽略文件
└── README.md           # 项目说明
```

## 🛠️ 技术栈
- **前端**：HTML5, CSS3, JavaScript
- **AI 集成**：OpenAI API, Pollinations AI
- **响应式设计**：适配不同屏幕尺寸

## 🤝 贡献
欢迎提交 Issue 和 Pull Request！

## 📄 许可证
MIT License
