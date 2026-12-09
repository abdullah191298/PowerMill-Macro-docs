# PowerMill Macro Command Reference

## 11. Error Handling and Debugging

### 11.1 Error handling mechanisms

PowerMill macros have no `TRY`/`CATCH`. The documented mechanisms are:

| Mechanism | Use |
|---|---|
| `ERROR expression` | Detect evaluation failures and missing parameters |
| `RETURN` | Exit a function or the whole macro |
| `MACRO ABORT` | Terminate the current macro |
| `MACRO ABORT ALL` | Terminate all running macros |
| `MESSAGE ERROR "text"` | Report an error to the user |
| `DIALOGS ERROR OFF` / `DIALOGS MESSAGES OFF` | Suppress dialogs when they cannot be avoided |
| `UNSET MACROFIX` | Report syntax/macro errors directly while debugging |
| `entity_exists()` | Test for an entity before acting on it |
| `active()` / `locked()` | Test parameter state |
| `EDIT PAR NOQUERY` | Suppress the locked-parameter query |

Input validation example:

```powerMILL
string prompt = "Enter a number"
do {
    bool err = 0
    do {
        $i = input $prompt
        $err = ERROR i
        IF err {
            $prompt = "Please 'Enter a number'"
        }
    } while err
    string yesnoprompt = "You entered " + string(i) + "." + crlf + " Would you like to have another go?"
    bool carryon = 0
    $carryon = query $yesnoprompt
} while $carryon
MESSAGE INFO "Thank you!"
```

Toolpath existence check:

```powerMILL
string name = ""
$name = input "Enter the name of a toolpath"
IF pathname('toolpath', name) == "" {
    MESSAGE ERROR "Sorry. Couldn't find toolpath " + name
} ELSE {
    MESSAGE INFO "Yes! Toolpath " + name + " exists!"
}
```

### 11.2 Macro Debugger

Open with **Home > Macro panel > Run > Debug**, or right-click a macro in the Explorer and select **Debug**.

The left pane shows the macro; the right pane shows variable assignments at the current point.

| Control | Function |
|---|---|
| Execute | Run from the current position to the next breakpoint or the end; also resumes a paused macro |
| Pause | Insert a temporary breakpoint after the current line |
| Stop | Stop execution and return the macro to the start |
| Step into | Execute the current line; enter a called function |
| Step over | Execute the current line, including the whole called function |
| Step out | Execute the current line and all remaining lines in the block |
| Skip next line | Skip the next line without executing it |
| Add breakpoint | Place a breakpoint at the start of the selected line |
| Delete breakpoint | Remove the selected breakpoint |
| Delete all breakpoints | Remove every breakpoint |
| Reload macro | Stop execution and reload the file |

Variable values can be edited by double-clicking an assignment in the right pane.

To debug a macro that takes arguments in `Main()`:

```powerMILL
MACRO DEBUG mymacro.mac arguments
```

The `MACRO DEBUG` command accepts space-separated arguments that correspond to the `Main` function's parameters. For example, if `Main` expects `(STRING name, REAL diameter)`, the debug command would be:

```powerMILL
MACRO DEBUG mymacro.mac "MyTool" 10
```

The debugger will then pass these arguments to the `Main` function for inspection.

### 11.3 Documented causes of syntax errors

| Symptom | Cause |
|---|---|
| Syntax error in `DO-WHILE`, `WHILE`, `FOREACH`, `IF-ELSEIF-ELSE`, `SWITCH` | Missing space before `{`; missing space between `}` and `WHILE` |
| `ELSEIF` not recognised | A space was inserted between `ELSE` and `IF` |
| Expression error | Unbalanced parentheses or unbalanced string quotes |
| Decimal value rejected | A comma was used instead of a full stop |
| Assignment fails | The variable on the left of `=` lacks the `$` prefix |
| Loop never ends | Press `ESC` to exit a loop |
| Mismatched block | Unequal number of `{` and `}` |

### 11.4 Documented programming tips

- Macros record only values you explicitly change in a dialog; re-enter values even when they are already correct.
- Use **File > Options > Reset forms** before recording to guarantee default dialog values.
- Turn off the macro fixer while debugging (`UNSET MACROFIX`), then restore it (`SET MACROFIX`).
- Commands are case-insensitive; the command window shows them in square brackets, and `\r` should be ignored.
- `;` means the active entity.
- Function order is irrelevant, but names must be unique and exactly one `Main` must exist.
- Use `INCLUDE` to share functions between macros.
- Prefer `folder()` plus `FOREACH` for batch processing. `folder()` includes subfolders; filter with `dirname(pathname(tp))` to restrict to a parent folder.
- `active_folder()` returns the current Explorer folder, or an empty string if none is active.
- A toolpath is calculated when `tp.Calculated` is true; check `segments(tp) > 0` when empty toolpaths matter.
- PowerMill restores message and graphics settings when a macro finishes, so suppression is not permanent.

### 11.5 Unified error catalog

This is the single canonical error catalog for the whole reference. Other chapters link here instead of duplicating these tables.

#### Variable errors

