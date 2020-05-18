## [WebRtcVad](../blob/master/WebRtcVadSharp/WebRtcVad.cs) `type`

##### Namespace

WebRtcVadSharp

##### Summary

A .NET adapter for WebRTC's voice activity detection library.

##### Remarks

Because the underlying WebRTC library has robust (and fast) error checking
of its own, this class primarily validates input arguments the raw
WebRTC calls have failed to provide specific information about what went
wrong. This approach avoids costly enum conversions/validations until a
failure state obtains, at which point performance presumably doesn't matter.

### Constructors

| Constructor | Description |
| :--- | :--- |
| WebRtcVadSharp()| Creates and initializes a WebRTC voice activity detector.|
| WebRtcVadSharp(IWebRtcDll) | Creates and initializes a WebRTC voice activity detector.|

### Properties

| Property| Description |
| :--- | :--- |
| [FrameLength](M-WebRtcVadSharp-WebRtcVad-#ctor)| Gets or sets the frame length when using the audio-only [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[])') overload. Defaults to [Is10ms](#F-WebRtcVadSharp-FrameLength-Is10ms 'WebRtcVadSharp.FrameLength.Is10ms').|
| [OperatingMode]() | Gets or sets the aggressiveness of the detection. Defaults to [HighQuality](#F-WebRtcVadSharp-OperatingMode-HighQuality 'WebRtcVadSharp.OperatingMode.HighQuality').|
| [SampleRate]() | Gets or sets the sample rate when using the audio-only [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[])') overload. Defaults to [Is8kHz](#F-WebRtcVadSharp-SampleRate-Is8kHz 'WebRtcVadSharp.SampleRate.Is8kHz'). |

### Methods

| Method | Description |
| :--- | :--- |
| HasSpeech(byte[]) | Test whether the supplied frame contains speech.|
| HasSpeech(byte[],SampleRate,FrameLength) | Test whether the supplied frame contains speech.|
