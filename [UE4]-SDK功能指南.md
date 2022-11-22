# 输入系统

本指南介绍了BlooXR为开发者提供的手柄交互以及震动功能。

## 手柄 Controller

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

### 震动效果

目前SDK新增手柄震动API接口，可以连接手柄实现不同的震动特效响应。

>震动API：
所有API接口都在” IBlooOpenXRHMDPlugin.h”文件中声明，在调用接口时需通过`#include "IBlooOpenXRHMDPlugin.h"`来引用该头文件，然后在使用震动接口的cpp文件中通过
`IBlooOpenXRHMDPlugin* BlooOpenXRHMDPlugin = IBlooOpenXRHMDPlugin::GetBlooOpenXRHMDInstance();`
来获取相关实例，之后通过调用实例对应API方法即可实现震动功能。

#### 震动示例：具体操作可参考以下步骤
1. 创建测试类
    * 点击编辑器菜单“文件”，选择“新增C++类”创建测试类       
        * <img width="450" alt="e2aa35bc1d9b9c91c4522682cbc1b2f" src="https://user-images.githubusercontent.com/112045530/201046464-d6149781-0fda-4edc-a97e-42e9c83971f4.png">
    * 根据自身需要，选择新建测试类所要继承的父类类别（示例中选择了Actor类），根据编辑器提示创建测试类
        * <img width="450" alt="b9cb759dfe66ac0a635a126f256b110" src="https://user-images.githubusercontent.com/112045530/201046899-2956f0bd-bd57-4f0c-83f9-d7c01284aeaa.png">
        * <img width="450" alt="3abaeb4f01a421623dd35900bf860ba" src="https://user-images.githubusercontent.com/112045530/201049418-61121f9d-684c-4fbc-b2c2-56a188e784a5.png">
2. 在工程C++类的build文件中增加BlooXR的依赖模块
```
PublicDependencyModuleNames.AddRange(new string[] { "BlooOpenXRHMD" });
```
3. 在测试类的cpp文件中引用震动API头文件并调用震动相关方法
```h
// This is "MyActor.h" file 这段代码是“MyActor.h”头文件中的代码。
// Fill out your copyright notice on the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MyActor.generated.h"

DECLARE_LOG_CATEGORY_EXTERN(LogBlooOpenXRPluginTest, Log, All);

UCLASS()
class BLOOOPENXRTEST_API AMyActor : public AActor
{
	GENERATED_BODY()
	
public:	
	// Sets default values for this actor's properties
	AMyActor();

protected:
	// Called when the game starts or when spawned
	virtual void BeginPlay() override;

	void OnSeekCompletedCallBackBoth(int v);
	void OnPlayerStateChangedCallBackBoth(int v);

public:	
	// Called every frame
	virtual void Tick(float DeltaTime) override;

};

```
```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#include "MyActor.h"

//#include "Logging//LogMacros.h"
#include "CoreMinimal.h"

DEFINE_LOG_CATEGORY(LogBlooOpenXRPluginTest);

#if PLATFORM_ANDROID
#include "IBlooOpenXRHMDPlugin.h"
#endif

// callbacks
void AMyActor::OnSeekCompletedCallBackBoth(int v)
{
	UE_LOG(LogBlooOpenXRPluginTest, Log, TEXT("OnSeekCompletedCallBackBoth %d."), v);
}

void AMyActor::OnPlayerStateChangedCallBackBoth(int v)
{
	UE_LOG(LogBlooOpenXRPluginTest, Log, TEXT("OnPlayerStateChangedCallBackBoth %d."), v);
}


// Sets default values
AMyActor::AMyActor()
{
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;
}

// Called when the game starts or when spawned
void AMyActor::BeginPlay()
{
	Super::BeginPlay();
	
#if PLATFORM_ANDROID
	IBlooOpenXRHMDPlugin* BlooOpenXRHMDPlugin = IBlooOpenXRHMDPlugin::GetBlooOpenXRHMDInstance();
	if (BlooOpenXRHMDPlugin != nullptr)
	{
		FString HeStr = FString(TEXT("{\
			\"Metadata\": {\
			\"Created\": \"2021 - 02 - 23\",\
				\"Description\" : \"Haptic editor design\",\
				\"Version\" : 1\
		},\
			\"Pattern\" : [\
			{\
			\"Event\": {\
			\"Duration\": 260,\
				\"Parameters\" : {\
				\"Curve\": [\
				{\
					\"Frequency\": -33,\
						\"Intensity\" : 0.0,\
						\"Time\" : 0\
				},\
						{\
							\"Frequency\": 63,\
							\"Intensity\" : 1.0,\
							\"Time\" : 44\
						},\
						{\
							\"Frequency\": -5,\
							\"Intensity\" : 1.0,\
							\"Time\" : 79\
						},\
						{\
							\"Frequency\": -14,\
							\"Intensity\" : 0.0,\
							\"Time\" : 260\
						}\
				],\
					\"Frequency\": 30,\
						\"Intensity\" : 100\
			},\
				\"Type\": \"continuous\",\
						\"RelativeTime\" : 0\
		}\
	}\
			]\
}"));

		//FString HeStr = FString(TEXT("{\"Metadata\": {\"Created\": \"2021 - 02 - 23\",\"Description\" : \"Haptic editor design\",\"Version\" : 1},\"Pattern\" : [{\"Event\": {\"Duration\": 260,\"Parameters\" : {\"Curve\": [{\"Frequency\": -33,\"Intensity\" : 0.0,\"Time\" : 0},{\
		//					\"Frequency\": 63,\"Intensity\" : 1.0,\"Time\" : 44},{\"Frequency\": -5,\"Intensity\" : 1.0,\"Time\" : 79},{\"Frequency\": -14,\"Intensity\" : 0.0,\"Time\" : 260}\"Frequency\": 30,\"Intensity\" : 100},\"Type\": \"continuous\",\"RelativeTime\" : 0}}]}"));

		//BlooOpenXRHMDPlugin->SetDataSource(HeStr, 100, 30, 2, 1000, 3);
		BlooOpenXRHMDPlugin->SetCustomDataSource(255, 0, 2000, 3, 1000, 3);
		BlooOpenXRHMDPlugin->PrepareHaptic(3);
		BlooOpenXRHMDPlugin->StartHaptic(3);
	}
	else
	{
		UE_LOG(LogBlooOpenXRPluginTest, Error, TEXT("Failed to get IBlooOpenXRHMDPlugin."));
	}
#endif
}

// Called every frame
void AMyActor::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);

}

```

