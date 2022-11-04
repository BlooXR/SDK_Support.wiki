# Input system 

## Haptic effect

> BLOOXR SDK controller vibration API, can be connected to the controller to achieve different haptic effects responses.

SAMPLE:

- 

### Vibration API reference：

> All BlooXR SDK APIs are declared in the " IBlooOpenXRHMDPlugin.h" file. Developers need to reference this header file by `#include "IBlooOpenXRHMDPlugin.h"` when calling APIs, and get the relevant instances in the CPP file that uses the vibrating APIs in
 your project by 

     `IBlooOpenXRHMDPlugin* BlooOpenXRHMDPlugin = IBlooOpenXRHMDPlugin::GetBlooOpenXRHMDInstance();`

> Then, developers can implement the controller haptic functions by calling the API methods corresponding to these instances.

<br/>

The BlooXR integration SDK has 9 vibration APIs, as follows：

<br/>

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
BlooOpenXRHMDPlugin->SetCustomDataSource(255, 0, 3000, 2, 1000, 3);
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

This guide introduces VR audio experiences with the 3rd party services in Unity.
> BlooXR recommends using the Google ResonanceAudio

### Unreal AudioSource



### Google Resonance Audio Plug-ins

Resonance Audio is a multi-platform spatial Audio SDK that provides high-fidelity, powerful spatial Audio technology. It is a great help for real-life VR gaming and video experiences. The download link is https://resonance-audio.github.io/resonance-audio/develop/unreal/getting-started.html
