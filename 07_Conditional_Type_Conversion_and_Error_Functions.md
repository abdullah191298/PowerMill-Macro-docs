# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.8 Conditional

| Function | Description |
|---|---|
| `select(logical_test; value_if_true; value_if_false)` | Returns one of two values based on the condition. Arguments are separated by `;`. Both result expressions must have the same type. |

```powerMILL
select(Tool.Type=='tip_radiused'; Tool.TipRadius*0.6; Tool.Diameter*0.3)
```

### 7.9 Evaluation

| Function | Description |
|---|---|
| `evaluate(string)` | Evaluates a string as an expression; `evaluate("5*5")` returns 25 |

### 7.10 Type conversion

| Function | Description |
|---|---|
| `int(scalar a)` | Convert to integer |
| `real(scalar a)` | Convert to real |
| `bool(scalar a)` | Convert to boolean |
| `string(scalar a)` | Convert to string |

```powerMILL
INT a = 2
INT b = 3
REAL z = a/b        // 0.0 (integer division)
$z = real(a)/b      // 0.666667
```

### 7.11 Parameter functions

| Function | Description |
|---|---|
| `active(par)` | Evaluates the active expression of a parameter |
| `locked(par)` | Whether the parameter can be changed |
| `size(par)` | Number of sub-parameters |
| `values(par)` | List of string descriptions for an enumerator type |
| `parent(par)` | Parameter one level above in the parameter tree |
| `entity('type','name')` | Entity lookup; an empty name means the active entity |
| `get_typename(object)` | Type name of an `OBJECT` |

### 7.12 Statistical

| Function | Description |
|---|---|
| `max(list numeric a)` | Largest value |
| `min(list numeric a)` | Smallest value |

### 7.13 Error probe

| Construct | Description |
|---|---|
| `ERROR expression` | Returns non-zero when the expression fails to evaluate. Used to validate input and to test whether a parameter exists. |

```powerMILL
BOOL $chk = 0
$chk = ERROR $project.clearance
IF $chk {
    EDIT PAR CREATE REAL "clearance"
}
```