| # | Error type | Description | Example |
|---|---|---|---|
| V1 | Scope violation | Variable used outside its enclosing block | `$Count` used after macro end |
| V2 | Re-declaration | Same variable name declared twice in same block | `INT Count = 5` ... `INT Count = 10` |
| V3 | Local hides parameter | Local variable shadows PowerMill parameter | `REAL Feed = 1` affects `$Feed` locally |
| V4 | Missing type declaration | Variable used without type declaration | `Count = 5` (missing `INT`) |
| V5 | Case confusion | Treating `Count` and `count` as different variables | They are the same variable |
| V6 | Retained expression error | Using macro variable in expression after macro ends | `$OldVar` in retained calculation |
| V7 | Parameter shadowing | Local name conflicts with PowerMill parameter | `REAL Diameter` conflicts with `Tool.Diameter` |

#### Control-flow errors

| # | Error type | Description | Example |
|---|---|---|---|
| C1 | Missing space before `{` | Syntax error if space omitted before opening brace | `IF cond{` → `IF cond {` |
| C2 | Missing space between `}` and `WHILE` | Syntax error in `DO-WHILE`/`WHILE` | `}WHILE` → `} WHILE` |
| C3 | ELSEIF not recognized | Space between `ELSE` and `IF` breaks recognition | `ELSE IF` → `ELSEIF` |
| C4 | Expression error | Unbalanced parentheses or unbalanced string quotes | `IF (1+2)` mismatched |
| C5 | Decimal value rejected | Comma used instead of full stop | `1,5` → `1.5` |
| C6 | Assignment fails | Variable on left of `=` lacks `$` prefix | `$Count = 5` needed, not `Count = 5` |
| C7 | Loop never ends | Press `ESC` to exit a runaway loop | Infinite `WHILE` loop |
| C8 | Mismatched block | Unequal number of `{` and `}` | Count braces to verify |

#### Input/Output errors

| # | Error type | Description | Fix |
|---|---|---|---|
| IO1 | INPUT without validation | INPUT used without `ERROR` check | Always validate with `$err = ERROR $i` |
| IO2 | Decimal comma instead of period | Using comma `,` instead of period `.` in numbers | Use full stop `.` for decimal |
| IO3 | INPUT prefix missing | Variable on left of assignment lacks `$` | Use `$var = INPUT ...` |
| IO4 | String case sensitivity | String comparison is case-sensitive | Use `lcase()` or `ucase()` for case-insensitive |
| IO5 | QUERY result misuse | Assuming QUERY returns non-zero for Yes | Yes = 1, No = 0, check explicitly |

#### Message/Dialog errors

| # | Error type | Description | Fix |
|---|---|---|---|
| M1 | MESSAGE ERROR without text | `MESSAGE ERROR` with no expression | Provide error text: `MESSAGE ERROR "Description"` |
| M2 | Wrong dialog type | Using `INFO` when `ERROR` needed | Choose correct type: INFO/WARN/ERROR |
| M3 | crlf formatting error | Newline not displaying correctly | Ensure `crlf` is used correctly |
| M4 | Dialog suppressed not restored | `DIALOGS MESSAGE OFF` not restored | Use `DIALOGS MESSAGE ON` at macro end |

#### Runtime and entity errors

These are distinct from the syntax categories above: they occur after a macro parses successfully, while it evaluates expressions or touches model entities.

| # | Error type | Description | Mechanism to use |
|---|---|---|---|
| E1 | Array index out of bounds | Accessing an element beyond the declared size | Check array bounds: `INT ARRAY A[3]` allows `A[0..2]` |
| E2 | List size mismatch | List operation on mismatched sizes | Check `size()` before element-wise operations |
| E3 | Entity not found | `entity()` returns an error for a non-existent entity | Test with `entity_exists('tool','Name')` first |
| E4 | Object type mismatch | Using an `OBJECT` where an `ENTITY` is expected | Pass an `ENTITY`, e.g. `entity('toolpath','1')` |
| E5 | Parameter not active | Parameter is irrelevant for the current entity type | Test with `active(par)` before reading/writing |
| E6 | Parameter locked | Parameter cannot be changed | Test with `locked(par)` or use `EDIT PAR NOQUERY` |
| E7 | Toolpath not calculated | Reading cut data from an uncalculated toolpath | Check `tp.Calculated` or `segments(tp) > 0` |
| E8 | ERROR expression failure | `ERROR expr` reports a failed evaluation | Check the expression with `PRINT PAR` first |
| E9 | RETURN misuse | `RETURN` used outside a function or macro body | Place `RETURN` inside a function or top-level macro |
| E10 | File open failure | `FILE OPEN` on a missing/locked path | Test `file_exists()`/`dir_exists()` first |
| E11 | entity_exists not checked | Acting on an entity that may not exist | Guard with `entity_exists()` |
| E12 | active()/locked() not tested | Parameter state not checked before use | Check `active(par)` and `locked(par)` |
| E13 | EDIT PAR NOQUERY not used | Locked-parameter query dialog appears | Use `EDIT PAR NOQUERY` for locked parameters |
