# PowerMill Macro Command Reference

## 13. Official Examples

### 13.1 Iterating user-selected toolpaths

```powerMILL
ENTITY LIST $Selected_Toolpaths = INPUT ENTITY MULTIPLE toolpath "which toolpaths do you want to check?"
STRING LIST ToolpathNames = INPUT ENTITY MULTIPLE TOOLPATH "Select toolpaths to check"

FOREACH $tp IN ToolpathNames {
    ACTIVATE TOOLPATH $tp.Name
    EDIT COLLISION APPLY
}
```

### 13.2 Calculating toolpaths

```powerMILL
FOREACH Name IN TpNames {
    ACTIVATE TOOLPATH $Name
    EDIT TOOLPATH ; CALCULATE
}
```

Conditional calculation:

```powerMILL
IF NOT Computed {
    EDIT TOOLPATH $TpName CALCULATE
}
```

### 13.3 Defining a workplane

```powerMILL
bool ok = set_workplane(Workplane, entity('workplane','3'))

REAL ARRAY YAxis[] = {0,1,0}
REAL ARRAY ZAxis[] = {0,0,1}
REAL ARRAY Origin[] = {10,20,30}
bool ok = set_workplane(entity('workplane','reference'), YAxis, ZAxis, Origin)
```

### 13.4 Choosing an option with INPUT CHOICE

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

### 13.5 Building and iterating a list

```powerMILL
CREATE PATTERN Daffy
CREATE PATTERN Duck

STRING LIST Patterns = {}
FOREACH pat IN folder('Pattern') {
    INT s = add_last(Patterns, pat.Name)
}

FOREACH name IN Patterns {
    PRINT = $name
}
```

### 13.6 Removing calculated toolpaths from a list

```powerMILL
FUNCTION CalculateNow(STRING LIST TpNames) {
    FOREACH Name IN TpNames {
        IF entity('toolpath',Name).Calculated {
            BOOL success = remove(TpNames,Name)
        }
    }

    IF size(TpNames) > 0 {
        STRING Msg = "These toolpaths are uncalculated"
        FOREACH name IN TpNames {
            $Msg = Msg + CRLF + name
        }
        $Msg = Msg + CRLF + "Do you want to calculate them now?"

        bool yes = 0
        $yes = QUERY $msg
        IF yes {
            WHILE size(TpNames) > 0 {
                STRING Name = remove_first(TpNames)
                ACTIVATE TOOLPATH $Name
                EDIT TOOLPATH ; CALCULATE
            }
        }
    }
}
```

### 13.7 Pausing for user interaction

```powerMILL
GET EXAMPLES 'cowling.dgk'
ROTATE TRANSFORM TOP
CREATE TOOL ; BALLNOSED
EDIT TOOL ; DIAMETER 10
EDIT BLOCK RESET
CREATE BOUNDARY ; SELECTED
STRING Msg = "Select surfaces for boundary, and press" + crlf + "RESUME when ready to continue"
EDIT BLOCK RESET
MACRO PAUSE $Msg
EDIT BOUNDARY ; CALCULATE
```

### 13.8 Entity-specific macro (collision check)

```powerMILL
FUNCTION Main(STRING $Selected_Toolpath) {
    BOOL $chk = 0
    $chk = ERROR $project.clearance
    IF $chk {
        EDIT PAR CREATE REAL "clearance"
    }

    IF ($powermill.Status.MultipleSelection.First) OR $powermill.Status.MultipleSelection.Total == 0 {
        $project.clearance = INPUT ${"Enter the holder clearance PowerMILL uses when checking the " + $powermill.Status.MultipleSelection.Total + " selected toolpaths for collisions "}
    }

    EDIT COLLISION HOLDER_CLEARANCE $project.clearance
    EDIT COLLISION TYPE COLLISION
    PRINT = "Processing toolpath " + $powermill.Status.MultipleSelection.Count
    EDIT COLLISION APPLY

    IF ($powermill.Status.MultipleSelection.Last) {
        MESSAGE INFO "All toolpaths have been checked "
    }
}
```

### 13.9 Recursive model hierarchy walk

```powerMILL
FUNCTION SelectHoles(OBJECT node) {
    IF (position(node.Name, "Hole") > -1) {
        INT i = select_components(node.Components)
    }
    FOREACH child IN node.Children {
        CALL SelectHoles(child)
    }
}
```

### 13.10 Writing a log file

```powerMILL
FILE OPEN "errorlog.txt" FOR APPEND AS log_file
FILE WRITE $log_entry TO log_file
FILE CLOSE log_file
```

### 13.11 Generating a sequence

```powerMILL
OBJECT seq = make_sequence(10, 5, 4)
PRINT = next_in_sequence(seq)
PRINT = next_in_sequence(seq)
PRINT = next_in_sequence(seq)
```

Output: `0010`, `0015`, `0020`.