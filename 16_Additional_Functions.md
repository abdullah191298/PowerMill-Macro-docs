# PowerMill Macro Command Reference

## 16. Additional Functions (Unofficial)

> ⚠️ **Unofficial.** This appendix is compiled from a single community forum thread ("Every STD library function in PowerMill", 2025). It is **not** part of the official Macro Programming Guide and is not independently verified. Confirm each function against your installed PowerMill version before relying on it.

The official guide documents the functions covered in Chapter 7 and Section 8.5. The names below were reported in the field but are not described in the official guide; they are listed here only so they can be recognised if encountered.

### 16.1 Mathematical

| Function | Reported description |
|---|---|
| `distance(pt1, pt2)` | Distance between two points |
| `round(x)` | Round to the nearest integer |
| `azimuth(vector)` | Azimuth of a vector |
| `elevation(vector)` | Elevation of a vector |

### 16.2 String and formatting

| Function | Reported description |
|---|---|
| `contains_string(str, sub)` | True if `str` contains `sub` |
| `join(list, separator)` | Join list elements into one string |
| `str_replace(str, old, new)` | Replace substrings |
| `float_format(value, precision)` | Format a floating-point number |
| `format_number(value, digits, grouping)` | Format a number |
| `time_string(seconds)` | Convert seconds to a time string |
| `time_to_string(seconds)` | Convert seconds to a time string |

### 16.3 List and collection

| Function | Reported description |
|---|---|
| `contains(container, item)` | True if the item is present |
| `apply(list, expression)` | Apply an expression to each element |
| `flatten(list)` | Return a flattened list |
| `slice(list, start, end)` | Sub-list from `start` to `end` |
| `sum(list)` | Sum of numeric values |
| `mean(list)` | Mean of numeric values |

### 16.4 Numeric base conversion

| Function | Reported description |
|---|---|
| `dec_to_bin(x)` | Decimal to binary representation |
| `dec_to_hex(x)` | Decimal to hexadecimal representation |
| `hex_to_dec(x)` | Hexadecimal to decimal |

> Source: Autodesk Forum, "Every STD library function in PowerMill" (listed in `15_Sources.md`, §15.7). This appendix is intentionally isolated from the official chapters and must not be treated as documentation.
