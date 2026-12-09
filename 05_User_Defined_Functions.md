# PowerMill Macro Command Reference

## 5. User-Defined Functions

### 5.1 Main function

If a macro contains any functions:

- It must contain exactly one function called `Main`.
- `Main` is the first function called.
- Names are case-insensitive (`MAIN`, `main`, `MaIn` are the same).

A macro with a wrong number or wrong types of arguments produces an error. For example, `MACRO MyTool.mac 6 "ToolName"` fails when `Main` expects a string followed by a number.

### 5.2 Input and output arguments

| Kind | Behaviour |
|---|---|
| Input (default) | Temporary copy; changes are lost on return |
| `OUTPUT` | Alias of the caller's variable; changes persist after return |

### 5.3 Sharing functions between macros

Functions can be placed in an include file and reused with `INCLUDE`. Each macro still needs its own `Main`.

### 5.4 Example: boundary cleanup

```powerMILL
FUNCTION CleanBoundary(string name) {
    REAL offset = 1 mm
    REAL diam = entity('boundary';name).Tool.Diameter
    EDIT BOUNDARY $name SELECT AREA LT $diam
    DELETE BOUNDARY $name SELECTED
    EDIT BOUNDARY $name OFFSET $offset
    EDIT BOUNDARY $name OFFSET ${-offset}
}

FUNCTION Main(string bound) {
    FOREACH bou IN folder(bound) {
        CALL CleanBoundary(bou.Name)
    }
}
```

Run with `MACRO Clean_Boundary.mac "Cavity"`.