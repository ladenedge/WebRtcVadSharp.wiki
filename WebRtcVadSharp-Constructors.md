### Overloads

| Overload| Description |
| :--- | :--- |
| WebRtcVadSharp()| Creates and initializes a WebRTC voice activity detector.|
| WebRtcVadSharp(IWebRtcDll) | Creates and initializes a WebRTC voice activity detector.|


<a name='M-WebRtcVadSharp-WebRtcVad-#ctor'></a>
### WebRtcVadSharp() `constructor`

```
public WebRtcVadSharp();
```

##### Summary

Creates and initializes a WebRTC voice activity detector.

<a name='M-WebRtcVadSharp-WebRtcVad-#ctor-WebRtcVadSharp-WebRtc-IWebRtcVadDll-'></a>
### WebRtcVadSharp(IWebRtcDll) `constructor`

```
public WebRtcVadSharp(IWebRtcDll library);
```

##### Summary

Creates and initializes a WebRTC voice activity detector.

##### Remarks

This constructor injects a WebRTC library for unit testing, rather than depending on the P/Invoke implementation provided by the default constructor.

##### Parameters

| Name | Type | Description |
| :---- | :---- | :----------- |
| library | IWebRtcDll | Interface for the underlying WebRTC library. |