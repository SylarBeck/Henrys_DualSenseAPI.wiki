# DualSense Class

The `DualSense` class is the primary entry point for interacting with Sony DualSense controllers. It provides methods for acquiring and releasing the controller, reading input states, controlling output states (like adaptive triggers and LEDs), and managing asynchronous polling for continuous updates.

## Namespace

`DualSenseAPI`

## Constructors

### `DualSense(IDevice underlyingDevice, int? readBufferSize, int? writeBufferSize)`

This is a private constructor, intended to be used internally by the `EnumerateControllers` method.

*   `underlyingDevice`: The underlying low-level device object (from `Device.Net` library).
*   `readBufferSize`: The declared read buffer size of the device. Used to determine the `IoMode`.
*   `writeBufferSize`: The declared write buffer size of the device.

**Throws:**
*   `InvalidOperationException`: If the `IoMode` cannot be determined (i.e., not USB or Bluetooth).

## Properties

### `event StatePolledHandler OnStatePolled`

Event handler for asynchronous polling. This event is triggered after each successful poll of the controller's input state.

### `event ButtonStateChangedHandler OnButtonStateChanged`

Event handler for button state changes during asynchronous polling. This event is triggered only when there are changes in the button states between polls.

### `IoMode IoMode { get; private set; }`

Gets the I/O mode by which the controller is connected (USB or Bluetooth).

### `float JoystickDeadZone { get; set; }`

Configurable dead zone for gamepad joysticks. Any joystick axis magnitude less than this value will be returned as 0.
Default value is `0`.

### `DualSenseOutputState OutputState { get; set; }`

Represents the current output state of the controller, which can be modified to control features like adaptive triggers, rumble, and LEDs.
Default value is a new `DualSenseOutputState` instance.

### `DualSenseInputState InputState { get; private set; }`

Represents the most recently polled input state of the controller.

## Methods

### `void Acquire()`

Acquires the controller, initializing the underlying device if it's not already initialized. This must be called before performing any I/O operations.

### `void Release()`

Releases the controller, closing the underlying device if it's initialized.

### `DualSenseInputState ReadWriteOnce()`

Updates the controller's output state and polls its input state once. This is a blocking operation.

**Returns:**
*   The `DualSenseInputState` representing the controller's state after the operation. This state is also updated in the `InputState` property of the `DualSense` instance.

### `void BeginPolling(uint pollingIntervalMs)`

Begins asynchronously updating the output state and polling the input state at the specified interval.

*   `pollingIntervalMs`: The interval in milliseconds between each I/O loop.

**Remarks:**
*   Instance state is not thread-safe. Modifications to `OutputState` should ideally happen within the `OnStatePolled` handler or in response to external events to avoid unexpected results.
*   Consumers should use the `DualSense` instance passed as an argument to the sender in event handlers, rather than external references.

**Throws:**
*   `InvalidOperationException`: If polling is already started.

### `void EndPolling()`

Stops asynchronously updating the output state and polling for new inputs.

**Throws:**
*   `InvalidOperationException`: If polling was not started.

### `static IEnumerable<DualSense> EnumerateControllers()`

Enumerates and returns all available DualSense controllers connected to the system.

**Returns:**
*   An `IEnumerable` of `DualSense` objects, each representing a connected controller.

## Example Usage (Conceptual)

```csharp
// Enumerate and acquire the first available DualSense controller
DualSense dualSense = DualSense.EnumerateControllers().FirstOrDefault();

if (dualSense != null)
{
    dualSense.Acquire();

    // Set up event handlers for polling
    dualSense.OnStatePolled += (sender) =>
    {
        // Access the latest input state
        DualSenseInputState currentState = ((DualSense)sender).InputState;
        Console.WriteLine($"Left Stick X: {currentState.LeftStickX}, Buttons: {currentState.Buttons}");

        // Modify output state (e.g., set LED color)
        ((DualSense)sender).OutputState.Led.SetColor(255, 0, 0); // Red
    };

    dualSense.OnButtonStateChanged += (sender, delta) =>
    {
        if (delta.CrossPressed)
        {
            Console.WriteLine("Cross button pressed!");
        }
    };

    // Begin polling every 10 milliseconds
    dualSense.BeginPolling(10);

    Console.WriteLine("Controller polling started. Press any key to stop.");
    Console.ReadKey();

    dualSense.EndPolling();
    dualSense.Release();
}
else
{
    Console.WriteLine("No DualSense controller found.");
}
```
