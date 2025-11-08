# BatteryStatus Struct

The `BatteryStatus` struct provides information about the current state of the DualSense controller's battery.

## Namespace

`DualSenseAPI`

## Properties

### `bool IsCharging`

Indicates whether the battery is currently being charged.

### `bool IsFullyCharged`

Indicates whether the battery has reached a full charge.

### `float Level`

Represents the battery charge level, ranging from 1 to 10.

**Remarks:**
Typically, `IsFullyCharged` is set when the `Level` is between 8 and 10. The exact point at which this flag is set can vary, likely due to the battery's overcharge protection mechanisms.
