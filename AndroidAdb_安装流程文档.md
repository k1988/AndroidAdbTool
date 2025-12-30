# AndroidAdbTool 安装流程文档

## 概述

AndroidAdbTool 支持安装多种 Android 包格式，包括 APK、APKS、XAPK 和 AAB。本文档详细介绍每种格式的安装流程和实现细节。

## 支持的包格式

| 格式 | 扩展名 | 说明 |
|------|--------|------|
| APK | `.apk` | 标准 Android 应用包 |
| APKS | `.apks` | Android App Bundle 生成的安装包集合 |
| XAPK | `.xapk` | 包含 APK 和 OBB 数据的压缩包 |
| AAB | `.aab` | Android App Bundle 格式 |

## 核心组件

### 主要文件

- [InstallPage.kt](./src/main/kotlin/page/InstallPage.kt) - 安装页面 UI 和安装逻辑
- [ADBUtil.kt](./src/main/kotlin/tool/ADBUtil.kt) - ADB 工具类
- [BundleUtil.kt](./src/main/kotlin/tool/BundleUtil.kt) - Bundle 工具类
- [BundleUtilJava.java](./src/main/java/BundleUtilJava.java) - ADB 服务器重置工具
- [UZipFile.java](./src/main/java/UZipFile.java) - ZIP 文件解压工具
- [FileUtil.kt](./src/main/kotlin/tool/FileUtil.kt) - 文件工具类

### 依赖工具

- **ADB** - Android Debug Bridge，用于与设备通信
- **BundleTool** - Google 官方工具，用于处理 AAB 和 APKS 格式（版本：1.15.6）

## 安装流程详解

### 1. APK 安装流程

