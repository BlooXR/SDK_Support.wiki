# Input system 

## Haptic effect

> BLOOXR SDK controller vibration API, can be connected to the controller to achieve different haptic effects responses.

SAMPLE:

The unity vibration test file is in the "Assets" folder of the SDK package, named "HapticTest.cs". Place this file in your project to test the haptic effect directly.

### Vibration API reference：

> All API interfaces are encapsulated in the "SDKAPI" singleton class declared in the namespace of "SDK_API". When calling the interface, you only need to refer to "SDK_API" through the using method, then get the instance of "SDKAPI" and call the response method. The BlooXR integration SDK has 11 vibration APIs, as follows：

#### void InitHaptic()

Function description: 
* Initialize the vibration module, please run this initialization method before using the vibration function, this interface will create 3 Players in BxrService.

Use case：
```
SDKAPI.Instance.InitHaptic();
```

#### void ReleaseHaptic()

Function description: 
* Release the 3 previously initialized vibration players and pair them with Init.

Use case：
```
SDKAPI.Instance.ReleaseHaptic();
```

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
private void testCustomStartHaptic()
    {
        SDKAPI.Instance.SetCustomDataSource(255, 0, 3000,4, 2000, (int)HandShankID.HANDSHANK_BOTH);
        SDKAPI.Instance.PrepareHaptic((int)HandShankID.HANDSHANK_BOTH);
        SDKAPI.Instance.StartHaptic((int)HandShankID.HANDSHANK_BOTH);
        Debug.Log("Bxr TestCustomStartHaptic have done");
    }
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
SDKAPI.Instance.SetDataSource(getblastHeString(), 255, 0, 4, 0, (int)HandShankID.HANDSHANK_BOTH);
```

#### void PrepareHaptic(int index)

Function description:
* Pre-processing of data before the vibration player is played, called before StartHaptic after SetDataSource()

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
SDKAPI.Instance.PrepareHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void StartHaptic(int index)

Function description:
* Vibrating player to start playing

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
SDKAPI.Instance.StartHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void PauseHaptic(int index)

Function description:
* Pause the playback of the 'he' file specified by the SetDataSource interface, and you can resume playback from the paused position using the StartHaptic () interface.

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
SDKAPI.Instance.PauseHaptic((int)HandShankID.HANDSHANK_BOTH);
```

#### void StopHaptic(int index)

Function description:
* Stops playback. If you need to play again, you need to resetDataSource().

Parameters|description
-------|--------
index| Left hand 1; Right hand 2; Both hands 3

Use case:
```
SDKAPI.Instance.StopHaptic((int)HandShankID.HANDSHANK_BOTH);
```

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
SDKAPI.Instance.UpdateHaptic(10, 0, 0, (int)HandShankID.HANDSHANK_BOTH);
```

#### void SeekTo(int millSeconds, int handShank)

Function description:
*  Search to the specified position of the 'he' file, and continue playing from that position if it is currently playing.

Parameters|description
-------|--------
millSeconds|The number of milliseconds to deviate from the 'he' starting position
handShank|Left hand 1; Right hand 2; Both hands 3

Use case:
```
SDKAPI.Instance.SeekTo(100, (int)HandShankID.HANDSHANK_BOTH);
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
bool isplaying = SDKAPI.Instance.IsPlaying((int)HandShankID.HANDSHANK_RIGHT)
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
int duration = SDKAPI.Instance.GetDuration((int)HandShankID.HANDSHANK_BOTH);
```

<br/>

***

# Audio

## Spatial Audio

This guide introduces VR audio experiences with the 3rd party services in Unity.
> BlooXR recommends using the Google ResonanceAudio

### Unity AudioSource

* Create AudioSource Object and active the spatial audio effect:
    * Add the "AudioSource" component, and set Spatial Audio.
    * <img width="236" alt="1665649891263_2FCD319B-2367-44e8-8178-0EC2599BDCE0" src="https://user-images.githubusercontent.com/112045530/195544990-d03eb48b-8f92-4da5-9a05-93babe5e6837.png">
* You can configure third-party audio plug-ins in ProjectSettings. You can download "ResonanceAudio" and import it into the project.
    * <img width="628" alt="imgAudio03" src="https://user-images.githubusercontent.com/112045530/195551639-9fec663a-f7cd-4d7b-b323-096619656f4a.png">

### Google Resonance Audio Plug-ins

Resonance Audio is a multi-platform spatial Audio SDK that provides high-fidelity, powerful spatial Audio technology. It is a great help for real-life VR gaming and video experiences. The download link is https://resonance-audio.github.io/resonance-audio/develop/unity/getting-started
