# 健身打卡 APK 打包说明

## 当前状态

✅ Capacitor 项目已创建
✅ Android 平台已添加
✅ Web 资源已复制

## 打包 APK 的三种方法

### 方法一：使用在线构建服务（推荐）

1. **下载项目压缩包**：
   ```bash
   cd /Users/abc/.qclaw/canvas
   zip -r fitness-tracker-android.zip fitness-tracker/ -x "node_modules/*" -x ".git/*"
   ```

2. **使用在线构建服务**：
   - [AppGyser](https://www.appsgeyser.com/) - 免费 APK 制作
   - [Andromo](https://www.andromo.com/) - 在线 App 制作
   - [WebView Gold](https://www.webviewgold.net/) - 网站 转 App

3. **使用 GitHub Actions 自动构建**（推荐）

### 方法二：在 Mac 上安装 Android SDK

```bash
# 安装 Homebrew（如果没有）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 Android SDK
brew install --cask android-studio

# 打开 Android Studio 完成初始化设置

# 然后构建 APK
cd /Users/abc/.qclaw/canvas/fitness-tracker/android
./gradlew assembleDebug
```

### 方法三：使用 Docker 构建

```bash
# 拉取 Android 构建镜像
docker pull mingc/android-build-box

# 构建镜像
docker run --rm -v "/Users/abc/.qclaw/canvas/fitness-tracker/android":/project mingc/android-build-box ./gradlew assembleDebug
```

## 项目文件

- **主应用**: `www/index.html`
- **Android 项目**: `android/`
- **配置文件**: `capacitor.config.json`

## 需要的环境

1. **Java JDK 11+**
2. **Android SDK**
3. **Gradle**（已包含在项目中）

## 下一步

由于你的电脑缺少 Java 和 Android SDK，建议：

1. **方法A**：安装 Android Studio（约 1GB，需要时间）
2. **方法B**：使用在线服务打包
3. **方法C**：我帮你创建 GitHub Actions 自动构建

选择哪种方法？
