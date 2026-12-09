# PowerMill Macro Command Reference

## 4. Statements and Control Flow

### 4.1 IF

```powerMILL
IF Count < 2 {
    $Count = 2
}
```

Braces are required. A space must precede the opening brace.

### 4.2 IF - ELSE

```powerMILL
IF $a == $b {
    PRINT "Equal"
} ELSE {
    PRINT "Different"
}
```

### 4.3 IF - ELSEIF - ELSE

```powerMILL
IF $sz <= 28 {
    MACRO 'D6.mac'
} ELSEIF $sz >= 45 {
    MACRO 'D10.mac'
} ELSE {
    MACRO 'D8.mac'
}
```

`ELSEIF` is written as one word, with no space between `ELSE` and `IF`. Any number of `ELSEIF` branches is allowed; at most one `ELSE`.

### 4.4 SWITCH / CASE / DEFAULT / BREAK

```powerMILL
SWITCH Number {
    CASE 10
        $Text = "Ten"
        BREAK
    CASE 9
        $Text = "Nine"
        BREAK
    DEFAULT
        $Text = "No"
        BREAK
}
```

- Cases fall through to the following case unless a `BREAK` is encountered.
- `DEFAULT` is optional and is used when no case matches.
- At most one `DEFAULT` is allowed.

### 4.5 WHILE

```powerMILL
WHILE Count > 0 {
    PRINT $bottles
    $Count = Count - 1
}
```

The condition is tested before each iteration.

### 4.6 DO - WHILE

```powerMILL
DO {
    PRINT $bottles
    $Count = Count - 1
} WHILE Count > 0
```

The body executes at least once; the condition is tested afterwards. A space is required between `}` and `WHILE`.

### 4.7 FOREACH

```powerMILL
FOREACH Name IN TpNames {
    ACTIVATE TOOLPATH $Name
    EDIT TOOLPATH ; CALCULATE
}
```

The loop variable is created automatically; its type is `ENTITY` when iterating a `folder()` result. `FOREACH` works over lists, arrays and folders.

### 4.8 CONTINUE and BREAK

| Statement | Effect |
|---|---|
| `CONTINUE` | Jump to the next iteration (the loop's conditional test) |
| `BREAK` | Exit the enclosing loop or `SWITCH` |

### 4.9 RETURN

- Inside a function: exits the function immediately.
- In a macro without functions: terminates the macro.

```powerMILL
EDIT TOOLPATH $tp.Name CALCULATE
IF NOT Computed {
    RETURN
}
```

### 4.10 FUNCTION and CALL

```powerMILL
FUNCTION PrintBottles(INT Count, INT Number) {
    STRING bottles = string(Number) + " green bottles sitting on the wall"
    WHILE Count > 0 {
        PRINT $bottles
        $Count = Count - 1
    }
}

FUNCTION Main(INT Count) {
    CALL PrintBottles(Count, 10)
}
```

Rules:

- If a macro contains any function, all commands must be inside function bodies.
- Exactly one function must be called `Main`, and it is called automatically when the macro runs.
- Function order is irrelevant, but every function name must be unique.
- Argument names in the function need not match the caller's variable names; order matters.
- Input arguments are temporary copies; changes are lost when the function returns.
- `OUTPUT` arguments are aliases of the caller's variables, so changes persist:

```powerMILL
FUNCTION NumberStr(INT Number, OUTPUT STRING Text) {
    SWITCH Number {
        CASE 10
            $Text = "Ten"
            BREAK
        DEFAULT
            $Text = "No"
            BREAK
    }
}
```

### 4.11 INCLUDE

Shared function libraries can be included in a macro:

```powerMILL
INCLUDE common.inc
```

### 4.12 MACRO

Runs another macro, optionally with arguments in the order expected by `Main`:

```powerMILL
MACRO MyBoundary.mac 0.5
MACRO MyTool.mac "ToolName" 6
```

Argument count and type must match the `Main` signature, otherwise an error occurs.

### 4.13 MACRO PAUSE and MACRO RUN

`MACRO PAUSE "text"` pauses the running macro and displays a dialog with a **RESUME** button. The user can perform any action except running another macro. Closing the dialog ends all running macros, including the paused one.

```powerMILL
STRING Msg = "Select surfaces for boundary, and press" + crlf + "RESUME when ready to continue"
MACRO PAUSE $Msg
EDIT BOUNDARY ; CALCULATE
```

Without a string, the macro pauses silently; resume it with `MACRO RUN`.

### 4.14 MACRO ABORT and MACRO ABORT ALL

| Statement | Effect |
|---|---|
| `MACRO ABORT` | Terminates the current macro |
| `MACRO ABORT ALL` | Terminates all running macros, including callers |

### 4.15 DOCOMMAND

Executes the contents of a string variable as a PowerMill command:

```powerMILL
STRING cmd = 'EDIT PAR "ModelLocation" "WP1"'
DOCOMMAND $cmd
```

### 4.16 MACROFIX

| Statement | Effect |
|---|---|
| `UNSET MACROFIX` | Turns off macro error interception so errors are reported directly (recommended while debugging) |
| `SET MACROFIX` | Restores error interception |

### 4.17 RESET LOCALVARS

Clears scratchpad variables created in the command window.

### 4.18 MODE and BATCH PROCESS

- `MODE ...` starts a PowerMill mode, e.g. `MODE NOGUI WORKPLANE_EDIT START "1"`.
- `BATCH PROCESS` processes invalidated/queued toolpaths, typically after `INVALIDATE TOOLPATH`.

### 4.19 Comments

```powerMILL
// This macro imports my standard model and creates a block.
```

Comments can be used to temporarily disable commands while debugging.

### 4.20 Creating sequences

```powerMILL
OBJECT make_sequence(INT start[, INT increment, INT padding])
STRING next_in_sequence(OBJECT sequence)
```

```powerMILL
OBJECT seq = make_sequence(10, 5, 4)
STRING n  = next_in_sequence(seq)   // "0010"
STRING nn = next_in_sequence(seq)   // "0015"
```

See Section 11 for the unified error catalog.