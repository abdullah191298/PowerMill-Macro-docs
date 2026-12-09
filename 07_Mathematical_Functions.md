# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.1 Mathematical

| Function | Description |
|---|---|
| `real exp(real a)` | Exponential |
| `real ln(real a)` | Natural logarithm |
| `real log(real a)` | Common (base 10) logarithm |
| `numeric sqrt(numeric a)` | Square root |
| `numeric abs(numeric a)` | Absolute value |
| `numeric sign(numeric a)` | Returns -1, 0 or 1 depending on the sign |
| `numeric compare(numeric a, numeric b, numeric tol)` | Returns 1 if the difference between `a` and `b` is within `tol`, otherwise 0 |