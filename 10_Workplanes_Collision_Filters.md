# PowerMill Macro Command Reference

## 10. PowerMill Commands Used in Macros

### 10.8 Filters

```powerMILL
EDIT FILTER TYPE STRIP
EDIT FILTER TYPE REDISTRIBUTE
```

> **Documented in:** Macro Programming Guide, p. 57.

### 10.9 Collision checking

```powerMILL
EDIT COLLISION HOLDER_CLEARANCE $project.clearance
EDIT COLLISION TYPE COLLISION
EDIT COLLISION APPLY
```

> **Documented in:** Macro Programming Guide, p. 105.

### 10.10 Tool axis

```powerMILL
EDIT TOOLAXIS TYPE LEADLEAN
EDIT TOOLAXIS LEAD "5"
EDIT TOOLAXIS LEAN "5"
EDIT TOOLAXIS TYPE VERTICAL
```

> **Documented in:** Macro Programming Guide, p. 55.

### 10.11 Parameters

```powerMILL
EDIT PAR "Stepover" EVAL "Tool.Diameter * 0.6"
EDIT PAR "Stepover" "Tool.Diameter * Factor"
EDIT PAR NOQUERY
EDIT PAR CREATE REAL "clearance"
EDIT PAR "parent(machine_axis('T')).ModelList.Opacity" "25"
```

Rules:

- `$variable` input is accepted only when the variable has a numeric value; string parameters cannot be set this way.
- A macro variable used in a retained `EDIT PAR` expression without `EVAL` causes an error, because the variable ceases to exist when the macro ends.
- `EDIT PAR NOQUERY` suppresses the query dialog raised for a locked parameter.

> **Documented in:** Macro Programming Guide, pp. 27, 43, 97, 99, 105.

### 10.12 Miscellaneous

```powerMILL
GET EXAMPLES 'cowling.dgk'
ROTATE TRANSFORM TOP
MODE NOGUI WORKPLANE_EDIT START "1"
DIALOGS MESSAGES OFF
DIALOGS ERROR OFF
GRAPHICS UNLOCK
RESET LOCALVARS
SET MACROFIX
UNSET MACROFIX
```

> **Documented in:** Macro Programming Guide, pp. 25, 43, 59, 117-119.
