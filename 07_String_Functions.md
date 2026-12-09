# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.5 String

| Function | Description |
|---|---|
| `int length(string str)` | Number of characters |
| `int position(string str, string target[, numeric start])` | Position of `target` from the start of `str`, or -1 if not found |
| `string replace(string str, string target, string replacement)` | Replace all occurrences; original unchanged |
| `string substring(string str, int start, int length)` | Extract part of a string; original unchanged |
| `string ucase(string str)` | Upper-case copy |
| `string lcase(string str)` | Lower-case copy |
| `string ltrim(string str)` | Remove leading whitespace |
| `string rtrim(string str)` | Remove trailing whitespace |
| `string trim(string str)` | Remove leading and trailing whitespace |
| `list tokens(string str[, string separator])` | Split into a list; default separators are spaces and tabs |
| `string string(numeric a)` | Convert a numeric value to a string |

String indexing is zero-based.

Examples:

```powerMILL
PRINT = position("Scooby doo","oo")      // 2
PRINT = substring("Scooby doo",2,4)      // ooby
PRINT = replace("Scooby doo","by","ter") // Scooter doo
```
