## 输入系统

### 手柄


***

### 震动效果

> 目前SDK新增手柄震动API接口，可以连接手柄实现不同的震动特效响应。
> 测试用例
> unity震动测试文件在SDK包中“Assets”文件夹下，测试文件名为“HapticTest.cs”，放置工程中可以直接测试震动效果。

震动API：
所有API接口都封装在” SDK_API”的namespace中声明的“SDKAPI”单例类，所以在调用接口时只需通过using方法引用“SDK_API”后，获取“SDKAPI”实例后调用响应方法即可。此版本SDK封装有11个API，如下：

#### void InitHaptic()

功能描述：
* 初始化震动模块，使用AAC功能前，请先运行此初始化方法,此接口将在BxrService内创建3个Player。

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

#### void SetDataSource(string he, int amplitude, int freq, int loopCount, int interval, int handShank)

功能描述：
 * 配置振动播放器实例的数据源、强度、频率等；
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

功能描述