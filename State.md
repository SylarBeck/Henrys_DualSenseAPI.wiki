# State Documentation

This section documents the classes and enumerations related to the input and output states of the DualSense controller.

## Enumerations

### `ButtonDeltaState`

Defines the possible states of a button change.

| Member     | Description                               |
| :--------- | :---------------------------------------- |
| `Pressed`  | The button was just pressed.              |
| `Released` | The button was just released.             |
| `NoChange` | The button's state has not changed.       |

## Classes

### `DualSenseInputState`

Represents all available input variables from a DualSense controller at a given moment. This class parses the raw HID input report into easily accessible properties.

#### Constructors

*   `internal DualSenseInputState()`: Default constructor, initializes all fields to their default values (0, false, or default struct instances).
*   `internal DualSenseInputState(byte[] data, IoMode inputMode, float deadZone)`: Constructs a `DualSenseInputState` by parsing the provided HID input report data.
    *   `data`: The raw byte array containing the HID input report.
    *   `inputMode`: The current `IoMode` (USB or Bluetooth) of the controller, which affects how the data is parsed.
    *   `deadZone`: The joystick dead zone value to apply to analog stick inputs.

#### Properties

**Analog Inputs**

*   `Vec2 LeftAnalogStick { get; private set; }`: The left analog stick's position. Values range from -1 to 1. Positive X is right, positive Y is up.
*   `Vec2 RightAnalogStick { get; private set; }`: The right analog stick's position. Values range from -1 to 1. Positive X is right, positive Y is up.
*   `float L2 { get; private set; }`: The analog value of the L2 trigger, from 0 to 1.
*   `float R2 { get; private set; }`: The analog value of the R2 trigger, from 0 to 1.

**Buttons**

*   `bool SquareButton { get; private set; }`: Status of the Square button.
*   `bool CrossButton { get; private set; }`: Status of the Cross button.
*   `bool CircleButton { get; private set; }`: Status of the Circle button.
*   `bool TriangleButton { get; private set; }`: Status of the Triangle button.
*   `bool DPadUpButton { get; private set; }`: Status of the D-pad Up button.
*   `bool DPadRightButton { get; private set; }`: Status of the D-pad Right button.
*   `bool DPadDownButton { get; private set; }`: Status of the D-pad Down button.
*   `bool DPadLeftButton { get; private set; }`: Status of the D-pad Left button.
*   `bool L1Button { get; private set; }`: Status of the L1 button.
*   `bool R1Button { get; private set; }`: Status of the R1 button.
*   `bool L2Button { get; private set; }`: Status of the L2 button (digital press).
*   `bool R2Button { get; private set; }`: Status of the R2 button (digital press).
*   `bool CreateButton { get; private set; }`: Status of the Create button.
*   `bool MenuButton { get; private set; }`: Status of the Options/Menu button.
*   `bool L3Button { get; private set; }`: Status of the L3 (left stick click) button.
*   `bool R3Button { get; private set; }`: Status of the R3 (right stick click) button.
*   `bool LogoButton { get; private set; }`: Status of the PlayStation logo button.
*   `bool TouchpadButton { get; private set; }`: Status of the touchpad click button.
*   `bool MicButton { get; private set; }`: Status of the microphone mute button.

**Multitouch**

*   `Touch Touchpad1 { get; private set; }`: The first touch point on the touchpad.
*   `Touch Touchpad2 { get; private set; }`: The second touch point on the touchpad.

**6-Axis Sensor**

*   `Vec3 Gyro { get; private set; }`: The gyroscope's rotational axes. Directions are adjusted to follow a left-hand rule. Magnitude is approximately 0 when stationary.
*   `Vec3 Accelerometer { get; private set; }`: The accelerometer's linear axes. Directions are adjusted for standard Newtonian physics. Magnitude is approximately 8000 +/- 100 when stationary (due to gravity).

**Miscellaneous**

*   `BatteryStatus BatteryStatus { get; private set; }`: The current status of the controller's battery.
*   `bool IsHeadphoneConnected { get; private set; }`: Indicates whether headphones are connected to the controller.

### `DualSenseInputStateButtonDelta`

This class captures the changes in button states between two consecutive `DualSenseInputState` readings. It provides properties indicating whether each button was `Pressed`, `Released`, or experienced `NoChange`.

#### Constructors

*   `internal DualSenseInputStateButtonDelta(DualSenseInputState prevState, DualSenseInputState nextState)`: Initializes a new instance of `DualSenseInputStateButtonDelta` by comparing the `prevState` and `nextState` to determine button changes.
    *   `prevState`: The previous `DualSenseInputState`.
    *   `nextState`: The current `DualSenseInputState`.

