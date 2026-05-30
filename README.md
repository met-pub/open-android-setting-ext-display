# 设置显示屏 (ExternalDisplayLauncher)

一个最小化的 Android 启动器，点击图标后直接打开系统设置中的"外接显示屏"页面（`com.android.settings.Settings$ExternalDisplayActivity`），随后立即退出自身。

## 工程结构

```
.
├── build.gradle.kts          # 顶层构建脚本
├── settings.gradle.kts
├── gradle.properties
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/yingmu/extdisplaylauncher/MainActivity.java
        └── res/...
```

## 编译 APK

由于本地未安装 Android SDK / Gradle，仓库里没有构建好的 APK。任选一种方式编译：

### 方式一：GitHub Actions（无需本地环境）

1. 把本工程推到 GitHub 仓库（公开仓库免费）。
2. 推送后 `.github/workflows/build.yml` 会自动跑，约 3-5 分钟。
3. 进入仓库 → `Actions` 标签 → 点开最新一次 run → 底部 `Artifacts` 下载 `ext-display-launcher-debug`，解压得到 `ext-display-launcher-debug.apk`。
4. 也可以在 `Actions` 页面手动点 `Run workflow` 触发。

> debug key 是 Android SDK 生成的通用调试密钥，装到手机上能正常运行。同一份工程在同一台机器（或同一个 CI 缓存）下编出的 debug 包可以覆盖升级；换机器或清缓存重新生成 key 后就无法覆盖升级，得先卸载再装。

### 方式二：Android Studio

1. 打开 Android Studio → `Open` → 选择本目录。
2. 等待 Gradle Sync 完成（首次会自动下载 Gradle Wrapper 与 SDK 组件）。
3. `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`。
4. 产物在 `app/build/outputs/apk/debug/app-debug.apk`。

### 方式三：命令行

需要本机已安装 JDK 17 与 Android SDK，并配置 `ANDROID_HOME`。先在工程根目录生成 wrapper（只需一次）：

```bash
gradle wrapper --gradle-version 8.11.1
./gradlew assembleDebug
```

输出同样在 `app/build/outputs/apk/debug/app-debug.apk`。

## 安装

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 使用

桌面上找到「设置显示屏」图标，点一下即跳转到外接显示屏设置页面。本应用界面无可见 UI（`Theme.NoDisplay`），跳转后立即结束。

## 备注

- 该 Activity 是 Android 14+ 系统设置中提供的，目标设备为 Android 16（API 36），编译目标也设为 API 36。如果设备没有此 Activity（厂商 ROM 移除或重命名），应用会弹一条 toast 提示「无法打开外接显示屏设置」。
- `package`/`applicationId` 为 `com.yingmu.extdisplaylauncher`，需要修改可在 `app/build.gradle.kts` 与 `MainActivity.java` 的 package 声明里同步改。
