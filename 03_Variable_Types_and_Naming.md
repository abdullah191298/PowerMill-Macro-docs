# PowerMill Macro Command Reference

## 3. Language Reference

### 3.1 Variable types

| Type | Description | Example |
|---|---|---|
| `INT` | Integer numbers | `INT Count = 5` |
| `REAL` | Real numbers | `REAL Diameter = 2.5` |
| `STRING` | Character strings | `STRING Tapefile = "MyFile.tap"` |
| `BOOL` | Truth value: `0` (false) or `1` (true) | `BOOL carryon = 0` |
| `ENTITY` | Reference to an existing PowerMill entity | `ENTITY Daffy = entity('boundary','Duck')` |
| `OBJECT` | Collection of parameters grouped by PowerMill (e.g. `Block`, `Connections`) | `OBJECT seq = make_sequence(10)` |
| `TYPE ARRAY` | Fixed-size array | `INT ARRAY BottleArray[10] = {10,9,8}` |
| `TYPE LIST` | Dynamic list | `STRING LIST MyStrings = {}` |

All variables must be declared with a type before use.

### 3.2 Naming rules

- Names must start with an alphabetic character (`a-z`, `A-Z`).
- Subsequent characters may be alphanumeric or `_`.
- `Count1` is valid; `1Count` is not.
- Names are **case-insensitive**: `Count`, `count` and `CoUnT` are the same variable.

### 3.3 Scope

- A variable exists from its declaration to the end of the enclosing block.
- Blocks are: the macro itself, function bodies, and the bodies of `WHILE`, `DO-WHILE`, `FOREACH`, `IF`/`ELSEIF`/`ELSE` and `SWITCH`.
- Re-declaring the same name in the same block is an error.
- An inner block may declare a name that already exists in an outer block; the inner declaration **shadows** the outer one only within that block.
- A local variable **hides** a PowerMill parameter of the same name. For example, `REAL Stepover = 2` makes `$Stepover` refer to the local variable; use `toolpath.Stepover` to reach the real parameter.
- A function cannot access variables defined elsewhere in the macro unless they are passed as arguments.
- Macro variables cease to exist when the macro (or block) ends. They must not be used in retained expressions; see Section 3.9.

See Section 11 for the unified error catalog.

### 3.4 Scratchpad variables

Variables can be created directly in the command window, for example:

```powerMILL
STRING Test = Tool.Name
```

They persist until PowerMill exits or until `RESET LOCALVARS` is issued.
