
### Overloads

| Overload | Description |
| :--- | :--- |
| HasSpeech(byte[]) | Test whether the supplied frame contains speech.|
| HasSpeech(short[]) | Test whether the supplied frame contains speech.|
| HasSpeech(IntPtr) | Test whether the supplied frame contains speech.|
| HasSpeech(byte[], SampleRate, FrameLength) | Test whether the supplied frame contains speech.|
| HasSpeech(short[], SampleRate, FrameLength) | Test whether the supplied frame contains speech.|
| HasSpeech(IntPtr, SampleRate, FrameLength) | Test whether the supplied frame contains speech.|

### HasSpeech(byte[]) `method`

```csharp
public bool HasSpeech(byte[] audioFrame);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte) | Single frame of audio. |

##### Remarks

The supplied frame must be encoded according to [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength).
To test a frame at other rates or length, either re-set the appropriate properties, or use the
standalone overload `HasSpeech(byte[], SampleRate, FrameLength)`.

### HasSpeech(short[]) `method`

```csharp
public bool HasSpeech(short[] audioFrame);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Int16[]](https://docs.microsoft.com/en-us/dotnet/api/system.int16) | Single frame of audio. |

##### Remarks

The supplied frame must be encoded according to [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength).
To test a frame at other rates or length, either re-set the appropriate properties, or use the
standalone overload `HasSpeech(short[], SampleRate, FrameLength)`.

### HasSpeech(IntPtr) `method`

```csharp
public bool HasSpeech(IntPtr audioFrame);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/system.intptr) | Single frame of audio. |

##### Remarks

The supplied frame must be encoded according to [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength).
To test a frame at other rates or length, either re-set the appropriate properties, or use the
standalone overload `HasSpeech(IntPtr, SampleRate, FrameLength)`.

### HasSpeech(byte[], SampleRate, FrameLength) `method`

```csharp
public bool HasSpeech(byte[] audioFrame, SampleRate sampleRate, FrameLength frameLength);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte) | Single frame of audio. |
| sampleRate | [SampleRate](SampleRate-Enum) | The sample rate used to encode `audioFrame`. |
| frameLength | [FrameLength](FrameLength-Enum) | The length of the frame in `audioFrame`. |

##### Remarks

This overload ignores the [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength) properties.
To avoid passing the rate and length on each call, use the `HasSpeech(byte[])` overload instead.

### HasSpeech(short[], SampleRate, FrameLength) `method`

```csharp
public bool HasSpeech(short[] audioFrame, SampleRate sampleRate, FrameLength frameLength);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Int16[]](https://docs.microsoft.com/en-us/dotnet/api/system.int16) | Single frame of audio. |
| sampleRate | [SampleRate](SampleRate-Enum) | The sample rate used to encode `audioFrame`. |
| frameLength | [FrameLength](FrameLength-Enum) | The length of the frame in `audioFrame`. |

##### Remarks

This overload ignores the [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength) properties.
To avoid passing the rate and length on each call, use the `HasSpeech(short[])` overload instead.

### HasSpeech(IntPtr, SampleRate, FrameLength) `method`

```csharp
public bool HasSpeech(IntPtr audioFrame, SampleRate sampleRate, FrameLength frameLength);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.IntPtr](https://docs.microsoft.com/en-us/dotnet/api/system.intptr) | Single frame of audio. |
| sampleRate | [SampleRate](SampleRate-Enum) | The sample rate used to encode `audioFrame`. |
| frameLength | [FrameLength](FrameLength-Enum) | The length of the frame in `audioFrame`. |

##### Remarks

This overload ignores the [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength) properties.
To avoid passing the rate and length on each call, use the `HasSpeech(IntPtr)` overload instead.