# PowerMill Macro Command Reference

## 6. Input, Output and Dialogs

### 6.1 INPUT

```powerMILL
$<variable> = INPUT <string-prompt>
```

or directly in a declaration:

```powerMILL
REAL X = INPUT "Enter a number"
```

Input should be validated, for example with the `ERROR` operator:

```powerMILL
string prompt = "Enter a number"
$i = input $prompt
$err = ERROR i
```

See Section 11 for the unified error catalog.

### 6.2 INPUT ENTITY

Prompts the user to select one entity of a type and returns its name:

```powerMILL
STRING ToolName = INPUT ENTITY TOOL "Please select a Tool."
```

### 6.3 INPUT ENTITY MULTIPLE

Returns a list that can be assigned to `ENTITY LIST` or `STRING LIST`:

```powerMILL
ENTITY LIST $Selected_Toolpaths = INPUT ENTITY MULTIPLE toolpath "which toolpaths do you want to check?"
STRING LIST ToolpathNames = INPUT ENTITY MULTIPLE TOOLPATH "Select toolpaths to check"
```

Iterate over the result with `FOREACH`:

```powerMILL
FOREACH $tp in ToolpathNames {
    ACTIVATE TOOLPATH $tp.Name
    EDIT COLLISION APPLY
}
```

### 6.4 INPUT CHOICE

```powerMILL
INT value = INPUT CHOICE <string-array> <prompt>
```

Returns the zero-based index of the selected option:

```powerMILL
STRING ARRAY Opts[] = {"Gouge check only", "Collision check only", "Gouge and Collision check"}
INT C = INPUT CHOICE $Opts "Pick an option"

SWITCH $C {
    CASE 0:
        MACRO "Gouge_Check.mac"
        BREAK
    CASE 2:
        MACRO "Gouge_Check.mac"
    CASE 1:
        MACRO "Collision_Check.mac"
        BREAK
}
```

`values(CutDirection)` can be used to build the option array from an enumerator parameter.

### 6.5 QUERY (Yes/No)

```powerMILL
$<variable> = QUERY <string-prompt>
```

Selecting **Yes** assigns `1`; **No** assigns `0`.

```powerMILL
string yesnoprompt = "You entered " + string(i) + ". Would you like to have another go?"
bool carryon = 0
$carryon = query $yesnoprompt
```

### 6.6 MESSAGE

```powerMILL
MESSAGE INFO|WARN|ERROR <expression>
```

| Form | Use |
|---|---|
| `MESSAGE INFO` | Information dialog |
| `MESSAGE WARN` | Warning dialog |
| `MESSAGE ERROR` | Error dialog |

`crlf` inserts a new line in dialog text:

```powerMILL
MESSAGE INFO "Modified " + string(size($tps)) + " toolpaths" + crlf + "Done"
```

### 6.7 PRINT

| Form | Effect |
|---|---|
| `PRINT "text"` | Prints literal text to the command window |
| `PRINT $var` | Prints a variable |
| `PRINT = expression` | Prints the value of a scalar expression (e.g. `PRINT = 2*5` prints `10`) |
| `PRINT PAR "expression"` | Prints the parameter tree/value of a parameter expression |

Examples:

```powerMILL
PRINT PAR "unit(V)"
PRINT PAR "entity('stockmodel','SM').States[0].Locked"
```

### 6.8 FILESELECT

Opens a file-browse dialog and returns the selected file name:

```powerMILL
STRING Filename = ''
$Filename = FILESELECT "Please select a pattern file"
```

### 6.9 Suppressing dialogs

| Statement | Effect |
|---|---|
| `DIALOGS MESSAGES OFF` / `DIALOGS MESSAGE OFF` | Suppress message/warning dialogs |
| `DIALOGS MESSAGE ON` | Restore message/warning dialogs |
| `DIALOGS ERROR OFF` | Suppress error dialogs |
| `DIALOGS ERROR ON` | Restore error dialogs |

Both spellings of the message form appear in Autodesk documentation: the Macro Programming Guide uses `DIALOGS MESSAGES OFF` and `DIALOGS MESSAGE ON` (p. 117); the Autodesk Support article "How to disable the pop-up warning and error message while running a macro in PowerMill" uses `DIALOGS MESSAGE OFF` / `DIALOGS MESSAGE ON`. PowerMill restores message and graphics settings to their pre-macro state when the macro finishes.

### 6.10 Graphics lock

| Statement | Effect |
|---|---|
| `GRAPHICS LOCK` | Freeze screen updates while commands run |
| `GRAPHICS UNLOCK` | Resume screen updates |
