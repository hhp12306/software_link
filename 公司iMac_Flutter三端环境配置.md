# 公司 iMac（M3 / 24G）Flutter 三端环境配置

> 适用：Flutter 开发，兼顾 **鸿蒙 / 安卓 / iOS**。  
> 机器：Apple silicon（M3），认准所有安装包选 **Mac ARM / Apple chip / aarch64**。  
> 磁盘建议预留 **≥150GB**。24G 内存不要同时开多个模拟器，鸿蒙/安卓优先真机。

---

## 0. 账号

| 账号 | 用途 |
|---|---|
| 公司 Apple ID | App Store / Xcode、证书、真机 |
| 华为账号 | DevEco Studio、HarmonyOS SDK |
| 公司 Git | 拉代码 |
| Google 账号（可选） | Android 模拟器系统镜像 |

先问同事：

1. 官方 Flutter / Flutter OH **锁定版本**  
2. 公司网 **代理、镜像**（pub / Gradle / 华为 SDK）

---

## 1. 安装顺序（推荐）

1. Xcode（正式版，不要 beta）+ Command Line Tools  
2. Homebrew + JDK 17 + CocoaPods + Git 等  
3. Android Studio + Android SDK  
4. 官方 Flutter（stable）→ `flutter doctor`  
5. DevEco Studio + HarmonyOS SDK  
6. Flutter OH（对齐公司版本）→ `flutter_ohos doctor`  
7. Cursor / VS Code + Flutter、Dart 插件  
8. 拉公司工程，三端各编一次  

---

## 2. 基础环境

### 2.1 Xcode（iOS 必需）

- **下哪个**：最新 **正式版**（例如页面里的 27.2），**不要** beta  
- **格式**：优先 `.xip`  
- App Store 搜 Xcode，或：  
  https://developer.apple.com/download/applications/  
- 系统需满足该版本要求（如 macOS Tahoe 26.6+）

装完终端执行：

```bash
xcode-select --install
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch
```

### 2.2 Homebrew

- 官网：https://brew.sh  

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Apple Silicon 一般再执行安装结束提示里的 `brew shellenv`。

### 2.3 常用命令行

```bash
brew install git wget curl jq watchman cocoapods openjdk@17
```

也可单独装 CocoaPods：`sudo gem install cocoapods`

### 2.4 JDK 17（安卓 / 鸿蒙常用）

- 推荐：Eclipse Temurin **17 - LTS**  
- 系统：**macOS**  
- 架构：**aarch64**（不要 x64）  
- 包格式：只下 **PKG**，不要 TAR.GZ  
- 下载：https://adoptium.net/temurin/releases/?version=17&os=mac&arch=aarch64  

或用 Homebrew：`brew install openjdk@17`

验证：

```bash
java -version   # 应显示 17.x
```

公司若要求 JDK 21，再改下 21 - LTS。

---

## 3. 三端 IDE / SDK

### 3.1 Android Studio（安卓）

- 要装：是  
- 下载：https://developer.android.com/studio  
- 选：**Mac with Apple chip**  

打开后用 SDK Manager 安装：

- Android SDK Platform（问同事，常见 34/35）  
- Android SDK Build-Tools  
- Android SDK Command-line Tools  
- Platform-Tools  
- （可选）Emulator + 一个系统镜像  

### 3.2 DevEco Studio（鸿蒙）

- 下载中心（需华为账号）：https://developer.huawei.com/consumer/cn/download/  
- DevEco 安装说明：https://developer.huawei.com/consumer/cn/doc/HarmonyOS-guides/ide-software-install  
- 常入口：https://developer.huawei.com/consumer/cn/download/deveco-studio  
- 选 **Mac (ARM)**  

装完：

1. 登录华为账号  
2. 确认 / 下载 HarmonyOS SDK  
3. 需要时再下 OpenHarmony SDK（Settings → OpenHarmony SDK）  
4. 公司网有代理先配代理  

命令行工具（按公司要求）：  
https://developer.huawei.com/consumer/cn/download/command-line-tools-for-hmos

### 3.3 iOS 额外

- Xcode → Settings → Accounts 登录公司 Apple ID  
- 找 iOS 负责人加入开发者团队、导入证书 / Provisioning Profile  
- `pod setup`（若需要）

---

## 4. Flutter SDK（建议两套）

| SDK | 用途 |
|---|---|
| 官方 Flutter stable | 安卓 + iOS |
| Flutter OH | 鸿蒙 |

