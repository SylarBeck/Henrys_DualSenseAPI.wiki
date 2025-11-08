# Touch Struct

The `Touch` struct represents one of the two touch points on the DualSense controller's touchpad. The touchpad has a resolution of 1920x1080 pixels, with coordinates being 0-indexed.

## Namespace

`DualSenseAPI`

## Properties

### `uint X`

The X-coordinate of the touchpoint.
*   `0` represents the leftmost edge of the touchpad.
*   If the touch point is currently pressed, this is its current X position.
*   If the touch point is released, this value holds the last X position before it was released.

### `uint Y`

The Y-coordinate of the touchpoint.
*   `0` represents the topmost edge of the touchpad.
*   If the touch point is currently pressed, this is its current Y position.
*   If the touch point is released, this value holds the last Y position before it was released.

### `bool IsDown`

Indicates whether the touch point is currently being pressed down on the touchpad.

### `byte Id`

A unique identifier for the touch event. This is a counter that increments whenever a touch is pressed or released, allowing tracking of individual touch events.
