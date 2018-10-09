# Table of Conents
- [Quick facts](#quick-facts)
- [Connecting to head tracking API](#connecting)
- [Head tracking calls](#head-tracking-calls)
- [Packet layout](#packet-layout)

# Quick facts:
- Works as REP ZMQ socket listening at port assigned by control service while VRidge is running.
- Uses protobuf-serialized messages 
- All matrix use **column-major** byte layout.
- If you use any of the rotational writes, VRidge will suspend using phone rotational data for few seconds (so the camera doesn't jump around between phone rotation and your rotation). If you don't send rotational data for few seconds (currently: 5), VRidge will resume using phone rotational data.

# Connecting

See [Control channel](control-channel#connecting-to-service-endpoint) page to find out how to connect to this endpoint.

# Head tracking calls

There are multiple packet types that you can send, they can be divided into 3 main categories. See [struct definition](#packet-layout) to see byte layout. All responses return ```ReplyCode: 0``` on success. See [response packets](#response-packets) for error codes.

## Recentering

Send a REQ packet with ```TaskType = 50```.

 ```Data[]``` array is ignored. This is equivalent to using recenter hotkey.

## Changing HMD state

You can notify SteamVR that HMD is outside tracking range. SteamVR currently shuts off display when HMD is outside range.

Send a REQ packet with ```TaskType = 254```. First byte of ```Data[]``` array should be equal to:
```
// Currently tracked.
Active = 0

// Not in tracking range or tracking unavailable due to other reasons.
TempUnavailable = 1
```

## Writing tracking data

Note: Starting with VRidge v2.3, when reprojection-enabled device (Oculus Go, Gear VR, Vive Focus, Daydream phones) is connected, only positional data is allowed to be written ("Sends position only" packet types). These devices already have high quality rotational sensors and the experience can only be worse when paired with detached external rotational tracking system. This doesn't block writing positional data and/or yaw offsets.

|Code|Description|Data[] contents|Data format|VR rotation|VR position|Notes|
|---|---|---|---|---|---|---|
|0|Sends pose matrix (rotation only)|float[16]|4x4 column-major transformation matrix|From the matrix|No change||
|1|Sends rotation matrix|float[9]|3x3 column-major transformation matrix|From the matrix|No change||
|2|Sends raw data|-|-|-|-|Raw phone sensor data, not implemented|
|3|Sends radian rotation and position|float[6]|[pitch(+up), yaw (+to left),roll(+left), X, Y, Z]|From the array|From the array|Rotation uses Euler angles in radians|
|4|Sends quaternion rotation and position|float[7]|[X, Y, Z, W, X, Y, Z] \(quaternion, then position)|From the array|From the array||
|5|Sends position only|float[3]|[X, Y, Z]|From the phone|From the array||

## Providing asynchronous offset ~~([DEPRECATED](https://github.com/RiftCat/vridge-api/issues/15))~~

You can read current phone tracking data, compare it to your own data and set rotational offset that will be applied to each mobile frame. This offset lasts until canceled or restarted. Due to nature of rotational drift it is recommended to update the offset every now and then.

### REQ
|Code|Description|Data[] contents|Data format|Notes|
|---|---|---|---|---|
|200|Requests phone tracking data|null|null|This will block until new phone data is available, see response below|
|201|Sets an offset to be used by future phone data|float[3]|[pitch(+up), yaw (+to left), roll(+left)]|Lasts until shutdown or reset with 210|
|210|Resets async offset|null|null|Resets offset sent with 201|

### REP
|Code|Description|Data[] contents|Data format|Notes|
|---|---|---|---|---|
|1|Sends current phone data|float[6]|[pitch(+up), yaw (+to left), roll(+left), X, Y, Z]|In response to 200. Phone position is always [0,0,0] but this may change in the future.|

#### Warning: 
2.0.3 issue: https://github.com/RiftCat/vridge-api/issues/13

## Providing synchronous offset

This method of drift correction can cause extra latency and is recommended for advanced use cases only.

1. REQ - You request latest pose data. Listen to REP with a blocking call.
2. REP - Server returns latest pose data when it's available.
3. You modify and combine the data with your tracking data.
4. REQ - You send modified data back.
5. REP - Servers sends OK after forwarding your updated data to VR.
6. GOTO 1

This way you can modify phone data in real time but you need to make sure that your algorithms runs as fast as possible. Complete round trip between step 2 and 4 should be less than 1 ms long. 

This loop repeats at least 60 times per second.

### REQ
|Code|Description|Data[] contents|Data format|Notes|
|---|---|---|---|---|
|100|Requests pose data and suspends phone -> VR tracking data stream|null|null|This will block until new phone data is available, see response below|

### REP
|Code|Description|Data[] contents|Data format|Notes|
|---|---|---|---|---|
|1|Sends current phone data|float[6]|[pitch(+up), yaw (+to left), roll(+left), X, Y, Z]|In response to 100. Phone position is always [0,0,0] but this may change in the future.|

After receiving current data you can send your tracking in data in any of the formats listed in [Writing data](#writing-tracking-data) section. You need to be quick in this mode because VR relies on your tracking data stream (phone rotational data is not used directly). 

If you don't send your data for more than few seconds, VRidge will resume using phone rotational data.

#### Warning: 
2.0.3 issue: https://github.com/RiftCat/vridge-api/issues/13

# Packet layout

**Important note**:
 ```Data``` array is always 64 byte long. DataLength holds actual number of meaningful bytes that should be used.

## Request packets

```cs
[ProtoContract]
public struct HeadTrackingRequest
{
	private const int CurrentVersion = 3;

	/// <summary>
	/// Should always be 3 for v3
	/// </summary>
	[ProtoMember(1)]
	public int Version;

	/// <summary>
	/// Describes how API should handle the incoming data.
	/// See Writing tracking data paragraph for task codes.
	/// </summary>        
	[ProtoMember(2)]
	public byte TaskType;

	/// <summary>
	/// Tracking data itself.
	/// </summary>        
	[ProtoMember(3)]
	public byte[] Data;
}
```

## Response packets:

```cs
[ProtoContract]
public struct HeadTrackingResponse
{        
	[ProtoMember(1)]
	public int Version;

	[ProtoMember(2)]
	public byte ReplyCode;

	[ProtoMember(3)]
	public float[] Data;
}
```

You can find those files [here](https://github.com/RiftCat/vridge-api/tree/master/src/VRE.Vridge.API.Client/Messages/v3/HeadTracking).

See full working example in our [demo source code here](https://github.com/RiftCat/vridge-api/blob/master/src/examples/VRE.Vridge.API.DesktopClient/Service/HeadTracking/TrackingService.cs).