# General
## Coding Guide line
Just following this guide line. [link](https://wiki.unity3d.com/index.php/Csharp_Coding_Guidelines)

### Bracing
- Open braces should always be at the beginning of the line after the statement that begins the block.

### Single line statements
- Single line statements can have braces that begin and end on the same line.

### Spacing
- Spaces improve readability by decreasing code density

### Naming
- **Do not use Hungarian notation**
Do not use a prefix for member variables (_, m_, s_, etc.). If you want to distinguish between local and member variables you should use “this.” in C# and “Me.” in VB.NET.
- **Do use camelCasing for member variables**
- Do use camelCasing for parameters
- Do use camelCasing for local variables
- Do use PascalCasing for function, property, event, and class names
- Do prefix interfaces names with “I”
- Do not prefix enums, classes, or delegates with any letter

## ROS2 <-> Unity
### Sensor data
If you trying to take communicating between ROS2 and Unity, you should consider the directions of rotation are different.
- ROS2 => CCW 
- Unity => CW


# Unity3D related
## Physics
TBD;

## Project settings
TBD;
### Time
TBD;

## Rendering
TBD;