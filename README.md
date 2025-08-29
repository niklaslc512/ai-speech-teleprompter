# AI口播提词器 🎬

一个现代化的Web提词器应用，专为口播录制和演讲场景设计，让你的表达更流畅自然！

## ✨ 功能特性

- 🎯 **智能提词显示** - 自动按句子分段，逐句高亮显示
- ⏱️ **3-2-1倒计时** - 录制前贴心倒计时，让你做好准备
- 🖥️ **全屏专业模式** - 沉浸式全屏体验，专注内容表达
- 🚀 **可调节滚动速度** - 0.1x-3x速度范围，适应不同语速
- 📱 **响应式设计** - 支持桌面和移动设备
- 🎨 **现代化UI** - 毛玻璃效果，优雅的视觉体验
- 🔄 **自动滚动** - 当前句子自动居中显示
- 🗑️ **一键清理** - 快速清空文案重新开始

## 🚀 快速开始

### 本地运行

1. 克隆项目到本地
```bash
git clone <repository-url>
cd ai-speech-teleprompter
```

2. 启动本地服务器
```bash
# 使用Python
python3 -m http.server 8000

# 或使用Node.js
npx serve .
```

3. 打开浏览器访问
```
http://localhost:8000/
```

### 生产部署

项目包含nginx配置文件，可直接部署到服务器：

```bash
# 复制文件到服务器目录
cp -r * /root/server/speech-teleprompter/

# 使用提供的nginx配置
sudo cp nginx.conf /etc/nginx/sites-available/speech-teleprompter
sudo ln -s /etc/nginx/sites-available/speech-teleprompter /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

## 📖 使用说明

1. **输入台词** - 在左侧文本框输入你的口播内容
2. **调整设置** - 根据需要调整滚动速度和字体大小
3. **开始录制** - 点击播放按钮，系统会自动进入全屏模式并开始倒计时
4. **专注表达** - 跟随高亮文字进行口播，系统会自动滚动到当前句子
5. **结束录制** - 按ESC键或点击控制按钮退出

## 🛠️ 技术栈

- **前端框架**: Vue 3 (CDN)
- **样式框架**: Tailwind CSS 4
- **构建工具**: 无需构建，直接运行
- **服务器**: Nginx (生产环境)

## 📁 项目结构

```
ai-speech-teleprompter/
├── index.html          # 主应用页面（提词器功能）
├── nginx.conf          # Nginx配置文件
├── docs/               # 项目文档
└── README.md           # 项目说明
```

## 🎯 适用场景

- 📹 **视频录制** - YouTube、抖音等平台内容创作
- 🎤 **直播带货** - 产品介绍和销售话术
- 📢 **演讲培训** - 公开演讲和培训场景
- 🎭 **表演排练** - 台词记忆和表演练习

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进项目！

## 📄 许可证

MIT License - 详见LICENSE文件

---

💡 **小贴士**: 建议在录制前先熟悉内容，调整好合适的滚动速度，这样能获得最佳的使用体验！