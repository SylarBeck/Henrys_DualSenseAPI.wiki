# LED Documentation

The `Led.cs` file defines enumerations and a struct for controlling the various LED lights on the DualSense controller, including player indicator LEDs, lightbar, and microphone mute LED.

## Namespace

`DualSenseAPI`

## Enumerations

### `PlayerLed`

Flags for controlling the player indicator LEDs. These LEDs are typically used to indicate which player a controller belongs to.

| Member        | Value  | Description                               |
| :------------ | :----- | :---------------------------------------- |
| `None`        | `0x00` | All player LEDs are off.                  |
| `Left`        | `0x01` | The leftmost player LED is on.            |
| `MiddleLeft`  | `0x02` | The middle-left player LED is on.         |
| `Middle`      | `0x04` | The middle player LED is on.              |
| `MiddleRight` | `0x08` | The middle-right player LED is on.        |
| `Right`       | `0x10` | The rightmost player LED is on.           |
| `Player1`     | `Middle` | Standard LED configuration for Player 1.  |
| `Player2`     | `MiddleLeft \| MiddleRight` | Standard LED configuration for Player 2. |
| `Player3`     | `Left \| Middle \| Right` | Standard LED configuration for Player 3. |
| `Player4`     | `Left \| MiddleLeft \| MiddleRight \| Right` | Standard LED configuration for Player 4. |
| `All`         | `Left \| MiddleLeft \| Middle \| MiddleRight \| Right` | All player LEDs are on. |

### `PlayerLedBrightness`

Defines the brightness level for the player indicator LEDs.

| Member   | Value  | Description             |
| :------- | :----- | :---------------------- |
| `Low`    | `0x02` | Low LED brightness.     |
| `Medium` | `0x01` | Medium LED brightness.  |
| `High`   | `0x00` | High LED brightness.    |

### `LightbarBehavior`

Defines the behavior options for the controller's lightbar.

| Member      | Value  | Description                               |
| :---------- | :----- | :---------------------------------------- |
| `PulseBlue` | `0x1`  | Default behavior: pulses blue and stays on. |
| `CustomColor` | `0x2`  | Allows the lightbar to be set to a custom color. |

### `MicLed`

Defines the behavior options for the microphone mute button LED.

| Member  | Value | Description                               |
| :------ | :---- | :---------------------------------------- |
| `Off`   | `0`   | The microphone LED is off.                |
| `On`    | `1`   | The microphone LED is solid on.           |
| `Pulse` | `2`   | The microphone LED slowly pulses between dim and bright. |

## Structs

### `LightbarColor`

Represents the color of the controller's lightbar using RGB components.

#### Constructor

*   `LightbarColor(float r, float g, float b)`
    *   `r`: The red component of the color as a percentage (0 to 1).
    *   `g`: The green component of the color as a percentage (0 to 1).
    *   `b`: The blue component of the color as a percentage (0 to 1).

#### Properties

*   `float R`: The red component of the color (0 to 1).
*   `float G`: The green component of the color (0 to 1).
*   `float B`: The blue component of the color (0 to 1).