不要只用官方 Flutter 硬跑鸿蒙。可用 [FVM](https://fvm.app) 管理多版本。

### 4.1 官方 Flutter

- 文档：https://docs.flutter.dev/get-started/install/macos  

```bash
git clone https://github.com/flutter/flutter.git -b stable ~/flutter
```

国内网络慢且公司允许时：

```bash
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
```

### 4.2 Flutter OH（鸿蒙）

- 仓库：https://gitcode.com/CPF-Flutter/flutter_flutter  
- Releases：https://gitcode.com/CPF-Flutter/flutter_flutter/releases  
- 搭建说明：https://developer.huawei.com/consumer/cn/blog/topic/03224435796424026  

```bash
git clone https://gitcode.com/CPF-Flutter/flutter_flutter.git ~/flutter_ohos
cd ~/flutter_ohos
git checkout <公司指定版本>   # 先问同事，勿盲目追最新
```

官方 Flutter 与鸿蒙 Flutter **分目录**，鸿蒙用别名，避免抢默认 `flutter` 命令。

---

## 5. 环境变量模板（`~/.zshrc`）

路径按本机实际微调：

```bash
# Homebrew (M 系列)
eval "$(/opt/homebrew/bin/brew shellenv)"

# JDK 17
export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"
export JAVA_HOME="/opt/homebrew/opt/openjdk@17"

# Android
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator

# 官方 Flutter（安卓 / iOS）
export PATH="$HOME/flutter/bin:$PATH"

# 鸿蒙 Flutter
alias flutter_ohos="$HOME/flutter_ohos/bin/flutter"

# DevEco SDK（装完 DevEco 后改成真实 sdk 路径）
# export DEVECO_SDK_HOME="/Applications/DevEco-Studio.app/Contents/sdk"
```

改完执行：`source ~/.zshrc`

---

## 6. 编辑器与日常软件

| 软件 | 链接 | 说明 |
|---|---|---|
| Cursor 或 VS Code | https://cursor.com · https://code.visualstudio.com | 装插件：Flutter、Dart |
| Chrome | https://www.google.com/chrome/ | DevTools / Web |
| Git 客户端（可选） | https://desktop.github.com 或公司规定 | |
| 抓包（可选） | Proxyman / Charles | 联调 |

---

## 7. 下载对照速查

| 内容 | 选什么 | 链接 |
|---|---|---|
| Xcode | 最新正式版，不要 beta；优先 `.xip` | App Store 或 https://developer.apple.com/download/applications/ |
| JDK | Temurin 17 LTS，macOS，aarch64，只要 PKG | https://adoptium.net/temurin/releases/?version=17&os=mac&arch=aarch64 |
| Android Studio | Mac with Apple chip | https://developer.android.com/studio |
| DevEco Studio | Mac ARM | https://developer.huawei.com/consumer/cn/download/deveco-studio |
| 鸿蒙命令行工具 | 按公司要求 | https://developer.huawei.com/consumer/cn/download/command-line-tools-for-hmos |
| 官方 Flutter | stable | https://docs.flutter.dev/get-started/install/macos |
| Flutter OH | 公司指定 tag | https://gitcode.com/CPF-Flutter/flutter_flutter/releases |
| Homebrew | — | https://brew.sh |

---

## 8. 装完自检

```bash
java -version
flutter doctor -v
flutter_ohos doctor -v
adb version
xcodebuild -version
```

期望大致：

- Android toolchain ✔  
- Xcode ✔  
- `DEVECO_SDK_HOME` 配好后鸿蒙侧可编译  

Android 许可证（若提示）：

```bash
flutter doctor --android-licenses
```

---

## 9. 使用注意

- 不要同时开：安卓模拟器 + 鸿蒙模拟器 + iOS 模拟器  
- 优先真机调试鸿蒙 / 安卓  
- 公司代理：Git、pub、Gradle、华为 SDK 都可能要配，先问 IT  
- 个人免费 Apple ID 可装 Xcode；公司工程签名最终需加入公司开发者团队  

---

## 10. 清单勾选

- [ ] Xcode 正式版 + CLT  
- [ ] Homebrew  
- [ ] JDK 17（aarch64 PKG）  
- [ ] CocoaPods / Git / Watchman  
- [ ] Android Studio + SDK  
- [ ] 官方 Flutter + `flutter doctor`  
- [ ] DevEco Studio + SDK  
- [ ] Flutter OH（公司版本）+ `flutter_ohos doctor`  
- [ ] Cursor/VS Code + Flutter/Dart  
- [ ] `~/.zshrc` 环境变量  
- [ ] 公司工程三端各跑通一次  