**入口函数**: [installApp](./src/main/kotlin/page/InstallPage.kt#L208)

**实现方法**: [ADBUtil.install](./src/main/kotlin/tool/ADBUtil.kt#L424)

**流程**:
```
1. 检查文件是否存在
2. 执行 ADB 命令: adb -s <deviceId> install <apkPath>
3. 检查安装结果
   - 如果成功，返回
   - 如果失败且错误包含 "INSTALL_FAILED_DEPRECATED_SDK_VERSION"，调用 installLow
4. installLow 使用 --bypass-low-target-sdk-block 参数重新安装
```

**ADB 命令**:
```bash
adb -s <deviceId> install <apkPath>
```

**特殊情况处理**:
- 对于目标 SDK 版本小于 23 的应用，使用 `--bypass-low-target-sdk-block` 参数绕过低版本限制

---

### 2. AAB 安装流程

**入口函数**: [installApp](./src/main/kotlin/page/InstallPage.kt#L214)

**实现方法**:
- [BundleUtil.aab2apks](./src/main/kotlin/tool/BundleUtil.kt#L17) - AAB 转 APKS
- [BundleUtil.installApks](./src/main/kotlin/tool/BundleUtil.kt#L37) - 安装 APKS

**前置条件**:
- 必须提供签名文件（JKS）
- 必须提供签名文件密码、密钥别名、密钥密码

**流程**:
```
1. 验证签名文件存在
2. 生成临时 APKS 文件路径（缓存目录）
3. 调用 BundleTool 将 AAB 转换为 APKS
4. 安装生成的 APKS 文件
5. 重置 ADB 服务器状态
```

**BundleTool 命令**:
```bash
build-apks \
  --bundle=<aabPath> \
  --output=<apksPath> \
  --ks=<jksPath> \
  --ks-pass=pass:<jksPass> \
  --ks-key-alias=<jksAlias> \
  --key-pass=pass:<jksAliasPass>
```

**安装命令**:
```bash
install-apks \
  --apks=<apksPath> \
  --adb=<adbPath> \
  --device-id=<deviceId>
```

**ADB 服务器重置**:
BundleTool 使用后会关闭 ADB 服务器，需要通过反射重置状态以便后续使用：
- 将 `DdmlibAdbServer.state` 设置为 `UNINITIALIZED`
- 将 `AndroidDebugBridge.sThis` 设置为 `null`

---

### 3. APKS 安装流程

**入口函数**: [installApp](./src/main/kotlin/page/InstallPage.kt#L226)

**实现方法**: [BundleUtil.installApks](./src/main/kotlin/tool/BundleUtil.kt#L37)

**流程**:
```
1. 直接调用 BundleTool 安装 APKS 文件
2. 重置 ADB 服务器状态
```

**BundleTool 命令**:
```bash
install-apks \
  --apks=<apksPath> \
  --adb=<adbPath> \
  --device-id=<deviceId>
```

---

### 4. XAPK 安装流程

**入口函数**: [installApp](./src/main/kotlin/page/InstallPage.kt#L231)

**实现方法**: [ADBUtil.installXapk](./src/main/kotlin/tool/ADBUtil.kt#L435)

**流程**:
```
1. 创建临时解压目录（缓存目录/xapk）
2. 解压 XAPK 文件到临时目录
3. 使用 install-multiple 安装所有 APK 文件
4. 如果安装成功，推送 OBB 文件到设备
5. 清理临时文件
```

**解压 XAPK**:
使用 [UZipFile.unZipFiles](./src/main/java/UZipFile.java#L97) 解压到缓存目录

**安装 APK 命令**:
```bash
adb -s <deviceId> install-multiple <apk1> <apk2> ...
```

**推送 OBB 文件**:
```bash
adb -s <deviceId> push <obbFile> /sdcard/Android/obb/
```

**XAPK 结构**:
```
xapk/
├── Android/
│   └── obb/
│       └── <packageName>/
│           ├── main.<versionCode>.<packageName>.obb
│           └── patch.<versionCode>.<packageName>.obb
├── base.apk
└── split_config.*
```

## 安装页面 UI

### 输入字段

1. **安装包路径**
   - 支持文件选择对话框
   - 支持拖拽文件
   - 支持 APK、APKS、XAPK、AAB 格式

2. **密钥文件路径**（仅 AAB 需要）
   - 支持文件选择对话框
   - 支持拖拽文件
   - JKS 格式

3. **签名文件密码**（仅 AAB 需要）

4. **密钥别名**（仅 AAB 需要）

5. **密钥密码**（仅 AAB 需要）

### 安装按钮

点击安装按钮后，调用 [installApp](./src/main/kotlin/page/InstallPage.kt#L208) 函数开始安装流程。

## 缓存管理

### 缓存目录

缓存目录位于用户主目录下的 `.AndroidAdbTool/runtimeCache`，通过 [FileUtil.getCacheDir](./src/main/kotlin/tool/FileUtil.kt#L93) 获取。

### 缓存文件

- AAB 转换生成的 APKS 文件：`<timestamp>.apks`
- XAPK 解压目录：`xapk/`

### 缓存清理

可通过 [FileUtil.cleanCache](./src/main/kotlin/tool/FileUtil.kt#L99) 清理缓存目录。

## 错误处理

### APK 安装错误

- **INSTALL_FAILED_DEPRECATED_SDK_VERSION**: 目标 SDK 版本过低，使用 `--bypass-low-target-sdk-block` 参数重试
- 其他错误：抛出 RuntimeException，显示错误信息

### AAB/APKS 安装错误

- 捕获所有异常并打印堆栈跟踪
- 确保 ADB 服务器状态被正确重置

### XAPK 安装错误

- 捕获所有异常并打印堆栈跟踪
- 检查 OBB 文件是否存在

## 已知问题

1. 尽量保证安装包文件名或目录中不要有中文、空格或其它符号
2. 清空应用数据功能似乎没有正常工作

## 技术细节

### NoExitSecurityManager

BundleTool 的 `BundleToolMain.main()` 方法会调用 `System.exit()`，这会导致整个程序退出。为防止这种情况，项目使用了自定义的 `NoExitSecurityManager` 来拦截 `System.exit()` 调用。

### 反射重置 ADB 服务器

由于 BundleTool 使用后会关闭 ADB 服务器，项目通过反射修改内部状态，将 ADB 服务器重置为未初始化状态，以便后续使用。

### 多 APK 安装

XAPK 可能包含多个 APK 文件（如 base.apk 和 split_config.*），使用 `install-multiple` 命令可以一次性安装所有相关 APK。

## 相关代码链接

- [InstallPage.kt - installApp 函数](./src/main/kotlin/page/InstallPage.kt#L208)
- [ADBUtil.kt - install 函数](./src/main/kotlin/tool/ADBUtil.kt#L424)
- [ADBUtil.kt - installXapk 函数](./src/main/kotlin/tool/ADBUtil.kt#L435)
- [BundleUtil.kt - aab2apks 函数](./src/main/kotlin/tool/BundleUtil.kt#L17)
- [BundleUtil.kt - installApks 函数](./src/main/kotlin/tool/BundleUtil.kt#L37)
- [BundleUtilJava.java - resetAdbServer 函数](./src/main/java/BundleUtilJava.java#L18)
- [UZipFile.java - unZipFiles 函数](./src/main/java/UZipFile.java#L97)
