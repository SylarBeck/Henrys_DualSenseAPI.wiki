# DualSenseAPI

A C# library for interacting with Sony DualSense controllers, providing access to input states, adaptive triggers, LED controls, and more. This library leverages `Device.Net` and `Hid.Net` for robust device communication and `System.Reactive` for efficient event handling.

## Features

*   Read DualSense controller input states (buttons, joysticks, touchpad).
*   Control adaptive triggers with various feedback modes.
*   Manage the controller's LED lightbar color and effects.
*   Access battery status information.
*   Utilize touchpad input.

## Installation

This project is a .NET Framework 4.8 library. To use it in your project, you can reference the compiled assembly or integrate the source code.

### Dependencies

The library relies on the following NuGet packages:

*   `Device.Net` (4.3.0-beta)
*   `Hid.Net` (4.3.0-beta)
*   `System.Reactive` (7.0.0-preview.1)
*   `System.Runtime.CompilerServices.Unsafe` (4.5.3)
*   `System.Threading.Tasks.Extensions` (4.5.4)

## Usage

(Detailed usage examples will be provided in `DualSense.md` and other specific documentation files.)

## Project Structure

*   `DualSense.cs`: Main class for controller interaction.
*   `AdaptiveTrigger.cs`: Functionality for controlling adaptive triggers.
*   `BatteryStatus.cs`: Information about the controller's battery.
*   `IoMode.cs`: Defines input/output modes.
*   `Led.cs`: Controls the LED lightbar.
*   `Touch.cs`: Handles touchpad input.
*   `Vector.cs`: Utility struct for 3D vectors.
*   `State/`: Contains classes defining the input and output states of the controller.
*   `Util/`: Contains utility classes for byte conversion, CRC32 calculation, and HID device scanning.

## Building

The project can be built using Visual Studio or MSBuild.

```bash
msbuild DualSenseAPI.csproj
```