<br/>

_**此版本SDK封装有10个API，如下：**_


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
BlooOpenXRHMDPlugin->SetCustomDataSource(255, 0, 3000, 2, 1000, 3);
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
BlooOpenXRHMDPlugin->SetDataSource(HapticData, 100, 30, 2, 1000, 3);
```

#### void PrepareHaptic(int index)

功能描述：
* 振动播放器播放前进行数据的预处理，在 SetDataSource()之后StartHaptic之前调用

参数|说明
---|----
index|左手1，右手2，双手3

调用示例:
```
BlooOpenXRHMDPlugin->PrepareHaptic(3);
```

#### void StartHaptic(int index)

功能描述：
* 振动播放器开始播放

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
BlooOpenXRHMDPlugin->StartHaptic(3);
```

#### void PauseHaptic(int index)

功能描述：
* 暂停播放SetDataSource接口指定的he文件，可以通过StartHaptic（）接口从暂停的位置恢复播放。

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
BlooOpenXRHMDPlugin-> PauseHaptic(3);
```

#### void StopHaptic(int index)

功能描述：
* 停止播放。如果需要再次播放需要重新SetDataSource()。

参数|说明
---|---
index|左手1，右手2，双手3

调用示例：
```
BlooOpenXRHMDPlugin-> StopHaptic(3);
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
BlooOpenXRHMDPlugin->UpdateHaptic(10, 0, 0, 3);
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
BlooOpenXRHMDPlugin->SeekTo(100, 3);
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
bool isplaying = BlooOpenXRHMDPlugin->IsPlaying(3);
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
int duration = BlooOpenXRHMDPlugin->GetDuration(3);
```

<br/>

***

# 音效

## 空间音效

本指南介绍了在BlooXR中为用户提供空间音效体验的第三方开发资源。
> BlooXR 推荐使用Google ResonanceAudio

下载并使用Google Resonance Audio Plug-ins：

Resonance Audio是一个多平台的空间音频SDK，可提供高保真度、强大的空间音频技术，对于VR游戏和视频的真实体验有很大的帮助。 插件下载和入门指南地址：[Unreal-Resonance Audio](https://resonance-audio.github.io/resonance-audio/develop/unreal/getting-started.html)。 该指南向将您展示如何设置开发环境并使用 Unreal 的 Resonance Audio 插件创建空间化音效。

> **Caution 注意**: <br/> 需要面向Android平台进行开发和使用改插件
