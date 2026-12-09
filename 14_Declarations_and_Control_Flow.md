# PowerMill Macro Command Reference

## 14. Quick Reference

### 14.1 Declarations

```powerMILL
INT Count = 5
REAL Diameter = 2.5
STRING Tapefile = "MyFile.tap"
BOOL carryon = 0
ENTITY tp = entity('toolpath','1')
OBJECT seq = make_sequence(1)
INT ARRAY BottleArray[10] = {10,9,8,7,6,5,4,3,2,1}
STRING LIST MyStrings = {}
```

### 14.2 Control flow

```powerMILL
IF cond { }
IF cond { } ELSE { }
IF cond { } ELSEIF cond { } ELSE { }
SWITCH var { CASE 1 BREAK DEFAULT BREAK }
WHILE cond { }
DO { } WHILE cond
FOREACH item IN list { }
CONTINUE
BREAK
RETURN
```