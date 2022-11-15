## 准备工作

### 开发工具

|硬件准备   |   |
| :------------ | :------------ |
|XR HMD设备型号   |BLOO XD1   |
|PC（电脑）   |系统配置：Windows 10或以上（64位版本）；macOS 10.11或以上   |
|**软件准备**   |   |
|Visual Studio   | 2017及以上版本，需要在**工作负载**选项卡的**游戏**部分，勾选 **使用C++的游戏开发**     |
|Android Studio   | 在配置安卓环境阶段下载并安装该工具，建议安装最新版本      |

<br/>

### 配置Unreal VR开发环境

#### 安装合适的Unreal引擎版本（推荐4.27）

- [虚幻引擎官网](https://www.unrealengine.com/en-US/download)下载Epic Games 启动器；
- 安装完毕，打开Epic Games启动器，在'库'目录下，下载并安装适合的引擎版本。
    - <img width="500" alt="cf108cfa80f25976c47e429cbce47490" src="https://user-images.githubusercontent.com/112045530/201852721-185670bf-51aa-4f8b-8dc5-b402f9ccc908.png">

> 详细的虚幻引擎安装流程，可参考[官网教程](https://docs.unrealengine.com/4.27/zh-CN/Basics/InstallingUnrealEngine/)，UE引擎新手教程，可参考[官方文档](https://docs.unrealengine.com/5.0/zh-CN/)

#### 配置Android开发环境

> BlooXR应用的目标编译平台是安卓平台。开发应用前，需要在项目设置中将平台切换至 Android。

下载并安装 Java JDK
- 若PC内已安装JDK 18.x及以上版本，可跳过；
- 若已安装旧版本JDK，卸载并安装新版本JDK；默认安装路径为:"C:\Program Files\Java\jdk-1x.0.{x}"

下载并安装Android studio并配置Unreal的Android环境
- 请参考[虚幻引擎官网指导文档](https://docs.unrealengine.com/4.27/zh-CN/SharingAndReleasing/Mobile/Android/Setup/AndroidStudio/)（注意编辑器版本，选择合适的指导文档，本文以4.27为例）

<br/>

## 搭建VR项目并导入BLOO XR插件

### 创建VR项目

Caution：您可以选择创建VR模板项目，可以快速预览并验证BLOO XR的项目配置流程以及VR的基础体验模块。进一步了解虚幻引擎官方的OpenXR VR开发流程，可以参考官方视频教程：<iframe src="//player.bilibili.com/player.html?aid=548511039&bvid=BV1Zq4y1V7J5&cid=423494991&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>

<br/>

### 导入Bloo XR插件

<br/>

### VR项目设置

<br/>
