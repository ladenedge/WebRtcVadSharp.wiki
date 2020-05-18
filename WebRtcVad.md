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
| [WebRtcVad()](WebRtcVad-Constructors)| Creates and initializes a WebRTC voice activity detector.|
| [WebRtcVad(IWebRtcDll)](WebRtcVad-Constructors) | Creates and initializes a WebRTC voice activity detector.|

### Properties

| Property| Description |
| :--- | :--- |
| [FrameLength](WebRtcVad.FrameLength)| Gets or sets the frame length when using the audio-only [HasSpeech(byte[])](WebRtcVad.HasSpeech()) overload. Defaults to `Is10ms`.|
| [OperatingMode](WebRtcVad.OperatingMode) | Gets or sets the aggressiveness of the detection. Defaults to `HighQuality`.|
| [SampleRate](WebRtcVad.SampleRate) | Gets or sets the sample rate when using the audio-only [HasSpeech(byte[])](WebRtcVad.HasSpeech()) overload. Defaults to `Is8kHz`. |

### Methods

| Method | Description |
| :--- | :--- |
| [Dispose()](WebRtcVad.Dispose()) | Dispose the underlying WebRTC resources. |
| [HasSpeech(byte[])](WebRtcVad.HasSpeech()) | Test whether the supplied frame contains speech.|
| [HasSpeech(byte[],SampleRate,FrameLength)](WebRtcVad.HasSpeech()) | Test whether the supplied frame contains speech.|
