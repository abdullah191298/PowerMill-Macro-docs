# PowerMill Macro Command Reference

## 14. Quick Reference

### 14.3 Functions

```powerMILL
FUNCTION Name(INT a, OUTPUT STRING b) { }
FUNCTION Main(INT Count) { CALL Name(Count, result) }
INCLUDE common.inc
```

### 14.4 Input and output

```powerMILL
$var = INPUT "prompt"
REAL X = INPUT "prompt"
STRING name = INPUT ENTITY TOOL "prompt"
ENTITY LIST list = INPUT ENTITY MULTIPLE TOOLPATH "prompt"
INT c = INPUT CHOICE $Opts "prompt"
BOOL yes = QUERY "prompt"
MESSAGE INFO "text"
MESSAGE WARN "text"
MESSAGE ERROR "text"
PRINT "text"
PRINT = expression
PRINT PAR "expression"
$file = FILESELECT "prompt"
```