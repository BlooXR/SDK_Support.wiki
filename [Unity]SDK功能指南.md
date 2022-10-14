# 输入系统

本指南介绍了BlooXR为开发者提供的手柄交互以及震动功能。

## 手柄


***

### 震动效果

测试用例：
* unity震动测试文件在SDK包中“Assets”文件夹下，测试文件名为“HapticTest.cs”，放置工程中可以直接测试震动效果。

> 目前SDK新增手柄震动API接口，可以连接手柄实现不同的震动特效响应。
>震动API：
所有API接口都封装在” SDK_API”的namespace中声明的“SDKAPI”单例类，所以在调用接口时只需通过using方法引用“SDK_API”后，获取“SDKAPI”实例后调用响应方法即可。此版本SDK封装有11个API，如下：

<br/>

#### void InitHaptic()

功能描述：
* 初始化震动模块，使用震动效果功能前，请先运行此初始化方法,此接口将在BxrService内创建3个Player。

调用示例:
```
SDKAPI.Instance.InitHaptic();
```

#### void ReleaseHaptic()

功能描述：
* 释放此前初始化的3个振动播放器，和Init配对使用
调用示例:
```
SDKAPI.Instance.ReleaseHaptic();
```

#### void SetCustomDataSource(int amplitude, int freq, int duration, int loopCount, int interval, int handShank)

功能描述：
* 配置振动播放器实例的强度、频率、时长、循环次数等
> 注意：注意，双手不能取代左右手，系统维护3个震动播放器，三个播放器相互独立，播放双手的震动播放器之前，系统将会强制停止此前设置的所有的单独的左、右手的震动。

参数|说明
-------|-------
amplitude| 强度，范围[0, 255]
freq| 变频，改变原始信号中的基频（原来的基频增加此值），一般传0
duration| 震动时长，范围[48, 5000]，单位毫秒
loopCount| 再循环次数，0表示播放完成后不再循环
interval| 循环间隔，单位毫秒
handShank|左手1；右手2；双手3

调用示例
```
private void testCustomStartHaptic()
    {
        SDKAPI.Instance.SetCustomDataSource(255, 0, 3000,4, 2000, (int)HandShankID.HANDSHANK_BOTH);
        SDKAPI.Instance.PrepareHaptic((int)HandShankID.HANDSHANK_BOTH);
        SDKAPI.Instance.StartHaptic((int)HandShankID.HANDSHANK_BOTH);
        Debug.Log("Bxr TestCustomStartHaptic have done");
    }
```


#### void SetDataSource(string he, int amplitude, int freq, int loopCount, int interval, int handShank)

功能描述：
* 配置振动播放器实例的数据源（He震动效果文件）、强度、频率等；
> 注意：双手不能取代左右手，系统维护3个震动播放器，三个播放器相互独立；播放双手的震动播放器之前，系统将会强制停止此前设置的所有的单独的左、右手的震动。

参数|说明
--------|--------
he	| 将要播放的he字符串。推荐he2.0格式，兼容he1.0。
amplitude| 强度，范围[0, 255]
freq| 变频，改变原始信号中的基频（原来的基频增加此值），一般传0
loopCount| 再循环次数，0表示播放完成后不再循环。
interval| 循环间隔，单位毫秒
handShank|左手1；右手2；双手3

调用示例:
```
SDKAPI.Instance.SetDataSource(getblastHeString(), 255, 0, 4, 0, (int)HandShankID.HANDSHANK_BOTH);
```

#### void PrepareHaptic(int index)

功能描述：
* 振动播放器播放前进行数据的预处理，在 SetDataSource()之后StartHaptic之前调用

参数|说明
---|----
index|左手1，右手2，双手3

调用示例:
```
SDKAPI.Instance.PrepareHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void StartHaptic(int index)

功能描述：
* 振动播放器开始播放

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
SDKAPI.Instance.StartHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void PauseHaptic(int index)

功能描述：
* 暂停播放SetDataSource接口指定的he文件，可以通过StartHaptic（）接口从暂停的位置恢复播放。

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
SDKAPI.Instance.PauseHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void StopHaptic(int index)

功能描述：
* 停止播放。如果需要再次播放需要重新SetDataSource()。

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
SDKAPI.Instance.StopHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void UpdateHaptic(int intensity, int freq, int interval, int handShank)

功能描述：
* 用来调整信号的的强度缩放幅度和间隔。

参数|说明
-----|------
intensity|强度缩放比例，范围[0, 255]，255表示信号中标定强度的100%，一般传255
freq|表示变频，在原有信号基频的基础上加此值，一般传0
interval|表示循环播放中每次播放结束到下次开始的时间，取值范围大于0
handShank|左手1；右手2；双手3；

调用示例：
```
SDKAPI.Instance.UpdateHaptic(10, 0, 0, (int)HandShankID.HANDSHANK_BOTH);
```

#### void SeekTo(int millSeconds, int handShank)

功能描述：
* 搜索到he文件的指定位置，如果当前正处于播放状态，则从该位置继续播放。

参数|说明
---|-----
millSeconds|偏离he起始位置的毫秒数
handShank | 左手1；右手2；双手3；

调用示例：
```
SDKAPI.Instance.SeekTo(100, (int)HandShankID.HANDSHANK_BOTH);
```

#### bool IsPlaying(int index)

功能描述：
* 判断当前是否正在播放状态。

参数|说明
---|---
index|左手1，右手2，双手3

返回值|说明
---|----
1| 正在播放状态
0| 未播放状态

调用示例：
```
bool isplaying = SDKAPI.Instance.IsPlaying((int)HandShankID.HANDSHANK_RIGHT);
```

#### int GetDuration(int index)

功能描述：
* 返回SetDataSource接口指定的he文件的总时长，单位是毫秒。需要在PrepareHaptic()后调用，才能获取有效的值。

参数|说明
---|---
index|左手1，右手2，双手3

返回值|说明
---|----
int值|he文件总时长，单位是毫秒

调用示例：
```
int duration = SDKAPI.Instance.GetDuration((int)HandShankID.HANDSHANK_BOTH);
```

<br/>

***

# 音效

## 空间音效

本指南介绍了在BlooXR中为用户提供空间音效体验的第三方开发资源。
> BlooXR 推荐使用Google ResonanceAudio

### Unity AudioSource

* 添加AudioSource组件，设置3D音效。
    * 右键点击创建的Audio Source，选择properties，并设置Spatial Audio
    * <img width="236" alt="1665649891263_2FCD319B-2367-44e8-8178-0EC2599BDCE0" src="https://user-images.githubusercontent.com/112045530/195544990-d03eb48b-8f92-4da5-9a05-93babe5e6837.png">
* 在Project Settings-Audio中配置空间音频插件。
    * 从顶栏中点击打开 Edit-Project Settings，
    * 选择Audio，设置Spatializer Plugin，如下：
    * <img width="628" alt="imgAudio03" src="https://user-images.githubusercontent.com/112045530/195551639-9fec663a-f7cd-4d7b-b323-096619656f4a.png">

### Google Resonance Audio插件

Resonance Audio是一个多平台的空间音频SDK，可提供高保真度、强大的空间音频技术，对于VR游戏和视频的真实体验有很大的帮助。 插件下载地址：[Unity—ResonanceAudio](https://resonance-audio.github.io/resonance-audio/develop/unity/getting-started)




