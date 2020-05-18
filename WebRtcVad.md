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

<a name='M-WebRtcVadSharp-WebRtcVad-#ctor'></a>
### #ctor() `constructor`

##### Summary

Creates and initializes a WebRTC voice activity detector.

##### Parameters

This constructor has no parameters.

<a name='M-WebRtcVadSharp-WebRtcVad-#ctor-WebRtcVadSharp-WebRtc-IWebRtcVadDll-'></a>
### #ctor(library) `constructor`

##### Summary

Creates and initializes a WebRTC voice activity detector.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| library | [WebRtcVadSharp.WebRtc.IWebRtcVadDll](#T-WebRtcVadSharp-WebRtc-IWebRtcVadDll 'WebRtcVadSharp.WebRtc.IWebRtcVadDll') | Interface for the underlying WebRTC library. |

<a name='P-WebRtcVadSharp-WebRtcVad-FrameLength'></a>
### FrameLength `property`

##### Summary

Gets or sets the frame length when using the audio-only [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[])') overload.
Defaults to [Is10ms](#F-WebRtcVadSharp-FrameLength-Is10ms 'WebRtcVadSharp.FrameLength.Is10ms').

<a name='P-WebRtcVadSharp-WebRtcVad-OperatingMode'></a>
### OperatingMode `property`

##### Summary

Gets or sets the aggressiveness of the detection.
Defaults to [HighQuality](#F-WebRtcVadSharp-OperatingMode-HighQuality 'WebRtcVadSharp.OperatingMode.HighQuality').

##### See Also

- [WebRtcVadSharp.WebRtcVad.OperatingMode](#P-WebRtcVadSharp-WebRtcVad-OperatingMode 'WebRtcVadSharp.WebRtcVad.OperatingMode')

<a name='P-WebRtcVadSharp-WebRtcVad-SampleRate'></a>
### SampleRate `property`

##### Summary

Gets or sets the sample rate when using the audio-only [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[])') overload.
Defaults to [Is8kHz](#F-WebRtcVadSharp-SampleRate-Is8kHz 'WebRtcVadSharp.SampleRate.Is8kHz').

<a name='M-WebRtcVadSharp-WebRtcVad-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Dispose the underlying WebRTC resources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to dispose managed resources. |

<a name='M-WebRtcVadSharp-WebRtcVad-Dispose'></a>
### Dispose() `method`

##### Summary

Dispose the underlying WebRTC resources.

##### Parameters

This method has no parameters.

<a name='M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]-'></a>
### HasSpeech(audioFrame) `method`

##### Summary

Test whether the supplied frame contains speech.

##### Returns

if the provided frame contains speech, otherwise .

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| audioFrame | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Single frame of audio. |

##### Remarks

The supplied frame must be encoded according to [SampleRate](#P-WebRtcVadSharp-WebRtcVad-SampleRate 'WebRtcVadSharp.WebRtcVad.SampleRate') and [FrameLength](#P-WebRtcVadSharp-WebRtcVad-FrameLength 'WebRtcVadSharp.WebRtcVad.FrameLength').
To test a frame at other rates or length, either re-set the appropriate properties, or use the
standalone overload [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[],WebRtcVadSharp-SampleRate,WebRtcVadSharp-FrameLength- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[],WebRtcVadSharp.SampleRate,WebRtcVadSharp.FrameLength)').

<a name='M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[],WebRtcVadSharp-SampleRate,WebRtcVadSharp-FrameLength-'></a>
### HasSpeech(audioFrame,sampleRate,frameLength) `method`

##### Summary

Test whether the supplied frame contains speech.

##### Returns

if the provided frame contains speech, otherwise .

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| audioFrame | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Single frame of audio. |
| sampleRate | [WebRtcVadSharp.SampleRate](#T-WebRtcVadSharp-SampleRate 'WebRtcVadSharp.SampleRate') | The sample rate used to encode `audioFrame`. |
| frameLength | [WebRtcVadSharp.FrameLength](#T-WebRtcVadSharp-FrameLength 'WebRtcVadSharp.FrameLength') | The length of the frame in `audioFrame`. |

##### Remarks

This overload ignores the [SampleRate](#P-WebRtcVadSharp-WebRtcVad-SampleRate 'WebRtcVadSharp.WebRtcVad.SampleRate') and [FrameLength](#P-WebRtcVadSharp-WebRtcVad-FrameLength 'WebRtcVadSharp.WebRtcVad.FrameLength') properties.
To avoid passing the rate and length on each call, use the [HasSpeech](#M-WebRtcVadSharp-WebRtcVad-HasSpeech-System-Byte[]- 'WebRtcVadSharp.WebRtcVad.HasSpeech(System.Byte[])')
overload instead.