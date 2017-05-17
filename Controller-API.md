# Table of Conents
- [Quick facts](#quick-facts)
- [Connecting](#connecting)
- [Sending controller state](#sending-controller-state)
- [Packet layout](#packet-layout)
- [Full example](#full-example)

# Quick facts:
- Works as REP ZMQ socket listening at port assigned by control service while VRidge is running.
- All matrix use column-major byte layout.
- Uses binary-serialized messages 
- Once you send controller state, it's used until you override it.
- Haptic pulses are handled by broadcast channel based on PUB-SUB architecture - [see here](https://github.com/RiftCat/vridge-api/wiki/Listening-to-haptic-feedback)

# Connecting

See [Control channel](control-channel#connecting-to-service-endpoint) page to find out how to connect to this endpoint.

# Sending controller state

Controller protocol is stateless. Once you send controller state it will be there in the given state until you update it or mark it as disabled.

Sending controller state is as easy as this:

```cs
// VRController struct is defined at the bottom of this page
public void SendControllerData(VRController state)
{
	controller = new ControllerRequest();
	controller.Version = 1;
	controller.Origin = (byte)ControllerOrigin.Zero;
	controller.TaskType = (byte)ControllerTask.SendFullState;
	controller.ControllerState = state; 
	SendMessage(controller); // Serializes struct to byte[] and sends it as REQ
}
```

A controller should appear in VR space. You can use multiple controllers (they need different ```ControllerRequest.Id```s).

# Packet layout

## Request packets

```cs
[StructLayout(LayoutKind.Sequential, Pack = 4)]
public struct ControllerRequest 
{
	public int Version; // 1	
	public byte TaskType;
	public byte Origin;
			
	public VRController ControllerState;
}
```

Task and origin use constants found below.

```cs
    public enum ControllerTask
    {
        /// <summary>
        /// Packet closes your controller API connection and lets other clients use it.
        /// </summary>        
        Disconnect = 255,

        /// <summary>
        /// Packet contains full controller state as defined in <see cref="VRController"/> struct.
        /// It will be used immediately.
        /// </summary>
        SendFullState = 1,        
    }

    public enum ControllerOrigin
    {
        /// <summary>
        /// Used by controllers that use their own coordinate space. 
        /// Using Tracking API is highly recommended in this scenario.
        /// </summary>
        Zero = 0,

        // Used by controllers with tracking systems attached to head (e.g. Leap Motion, Finch Shift)
        //[NYI] Head = 1
    }
```

VRController is described like this.

```cs
[StructLayout(LayoutKind.Sequential, Size = 132)]
public struct VRController
{
    public int ControllerId; // multiple controllers need different Ids
    public int Status;       // 0 == active, 1 == connected but not tracked, 2 == gone

    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 16)]
    public float[] OrientationMatrix; // column-major flattened 4x4 matrix with rotation and position

    public VRControllerState_t ButtonState;
}
```

State structs are 1:1 mapping from OpenVR API

```cs
    /// <summary>
    /// See VRControllerState_t in OpenVR docs.
    /// </summary>
    [StructLayout(LayoutKind.Sequential, Size = 60)]
    public struct VRControllerState_t
    {
        public uint unPacketNum;
        public ulong ulButtonPressed;
        public ulong ulButtonTouched;
        public VRControllerAxis_t rAxis0;
        public VRControllerAxis_t rAxis1;
        public VRControllerAxis_t rAxis2;
        public VRControllerAxis_t rAxis3;
        public VRControllerAxis_t rAxis4;
    }
```

```cs
    [StructLayout(LayoutKind.Sequential, Size = 8)]
    public struct VRControllerAxis_t
    {
        public float x;
        public float y;

        public VRControllerAxis_t(float x, float y)
        {
            this.x = x;
            this.y = y;
        }
    }
```

## Response packets:

Response is simpler.

```cs
[StructLayout(LayoutKind.Sequential, Pack = 4)]
public struct ControllerStateResponse
{        
	public int  Version;         
	public byte ReplyCode;       

	public enum Response
	{
		/// <summary>
		/// In response to disconnect request.
		/// </summary>
		Disconnecting = 255,

		/// <summary>
		/// When request was not understood
		/// </summary>
		BadRequest = 254,

		AcceptedYourData = 0,            
	}        
}   
```

You can find those files [here](../../tree/master/src/VRE.Vridge.API.Client/Messages/v2/Controller).


# Full example

If you need full example with matrix transformations and button mask building, look below:

```cs
public void SendControllerState(
	// Controller ID
	int controllerId, 

	// Absolute position in meters
	double positionX, 
	double positionY,
	double positionZ, 

	// Rotation in degrees
	double yaw, 
	double pitch, 
	double roll, 

	// Trackpad state [-1,1]
	double analogX, 
	double analogY, 

	// Trigger state
	double analogTrigger, 

	// Button states
	bool isMenuPressed,
	bool isSystemPressed)
{

	// See openvr.h in OpenVR SDK for mappings and masks
	// https://github.com/ValveSoftware/openvr/blob/master/headers/openvr.h

	var buttons = new VRControllerState_t()
	{
		rAxis0 = new VRControllerAxis_t((float) analogX, (float) analogY),      // Touchpad
		rAxis1 = new VRControllerAxis_t((float) analogTrigger, 0),              // Trigger
		rAxis2 = new VRControllerAxis_t(0, 0),
		rAxis3 = new VRControllerAxis_t(0, 0),
		rAxis4 = new VRControllerAxis_t(0, 0),
		ulButtonPressed = BuildButtonPressedMask(isMenuPressed, isSystemPressed, analogX),
		ulButtonTouched = BuildButtonTouchedMask(true, true), 
		unPacketNum = ++packetNum

	};

	var controller = new VRController()
	{
		ButtonState = buttons,
		Status = 0,
		ControllerId = controllerId,
		OrientationMatrix = BuildControllerMatrix(positionX, positionY, positionZ, yaw, pitch, roll).FlattenAsColumnMajor()
	};
	
	proxy.SendControllerData(controller);
}

private ulong BuildButtonPressedMask(bool isMenuPressed, bool isSystemPressed, double analogX)
{
	// Maps readable state into OpenVR packed ulong
	ulong mask = 0;

	if (isMenuPressed) mask |= ButtonMask.ApplicationMenu;
	if (isSystemPressed) mask |= ButtonMask.System;

	return mask;
}

private ulong BuildButtonTouchedMask(bool isTouchpadTouched, bool isTriggerTouched)
{
	ulong mask = 0;
	
	if (isTouchpadTouched) mask |= ButtonMask.Touchpad;
	if (isTriggerTouched)  mask |= ButtonMask.Trigger;            

	return mask;
}

private Matrix3D BuildControllerMatrix(double x, double y, double z, double yaw, double pitch, double roll)
{
	Matrix3D m = new Matrix3D();
	 
	m.Rotate(Helpers.QuaternionFromYawPitchRoll(
		(float) MathHelpers.DegToRad(yaw),
		(float) MathHelpers.DegToRad(pitch),
		(float) MathHelpers.DegToRad(roll)));

	m.Translate(new Vector3D(x, y, z));

	return m;
}

public void SendControllerData(VRController state)
{
    controller = new ControllerRequest();
    controller.Version = 1;
    controller.Origin = (byte)ControllerOrigin.Zero;
    controller.TaskType = (byte)ControllerTask.SendFullState;
    controller.ControllerState = state; 
    SendMessage(controller); // Serializes struct to byte[] and sends it as REQ
}

```

This example will be soon available as WPF desktop app with some sort of visualization.