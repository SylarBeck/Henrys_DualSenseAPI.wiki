# Utility Documentation

This section documents the utility classes and extension methods used within the DualSenseAPI project.

## Classes

### `ByteConverterExtensions` (Static Class)

An internal static class providing extension methods to facilitate conversions between byte values and floating-point numbers, as well as for checking bit flags within a byte.

#### Extension Methods

*   `static float ToSignedFloat(this byte b)`
    *   **Description**: Converts a byte value to a signed float.
    *   **Parameters**:
        *   `b`: The byte value to convert.
    *   **Returns**: A floating-point value between -1 and 1, representing the scaled and translated byte value.

*   `static float ToUnsignedFloat(this byte b)`
    *   **Description**: Converts a byte value to an unsigned float.
    *   **Parameters**:
        *   `b`: The byte value to convert.
    *   **Returns**: A floating-point value between 0 and 1, representing the scaled byte value.

*   `static bool HasFlag(this byte b, byte flag)`
    *   **Description**: Checks if the bits specified by `flag` are set within the `b` byte. This method is similar in functionality to `Enum.HasFlag(Enum)`.
    *   **Parameters**:
        *   `b`: The byte value to check.
        *   `flag`: The byte flag to compare against.
    *   **Returns**: `true` if all bits of `flag` are set in `b`; otherwise, `false`.

*   `static byte UnsignedToByte(this float f)`
    *   **Description**: Converts an unsigned float value to a byte.
    *   **Parameters**:
        *   `f`: The float value to convert.
    *   **Returns**: A byte value between 0 and 255, representing the float value clamped between 0 and 1, then scaled.

### `CRC32Utils` (Static Class)

An internal static class providing utility methods for computing CRC32 (Cyclic Redundancy Check) hashes.

#### Methods

*   `static uint ComputeCRC32(byte[] byteData, int size)`
    *   **Description**: Computes the CRC32 hash for a given array of bytes.
    *   **Parameters**:
        *   `byteData`: The array of bytes for which to compute the hash.
        *   `size`: The number of bytes from `byteData` to include in the hash calculation, starting from the beginning of the array.
    *   **Returns**: The computed CRC32 hash as an unsigned 32-bit integer.
    *   **Throws**:
        *   `ArgumentOutOfRangeException`: If `size` is negative.

### `HidScanner` (Singleton Class)

An internal singleton class responsible for scanning for and providing access to connected DualSense controllers via the Human Interface Device (HID) protocol. It utilizes the `Device.Net` and `Hid.Net.Windows` libraries for device interaction.

#### Properties

*   `internal static HidScanner Instance { get; }`: Provides the singleton instance of the `HidScanner`.

#### Constructors (Private)

*   `private HidScanner()`: The private constructor initializes the `hidFactory` to specifically filter for DualSense controllers (Vendor ID: 1356, Product ID: 3302).

#### Methods

*   `IEnumerable<ConnectedDeviceDefinition> ListDevices()`
    *   **Description**: Lists all connected DualSense devices that match the predefined Vendor ID and Product ID.
    *   **Returns**: An `IEnumerable` of `ConnectedDeviceDefinition` objects, each representing a found DualSense controller.

*   `IDevice GetConnectedDevice(ConnectedDeviceDefinition deviceDefinition)`
    *   **Description**: Retrieves the actual `IDevice` object for a given `ConnectedDeviceDefinition`.
    *   **Parameters**:
        *   `deviceDefinition`: The definition of the connected device to retrieve.
    *   **Returns**: An `IDevice` object that can be used to interact with the DualSense controller.