#### Properties

*   `ButtonDeltaState SquareButton { get; private set; }`: Change status of the Square button.
*   `ButtonDeltaState CrossButton { get; private set; }`: Change status of the Cross button.
*   `ButtonDeltaState CircleButton { get; private set; }`: Change status of the Circle button.
*   `ButtonDeltaState TriangleButton { get; private set; }`: Change status of the Triangle button.
*   `ButtonDeltaState DPadUpButton { get; private set; }`: Change status of the D-pad Up button.
*   `ButtonDeltaState DPadRightButton { get; private set; }`: Change status of the D-pad Right button.
*   `ButtonDeltaState DPadDownButton { get; private set; }`: Change status of the D-pad Down button.
*   `ButtonDeltaState DPadLeftButton { get; private set; }`: Change status of the D-pad Left button.
*   `ButtonDeltaState L1Button { get; private set; }`: Change status of the L1 button.
*   `ButtonDeltaState R1Button { get; private set; }`: Change status of the R1 button.
*   `ButtonDeltaState L2Button { get; private set; }`: Change status of the L2 button.
*   `ButtonDeltaState R2Button { get; private set; }`: Change status of the R2 button.
*   `ButtonDeltaState CreateButton { get; private set; }`: Change status of the Create button.
*   `ButtonDeltaState MenuButton { get; private set; }`: Change status of the Menu button.
*   `ButtonDeltaState L3Button { get; private set; }`: Change status of the L3 button.
*   `ButtonDeltaState R3Button { get; private set; }`: Change status of the R3 button.
*   `ButtonDeltaState LogoButton { get; private set; }`: Change status of the PlayStation logo button.
*   `ButtonDeltaState TouchpadButton { get; private set; }`: Change status of the Touchpad button.
*   `ButtonDeltaState MicButton { get; private set; }`: Change status of the Mic button.
*   `bool HasChanges { get; private set; }`: Indicates whether any button state has changed.

### `DualSenseOutputState`

Represents all configurable output variables for a DualSense controller. This includes rumble, LED states, lightbar color, and adaptive trigger effects.

#### Constructors

*   `public DualSenseOutputState()`: Default constructor, initializes all output properties to their default values.

#### Properties

*   `float LeftRumble { get; set; }`: The intensity of the left motor rumble, as a percentage (0 to 1). Defaults to 0.
*   `float RightRumble { get; set; }`: The intensity of the right motor rumble, as a percentage (0 to 1). Defaults to 0.
*   `MicLed MicLed { get; set; }`: The behavior of the microphone LED. Defaults to `MicLed.Off`.
*   `PlayerLed PlayerLed { get; set; }`: The enabled player indicator LEDs. Defaults to `PlayerLed.None`.
*   `PlayerLedBrightness PlayerLedBrightness { get; set; }`: The brightness of the player indicator LEDs. Defaults to `PlayerLedBrightness.High`.
*   `LightbarBehavior LightbarBehavior { get; set; }`: The behavior of the lightbar. Defaults to `LightbarBehavior.PulseBlue`.
*   `LightbarColor LightbarColor { get; set; }`: The color of the lightbar. Defaults to blue. Requires `LightbarBehavior` to be set to `LightbarBehavior.CustomColor` for custom colors to take effect.
*   `TriggerEffect R2Effect { get; set; }`: The adaptive trigger effect for the R2 trigger. Defaults to `TriggerEffect.Default`.
*   `TriggerEffect L2Effect { get; set; }`: The adaptive trigger effect for the L2 trigger. Defaults to `TriggerEffect.Default`.

## Delegates

### `StatePolledHandler`

```csharp
public delegate void StatePolledHandler(DualSense sender);
```

A delegate for handling state polling events. This event is raised after each successful poll of the controller's input state.

*   `sender`: The `DualSense` instance that was just polled. The `InputState` property of this instance will contain the most recent input data, and its `OutputState` can be updated for the next output cycle.

### `ButtonStateChangedHandler`

```csharp
public delegate void ButtonStateChangedHandler(DualSense sender, DualSenseInputStateButtonDelta changes);
```

A delegate for handling button state changed events. This event is raised only when there are changes in the button states between polls.

*   `sender`: The `DualSense` instance that was just polled.
*   `changes`: A `DualSenseInputStateButtonDelta` object detailing which buttons have changed state (pressed or released).
