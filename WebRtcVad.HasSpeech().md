
### Overloads

| Overload | Description |
| :--- | :--- |
| HasSpeech(byte[]) | Test whether the supplied frame contains speech.|
| HasSpeech(byte[],SampleRate,FrameLength) | Test whether the supplied frame contains speech.|

### HasSpeech(byte[]) `method`

```
public bool HasSpeech(byte[] audioFrame);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Single frame of audio. |

##### Remarks

The supplied frame must be encoded according to [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength).
To test a frame at other rates or length, either re-set the appropriate properties, or use the
standalone overload `HasSpeech(byte[], SampleRate, FrameLength)`.

### HasSpeech(byte[], SampleRate, FrameLength) `method`

```
public bool HasSpeech(byte[] audioFrame, SampleRate sampleRate, FrameLength frameLength);
```

##### Summary

Test whether the supplied frame contains speech.

##### Returns

**true** if the provided frame contains speech, otherwise **false**.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| audioFrame | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Single frame of audio. |
| sampleRate | [SampleRate](WebRtcVadSharp.SampleRate) | The sample rate used to encode `audioFrame`. |
| frameLength | [FrameLength](WebRtcVadSharp.FrameLength) | The length of the frame in `audioFrame`. |

##### Remarks

This overload ignores the [SampleRate](WebRtcVad.SampleRate) and [FrameLength](WebRtcVad.FrameLength) properties.
To avoid passing the rate and length on each call, use the `HasSpeech(byte[])` overload instead.