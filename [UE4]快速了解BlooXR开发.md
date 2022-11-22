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
    - <img width="500" alt="安装正确的UE引擎版本" src="https://user-images.githubusercontent.com/112045530/201852721-185670bf-51aa-4f8b-8dc5-b402f9ccc908.png">

> Note提示：<br/>详细的虚幻引擎安装流程，可参考[官网教程](https://docs.unrealengine.com/4.27/zh-CN/Basics/InstallingUnrealEngine/)，UE引擎新手教程，可参考[官方文档](https://docs.unrealengine.com/5.0/zh-CN/)

#### 配置Android开发环境

> Note提示：<br/>BlooXR应用的目标编译平台是安卓平台。开发应用前，需要在项目设置中将平台切换至 Android。

下载并安装 Java JDK
- 若PC内已安装JDK 18.x及以上版本，可跳过；
- 若已安装旧版本JDK，卸载并安装新版本JDK；默认安装路径为:"C:\Program Files\Java\jdk-1x.0.{x}"

下载并安装Android studio并配置Unreal的Android环境
- 请参考[虚幻引擎官网指导文档](https://docs.unrealengine.com/4.27/zh-CN/SharingAndReleasing/Mobile/Android/Setup/AndroidStudio/)（注意编辑器版本，选择合适的指导文档，本文以4.27为例）

<br/>

## 搭建VR项目并导入BLOO XR插件

### 新建VR项目

1. 打开Unreal编辑器，在选择或创建新项目页面，点击 “游戏” 并点击 “下一步” 后选择模板。
2. 空白模板的项目设置：
      1. 选择移动平台项目；
      2. 项目性能特性，选择可缩放；
      3. 根据自身需要，选择是否勾选初学者包；
      4. 选择蓝图或C++项目（也可以根据自身情况，本文以蓝图为例）
3. VR模板的项目设置：
   1. 根据自身需要，选择是否勾选初学者包；
4. 点击创建项目，项目建立完成

> **Note提示**：<br/>如果您选择创建VR模板项目，可以快速验证BLOO XR的项目配置流程并熟悉VR的基础交互场景。深入探索虚幻引擎的OpenXR VR开发流程，可以参考虚幻引擎官方视频教程：[探索OpenXR VR模板](https://www.bilibili.com/video/BV1Zq4y1V7J5/?spm_id_from=333.999.0.0&vd_source=c0b20bd5faad307bc20715f7c64eb81c)


<br/>

### 导入并启用Bloo XR插件

1. 从[官方仓库](https://github.com/BlooXR/SDK_Support/tree/main/UE%20SDK)，下载并解压最新版Bloo UE SDK 
   * 得到UE SDK文件夹如图：
   * <img width="500" alt="lQLPJxbko953ipjNAZHNA1-wdBjDEQuKblsDd6uWU4D0AA_863_401" src="https://user-images.githubusercontent.com/112045530/202957526-4a2ccb41-f9b3-4b22-9a05-2befe0a3731b.png">

2. 打开UE工程文件夹，将解压后得到的Bloo UE SDK文件夹复制到新建项目的“Plugins”文件夹下（项目根目录下没有“Plugins”文件夹需要手动新建）
3. 重启Unreal编辑器，点击编辑器左上角“编辑”->”插件”，打开插件管理页面查插件是否导入成功。若成功如图：
   * <img width="500" alt="Bloo OpenXR Plug-in导入成功" src="https://user-images.githubusercontent.com/112045530/202114515-70fb3d52-99f2-4a5e-b1eb-e13d4398482a.png">
4. 勾选“Bloo OpenXR”，并取消勾选其他平台的VR插件后，然后点击“立即重启”
   * <img width="500" alt="Bloo OpenXR Plug-in导入成功" src="https://user-images.githubusercontent.com/112045530/202114779-caa7d5c3-be21-4e8f-8151-de92203177e2.png">

> **Caution 注意:** <br/> 启用Bloo OpenXR插件时要停用除Bloo OpenXR和OpenXR以外其他平台的XR插件(比如Oculus VR，Oculus OpenXR)，否则插件之间会有影响有概率导致应用不能以VR模式展示<br/> <img width="500" alt="Bloo OpenXR Plug-in导入成功" src="https://user-images.githubusercontent.com/112045530/202114813-a55ebe5d-d796-4ff5-a50c-1526b5e99cf3.png">

<br/>

### VR项目设置
1. 选择想要运行的关卡地图：
   * 选择**编辑 > 项目设置**。然后，在 **项目-地图和模式** 下，将 Editor **编辑器开始地图** 和 **游戏默认地图** 都设置为您想要运行的关卡。
   * <img width="500" alt="地图和模式" src="https://user-images.githubusercontent.com/112045530/202120189-57facfc7-8cc5-4f0f-abc9-85776716e13c.png">
2. 选择 **项目设置-引擎-输入** ，在 **移动平台-默认触控界面**下，清除 **触摸界面设置**：
   * <img width="500" alt="触摸界面设置" src="https://user-images.githubusercontent.com/112045530/202120800-c15f7119-bba9-4da9-8176-e74b3b80b8aa.png">
3. 选择 **项目设置-引擎-渲染**， 在 **VR-移动HDR** 面板下，取消勾选 **移动HDR**
   * <img width="500" alt="取消移动HDR" src="https://user-images.githubusercontent.com/112045530/202122193-5bbb4edf-13fa-40d0-8673-2dbdb024f309.png">
4. 项目设置-平台-Android：
   1. APK打包 面板
      * 接受SDK证书并配置Android平台配置项目，选择立即配置
         * <img width="400" alt="lQLPJxbg4UNoY6_NAlfNBPKwbye2J_6ZPoQDcYJzmUCJAA_1266_599" src="https://user-images.githubusercontent.com/112045530/202129893-927cf2ee-3a4c-4ee0-a4a5-caec7f6dbea7.png">
      * 将最低SDK版本设置为29，目标SDK版本设置为29；
         * <img width="400" alt="lQLPJxbg4UNoYLrNAd_NBEWwQv7Jdo7gwCQDcYJzmkCJAA_1093_479" src="https://user-images.githubusercontent.com/112045530/202129794-a5d6bb00-706d-4e0d-8869-5d3d8356352d.png">
      * 启用 KitKat 及以上设备的全屏沉浸
        * <img width="400" alt="lQLPJxbg4ULPzn_NAWzNA8uwbdypsXvWLEgDcYJzoED0AA_971_364" src="https://user-images.githubusercontent.com/112045530/202129997-2b709623-adea-44d6-82cc-722585f79202.png">
   2. 构建 面板
      * 勾选“支持arm64”和“支持Vulkan”选项。当前BLOO 系统只支持Vulkan，OpenGL存在已知问题；
      * <img width="400" alt="lQLPJxbg4UNoYubNAVrNA12wTTEyB2Y-wrEDcYJzmQCJAA_861_346" src="https://user-images.githubusercontent.com/112045530/202130258-fa203eb0-1c4d-4c43-9c3d-cfa846365505.png">
5. 项目设置-平台-Android SDK：
   1. 在“SDKConfig”选项下，进行Android打包环境相关配置：
      * Location of Android SDK：填写设备上安装的Android SDK路径。
      * Location of Android NDK：填写设备上配置的 Android 的 NDK 路径。
      * Location of JAVA： 填写 设备上的JDK路径。
      * <img width="599" alt="lQLPJxbg4ug3dsrM6M0ErrD_T5VvZcb2qQNxhSW1wEwA_1198_232" src="https://user-images.githubusercontent.com/112045530/202131487-6515bf27-872d-4da9-aca4-0b9695eb357b.png">
   > **Note 提示：**<br/> 1. 建议将 SDK API Level设置为 matchndk，NDK API Level 设置与项目匹配即可。 <br/> 2. 建议填写 Android Studio 目录下的 Jre 路径以排除可能出现的错误。
6. 完成所有项目配置，按编辑器提示进行项目重启

### 输入设置

#### 1. 添加自定义Pawn

在编辑器左侧工具栏拖动“空Pawn”实例至场景中
<br/> 
> <img width="500" alt="1668997996308_A88A2A9D-6D1D-4fec-93F1-AA5F9717FF96" src="https://user-images.githubusercontent.com/112045530/202950928-e89ef79a-30aa-4865-b34f-1decac497523.png">

#### 2. 为Pawn添加摄像机组件

点击场景中的Pawn实例，在编辑器右侧的“细节”面板中点击“添加组件”，为Pawn实例添加“摄像机组件”，并将“自动控制玩家”设定为“玩家0”选项。
> ![lQDPJxbknVoiCojNA4rNAgWwKFpvf5fYVtIDd6DpkoDsAA_517_906](https://user-images.githubusercontent.com/112045530/202951207-09d6397f-196e-4366-b613-4807d2255c27.jpg)

#### 3. 为Pawn添加控制器组件

“细节”面板中点击“添加组件”，添加两个“运动控制器组件”，对应左右手控制器。 
<br/> 
> <img width="500" alt="1668998349880_8B319E5D-2EA0-4c96-857F-264BC0D3A81B" src="https://user-images.githubusercontent.com/112045530/202951577-d0966fbf-4aa1-4496-80c2-52f708bfcb92.png">

分别点击添加的“运动控制器组件”，在右侧“细节”面板中找到“运动控制器”栏，将“运动源”分别设置为“Left”和“Right”。
> ![lQDPJxbkniOYwIrNA77NAgKwjakL103chPQDd6IzKgD0AA_514_958](https://user-images.githubusercontent.com/112045530/202951849-e68a89d1-8102-4f7e-8d1f-307806f8c88c.jpg)

#### 4. 自定义控制器模型

分别点击添加的“运动控制器组件”，然后点击“添加组件”，为每个“运动控制器组件”添加各自的“静态网格体组件”
> ![1668998446396_1](https://user-images.githubusercontent.com/112045530/202952046-b5e12e4a-090a-4cf6-b173-dbb4e6b4ad21.jpg)

然后点击“静态网格体组件”，找到“静态网格体”栏，选择自定义控制器模型进行更换。
> ![lQDPJxbknnxoVBfNAwTNAgGwhuwbSTHtQ_wDd6LEssBLAA_513_772](https://user-images.githubusercontent.com/112045530/202952114-95fff696-124e-4df7-acc7-a4cb23032993.jpg)

#### 5. 设置项目输入绑定

在“项目设置”->“引擎”->“输入”设置栏中配置类似如下输入绑定
> ![lQDPJxbkn_d-OTbNA5LNBoqwKcCN7Crj0e8Dd6UxNUDOAA_1674_914](https://user-images.githubusercontent.com/112045530/202953404-08bf9ec9-4e92-460e-a6c9-df6b02235608.jpg)

> Note 提示：<br/> 此处提供一份默认项目Input配置，可供参考 [input配置参考地址](https://github.com/BlooXR/SDK_Support/blob/main/src/InputDemo.ini)

#### 6. 导入项目DefaultDeviceProfiles配置

在项目工程文件目录下，将DefaultDeviceProfiles.ini文件复制到项目的“Config”文件夹下，重启编辑器使工程加载默认配置:
> ![lQDPJxbkoHLf8CDNAdDNAoOwmQZOSZ7UvFMDd6X8dcAcAA_643_464](https://user-images.githubusercontent.com/112045530/202953781-b649739b-1d4b-4f65-abd5-63ef3ea3d77e.jpg) <br/> DefaultDeviceProfiles: [配置文件地址](https://github.com/BlooXR/SDK_Support/blob/main/src/DefaultDeviceProfiles.ini)

已经完成导入并配置BlooOpenXR，接下来可以使用BlooOpenXR进行UnrealVR应用开发了

<br/>

***

<br/>

## 项目打包与发布

BLOO XR设备支持的纹理压缩格式为ASTC，打包编译时需选择对应的纹理格式如下：
1. 编辑器头部导航栏中，选中 **编辑->项目设置->平台->Android** 面板下，勾选**APK打包**选项下的 **将游戏数据打包至apk中？**
2. 在编辑器头部导航栏，点击 文件->打包项目->Android-> Android(ASTC)
3. 使用USB数据线链接PC与BLOO XR头显，通过ADB工具，将APK包安装时BLOO设备中。安装成功后，从BLOO的文件管理器中运行项目包。

> Note 提示： <br/> Android 调试桥 (adb) 是一种功能多样的命令行工具，可让您与设备进行通信。adb 命令可用于执行各种设备操作（例如安装和调试应用），并提供对 Unix shell（可用来在设备上运行各种命令）的访问权限。如何在BLOO使用ADB工具进行应用安装和调试，详见文档链接。