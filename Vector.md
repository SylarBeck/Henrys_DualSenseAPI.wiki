# Vector Documentation

The `Vector.cs` file defines utility structs for representing 2D and 3D vectors, providing basic vector operations like magnitude and normalization.

## Namespace

`DualSenseAPI`

## Structs

### `Vec2`

Represents a 2D vector with X and Y components.

#### Properties

*   `float X`: The X-component of the vector.
*   `float Y`: The Y-component of the vector.

#### Methods

*   `float Magnitude()`: Calculates and returns the magnitude (length) of the vector.
*   `Vec2 Normalize()`: Returns a new `Vec2` representing the normalized version of the vector (a unit vector).

#### Operators

*   `static Vec2 operator -(Vec2 v)`: Unary negation operator. Returns a new `Vec2` with negated X and Y components.

### `Vec3`

Represents a 3D vector with X, Y, and Z components.

#### Properties

*   `float X`: The X-component of the vector.
*   `float Y`: The Y-component of the vector.
*   `float Z`: The Z-component of the vector.

#### Methods

*   `float Magnitude()`: Calculates and returns the magnitude (length) of the vector.
*   `Vec3 Normalize()`: Returns a new `Vec3` representing the normalized version of the vector (a unit vector).

#### Operators

*   `static Vec3 operator -(Vec3 v)`: Unary negation operator. Returns a new `Vec3` with negated X, Y, and Z components.
