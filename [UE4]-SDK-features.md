# Input system 

## Haptic effect

> BLOOXR SDK controller vibration API, can be connected to the controller to achieve different haptic effects responses.

### Vibration API reference：

> All BlooXR SDK APIs are declared in the " IBlooOpenXRHMDPlugin.h" file. Developers need to reference this header file by `#include "IBlooOpenXRHMDPlugin.h"` when calling APIs, and get the relevant instances in the CPP file that uses the vibrating APIs in
 your project by 

     IBlooOpenXRHMDPlugin* BlooOpenXRHMDPlugin = IBlooOpenXRHMDPlugin::GetBlooOpenXRHMDInstance();

> Then, developers can implement the haptic controller functions by calling the API methods corresponding to these instances.

#### The vibration effects sample:

Step 1. Create a test Class

* Click "File", and choose the "New C++ Class" to create the test class
    * <img width="450" alt="50865bcc1a3745a62886f33db976af72" src="https://user-images.githubusercontent.com/112045530/201063630-07f529d7-3bc9-4d2f-bf26-8adabe12b7a1.png">
* Choose the Parent Class by your need(in this sample, we choose the Actor Class), and follow the editor's process to create the test Class.
    * <img width="450" alt="cf108cfa80f25976c47e429cbce47490" src="https://user-images.githubusercontent.com/112045530/201064484-bb59350f-a58a-4816-b8b1-0b0c960852b2.png">
    * <img width="450" alt="cf108cfa80f25976c47e429cbce47490" src="https://user-images.githubusercontent.com/112045530/201064522-05583206-85b0-4987-a85b-814827bdb62d.png">

Step 2. Add the dependency module in your project's build file:

`PublicDependencyModuleNames.AddRange(new string[] { "BlooOpenXRHMD" });`

Step 3. Reference the "IBlooOpenXRHMDPlugin.h" file and use the vibration APIs:

```cpp
// Fill out your copyright notice on the Description page of Project Settings.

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

_**The BlooXR integration SDK has 10 vibration APIs, as follows：**_

#### void SetCustomDataSource(int amplitude, int freq, int duration, int loopCount, int interval, int handShank)

Function description: 
* Configuration of the vibration player instance's amplitude, frequency, time duration and etc.
> Note: Both hands cannot replace the left and right hands. The system maintains three vibration players, and the three players(Left-hand player, Right-hand player, and Both hand player) are independent of each other; before playing the vibration player for both hands, the system will force to stop all the previously set individual left-hand and right-hand vibrations.


Parameters|description
-------|--------
amplitude| Intensity, range [0, 255];
freq|Frequency conversion, changes the fundamental frequency in the original signal (the original fundamental frequency increases by this value), generally using 0;
duration|The time duration of the haptic feedback, ranges [48,5000] in milliseconds.
loopCount|The number of re-loops; 0 means no more loops after the playback is finished.
interval|Loop interval, in milliseconds
handShank| Left hand 1; Right hand 2; Both hands 3

Use case：
```
BlooOpenXRHMDPlugin->SetCustomDataSource(255, 0, 3000, 2, 1000, 3);
```

#### void void SetDataSource(string he, int amplitude, int freq, int loopCount, int interval, int handShank)

Function description: 
* Configuration of the vibration player instance's data source(the haptic effect JSON string: the 'he' string), and the amplitude, frequency, and loop counts of the 'he' file.
> Note: Both hands cannot replace the left and right hands. The system maintains three vibration players, and the three players(Left-hand player, Right-hand player, and Both hand player) are independent of each other; before playing the vibration player for both hands, the system will force to stop all the previously set individual left-hand and right-hand vibrations.

Parameters|description
-------|--------
he|The 'he' string you want to play. Recommended he2.0 format, compatible with he1.0;
amplitude| Intensity, range [0, 255];
freq|Frequency conversion, changes the fundamental frequency in the original signal (the original fundamental frequency increases by this value), generally using 0;
loopCount|The number of re-loops; 0 means no more loops after the haptic effect is completed.
interval|Loop interval, in milliseconds
handShank| Left hand 1; Right hand 2; Both hands 3

Use case：
```
BlooOpenXRHMDPlugin->SetDataSource(HapticData, 100, 30, 2, 1000, 3);
```

<br/>

#### void PrepareHaptic(int index)

Function description:
* Pre-processing of data before the vibration player is played, called before StartHaptic after SetDataSource()

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin->PrepareHaptic(3);
```

<br/>

#### void StartHaptic(int index)

Function description:
* Vibrating player to start playing

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin->StartHaptic(3);
```

<br/>

#### void PauseHaptic(int index)

Function description:
* Pause the playback of the 'he' file specified by the SetDataSource interface, and you can resume playback from the paused position using the StartHaptic () interface.

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin-> PauseHaptic (3);
```

<br/>

#### void StopHaptic(int index)

Function description:
* Stops playback. If you need to play again, you need to resetDataSource().

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin-> StopHaptic(3);
```

<br/>

#### void UpdateHaptic(int intensity, int freq, int interval, int handShank)

Function description:
* Used to adjust the intensity scaling amplitude and interval of the signal.

Parameters|description
-------|--------
intensity|Intensity scaling, range [0, 255], 255 means 100% of the calibrated intensity in the signal, generally using 255.
freq|Indicates frequency conversion. Add this value to the original signal base frequency, generally using 0.
interval|The time between the end of each play and the start of the next play in the loop; the value range is greater than 0.
handShank|Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin->UpdateHaptic(10, 0, 0, 3);
```

<br/>

#### void SeekTo(int millSeconds, int handShank)

Function description:
*  Search to the specified position of the 'he' file, and continue playing from that position if it is currently playing.

Parameters|description
-------|--------
millSeconds|The number of milliseconds to deviate from the 'he' starting position
handShank|Left hand 1; Right hand 2; Both hands 3

Use case:
```
BlooOpenXRHMDPlugin->SeekTo(100, 3);
```

#### bool IsPlaying(int index)

Function description:
* Determine whether the current state is playing or not.

Parameters|description
-------|--------
index|Left hand 1; Right hand 2; Both hands 3

Callback |description
----|----
bool value| 1: Playing; 0: Not playing.

Use case:
```
bool isplaying = BlooOpenXRHMDPlugin->IsPlaying(3);
```

#### int GetDuration(int index)

Function description:
* Returns the total duration of the 'he' file specified by the SetDataSource API, in milliseconds. Need to be called after PrepareHaptic() to get a valid value.

Parameters|description
-------|--------
index|Left hand 1; Right hand 2; Both hands 3

Callback |description
----|----
int value| The total length of the 'he' file in milliseconds

Use case:
```
int duration = BlooOpenXRHMDPlugin->GetDuration(3);
```

<br/>

***

# Audio

## Spatial Audio

This guide introduces VR audio experiences with the 3rd party services in Unreal.
> BlooXR recommends using the Google ResonanceAudio

### Download and Build with Google Resonance Audio Plug-ins

Resonance Audio is a multi-platform spatial Audio SDK that provides high-fidelity, powerful spatial Audio technology. It is a great help for real-life VR gaming and video experiences. 

**The download and tutorial link** is https://resonance-audio.github.io/resonance-audio/develop/unreal/getting-started.html

This guide shows you how to set up your development environment and create a spatialized sound effect with the Resonance Audio plugin for Unreal.

> Note: You need to set up plugins for the Android Platform.

