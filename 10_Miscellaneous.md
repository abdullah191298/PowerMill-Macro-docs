# PowerMill Macro Command Reference

## 10. PowerMill Commands Used in Macros

### 10.13 Selecting all toolpaths

An Autodesk Support article documents this pattern for selecting all toolpaths in a project:

```powerMILL
string $tp = ""
string $tp1 = ""
string $tp2 = ""
int $i = 0

// the first and the last toolpath: $tp1 and $tp2
FOREACH $tp IN folder('Toolpath') {
    IF $i == 0 {
        $tp1 = $tp.name
        $i = 1
    }
    $tp2 = $tp.name
}

// toolpath select
EXPLORER SELECT Toolpath $tp1 NEW
EXPLORER SELECT Toolpath $tp2 SERIES
```

> **Documented in:** Autodesk Support article "Selecting all the toolpaths in a project using a macro in PowerMill" (2019, updated 2023-10-08). This command is not described in the Macro Programming Guide.

### 10.14 Documentation status summary

| Command family | Macro Programming Guide | Other Autodesk source |
|---|---|---|
| Block | Yes (pp. 7, 93) | - |
| Tools | Yes (pp. 25, 43) | - |
| Toolpaths | Yes (pp. 25, 35, 57, 59, 77, 89) | - |
| Boundaries | Yes (pp. 25-26, 49, 51) | - |
| Patterns | Yes (pp. 33, 59) | - |
| Folders | Yes (p. 29) | - |
| Workplanes and feature sets | Yes (pp. 59, 103) | - |
| Collision checking | Yes (p. 105) | - |
| Tool axis | Yes (p. 55) | - |
| Filters | Yes (p. 57) | - |
| Parameters | Yes (pp. 27, 43, 97, 99, 105) | - |
| Miscellaneous | Yes (pp. 25, 43, 59, 117-119) | - |
| `EXPLORER SELECT` | No | Autodesk Support article (2019, updated 2023-10-08) |
| `MACRO DEBUG` | No | PowerMill Help, "To debug a macro" |
| Toolpath point parameter functions | No | Toolpath Point Parameters User Guide |

Commands that are frequently quoted in community posts but are **not** documented by Autodesk are deliberately absent from this reference: `EDIT PAR SELECTED`, `EDIT TPPAGE`, `REAPPLY`, `REAPPLYFROMGUI`, `INVALIDATE TOOLPATH NOQUERY`, and direct assignment to `$tp.Workplane`.