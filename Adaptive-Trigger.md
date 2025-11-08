# AdaptiveTrigger Documentation

The `AdaptiveTrigger.cs` file defines the types and classes used to control the adaptive trigger functionality of the DualSense controller. This includes various effects that can be applied to the L2 and R2 triggers.

## Enumerations

### `TriggerEffectType`

An internal enumeration that defines the different types of trigger effects that can be applied.

| Member                 | Value | Description                               |
| :--------------------- | :---- | :---------------------------------------- |
| `ContinuousResistance` | `0x01` | Applies continuous resistance to the trigger. |
| `SectionResistance`    | `0x02` | Applies resistance over a specific section of the trigger's travel. |
| `Vibrate`              | `0x26` | Makes the trigger vibrate.                 |
| `Calibrate`            | `0xFC` | Initiates a calibration sequence for the trigger. |
| `Default`              | `0x00` | No special effect; default trigger behavior. |

## Classes

### `TriggerEffect`

A base class for all adaptive trigger effects. It contains internal properties used to configure the specific effect on the DualSense controller.

#### Properties (Internal)

*   `InternalEffect`: Stores the `TriggerEffectType` of the effect.
*   `InternalStartPosition`: Used for effects that apply resistance, indicating the start position as a percentage (0-1).
*   `InternalEndPosition`: Used for section resistance, indicating the end position as a percentage (0-1).
*   `InternalStartForce`: Used for `Vibrate` effects, indicating the force at the start of the press (0-1).
*   `InternalMiddleForce`: Used for `Vibrate` effects, indicating the force at the middle of the press (0-1).
*   `InternalEndForce`: Used for `Vibrate` effects, indicating the force at the end of the press (0-1).
*   `InternalKeepEffect`: Used for `Vibrate` effects, indicating whether to keep the effect after the trigger is fully pressed.
*   `InternalVibrationFrequency`: Used for `Vibrate` effects, indicating the vibration frequency in Hz.

#### Static Fields

*   `static readonly TriggerEffect Default`: Represents the default trigger effect with no resistance.
*   `static readonly TriggerEffect Calibrate`: Represents a calibration sequence for the trigger.

### `TriggerEffect.SimpleEffect` (Sealed Class)

An internal sealed class used to represent simple trigger effects that only set the mode byte.

### `TriggerEffect.Continuous` (Sealed Class)

Represents a continuous resistance effect applied to the trigger.

#### Constructor

*   `Continuous(float startPosition, float forcePercentage)`
    *   `startPosition`: Start position of the resistance, as a percentage (from 0 to 1).
    *   `forcePercentage`: The resistance force, as a percentage (from 0 to 1).

#### Properties

*   `float StartPosition`: Gets the start position of the resistance.
*   `float Force`: Gets the resistance force.

### `TriggerEffect.Section` (Sealed Class)

Represents an effect that applies resistance over a specific section of the trigger's travel.

#### Constructor

*   `Section(float startPosition, float endPosition)`
    *   `startPosition`: The start position of the resistance, as a percentage (from 0 to 1).
    *   `endPosition`: The end position of the resistance, as a percentage (from 0 to 1).

#### Properties

*   `float StartPosition`: Gets the start position of the resistance.
*   `float EndPosition`: Gets the end position of the resistance.

### `TriggerEffect.Vibrate` (Sealed Class)

Represents a vibration effect applied to the trigger.

#### Constructor

*   `Vibrate(byte vibrationFreqHz, float startForce, float middleForce, float endForce, bool keepEffect = true)`
    *   `vibrationFreqHz`: The vibration frequency in hertz.
    *   `startForce`: The force at the start of the press, as a percentage (from 0 to 1).
    *   `middleForce`: The force at the middle of the press, as a percentage (from 0 to 1).
    *   `endForce`: The force at the end of the press, as a percentage (from 0 to 1). Requires `keepEffect` to be set.
    *   `keepEffect`: Whether to enable the effect after the trigger is fully pressed. Defaults to `true`.

#### Properties

*   `float StartForce`: Gets the force at the start of the press.
*   `float MiddleForce`: Gets the force at the middle of the press.
*   `float EndForce`: Gets the force at the end of the press.
*   `bool KeepEffect`: Gets whether the effect is enabled after the trigger is fully pressed.
*   `byte VibrationFrequency`: Gets the vibration frequency in hertz.
