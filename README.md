# AndroidAdbTool

![screen_1](img/screen_1.jpg)

## 说明
* 自带ADB文件
* 可以以Root身份管理文件
* 可以安装apk、xapk、aab、apks
* 保存设备历史，方便一键重连(Wi-Fi)

## 运行方式
* 支持IDE直接运行
* 使用`ubarJar`生成jar，可直接运行
  * gradlew.bat ubarJar
  * java -jar build\libs\AndroidAdbTool-1.0.2-ubar.jar
* 可以打包生成原生应用运行

### IDE直接运行

    好的，我来帮你看看。我需要先了解一下这个项目的结构。
    Listed files in \AndroidAdbTool
    好的，我看一下项目文件。这是一个 Gradle 项目，我看看 src 目录下的源文件，找一下入口函数。
    Listed files in \src
    好的，src 目录下有 main 目录，我继续看看。
    Listed files in \main
    好的，有 java 和 kotlin 目录，我看看 kotlin 里面。
    Listed files in \kotlin
    我找到了 Main.kt 文件，这很可能就是程序的入口。我来读取一下它的内容，确认一下。
    Read Main.kt
    Main.kt 文件中包含一个 main 函数，这是应用的入口点。
    你可以在 Android Studio 中打开 src/main/kotlin/Main.kt 文件，然后点击 main 函数旁边的绿色箭头来运行它。

## 已知问题
* 尽量保证安装包文件名或目录中不要有中文、空格或其它符号