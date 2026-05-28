# 健身打卡应用

一个简洁美观的健身打卡应用，记录每一天的坚持。

## ✨ 功能特性

- 📅 日历打卡功能
- 🏯 中国古代励志诗句反馈
- 📊 每周统计图表
- 🔥 连续打卡统计
- 💾 数据本地存储
- 📱 支持 Android 安装

## 📱 安装 APK

### 方法一：下载预构建 APK

1. 点击仓库的 **Releases** 页面
2. 下载最新的 `app-debug.apk`
3. 在手机上安装（需要允许未知来源）

### 方法二：自动构建（推荐）

1. Fork 本仓库
2. 修改代码后推送到 `main` 分支
3. GitHub Actions 会自动构建 APK
4. 在 Actions 页面下载构建好的 APK

### 方法三：本地构建

```bash
# 安装依赖
npm install

# 添加 Android 平台
npx cap add android

# 构建 APK
cd android
./gradlew assembleDebug

# APK 位置
# android/app/build/outputs/apk/debug/app-debug.apk
```

## 🔧 技术栈

- HTML5 / CSS3 / JavaScript
- Capacitor (跨平台)
- localStorage (数据存储)
- PWA (渐进式 Web 应用)

## 📄 文件结构

```
fitness-tracker/
├── www/                    # Web 应用文件
│   ├── index.html         # 主应用
│   ├── manifest.json      # PWA 配置
│   └── sw.js              # Service Worker
├── android/               # Android 项目
├── .github/workflows/     # GitHub Actions
└── capacitor.config.json  # Capacitor 配置
```

## 📝 使用说明

1. 打开应用
2. 点击"今日打卡"按钮
3. 查看日历上的打卡记录
4. 获得励志诗句激励

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📜 许可证

MIT License
