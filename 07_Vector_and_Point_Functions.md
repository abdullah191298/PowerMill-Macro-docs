# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.3 Vector and point

Vectors and points are arrays of three REAL values (for example `Workplane.Origin`, `Workplane.ZAxis`, `ToolAxis.Origin`, `ToolAxis.Direction`).

| Function | Description |
|---|---|
| `length(vector)` | Length of a vector (overloaded with string length) |
| `unit(vector)` | Unit vector in the same direction |
| `parallel(v1, v2)` | True if the vectors are parallel or anti-parallel |
| `normal(v1, v2)` | Vector normal to the plane containing both inputs; error if either is zero-length; zero-length if parallel |
| `angle(v1, v2)` | Signed angle in degrees between two non-zero vectors |
| `apparent_angle(v1, v2, ref)` | Apparent angle when looking along a reference vector |
| `set_vector(vec, vec2)` | Copy one vector into another; returns 1 on success |
| `set_vector(vec, x, y, z)` | Set vector components; returns 1 on success |
| `set_point(point, x, y, z)` | Set point components; returns 1 on success |