# PowerMill Macro Command Reference

## 10. PowerMill Commands Used in Macros

### 10.4 Boundaries

```powerMILL
CREATE BOUNDARY ; SELECTED
CREATE BOUNDARY Shallow30 SHALLOW
EDIT BOUNDARY ; CALCULATE
EDIT BOUNDARY $name SELECT AREA LT $diam
DELETE BOUNDARY $name SELECTED
EDIT BOUNDARY $name OFFSET $offset
EDIT BOUNDARY $name OFFSET ${-offset}
EDIT BOUNDARY $name ARCFIT 0.01
EDIT BOUNDARY ; SMASH $tol
```

> **Documented in:** Macro Programming Guide, pp. 25-26, 49, 51.

### 10.5 Patterns

```powerMILL
CREATE PATTERN Daffy
EDIT PATTERN ; CURVEEDITOR NOGUI START
```

> **Documented in:** Macro Programming Guide, pp. 33, 59.

### 10.6 Folders

```powerMILL
CREATE FOLDER 'Tool' 'Endmills'
CREATE IN 'Tool\Endmills' TOOL 'End 20' ENDMILL
```

> **Documented in:** Macro Programming Guide, p. 29.

### 10.7 Workplanes and feature sets

```powerMILL
CREATE WORKPLANE 1
DELETE WORKPLANE 2
ACTIVATE FEATURESET $Fset
ACTIVATE WORKPLANE FROMENTITY FEATURESET $Fset
```

> **Documented in:** Macro Programming Guide, pp. 59, 103.
