# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.4 Workplane

| Function | Description |
|---|---|
| `set_workplane(workplane, workplane2)` | Copy origin and axes from the second workplane into the first |
| `set_workplane(workplane, yaxis, zaxis, origin)` | Define origin and axes of a workplane entity |

```powerMILL
bool ok = set_workplane(Workplane, entity('workplane','3'))
REAL ARRAY YAxis[] = {0,1,0}
REAL ARRAY ZAxis[] = {0,0,1}
REAL ARRAY Origin[] = {10,20,30}
bool ok = set_workplane(entity('workplane','reference'), YAxis, ZAxis, Origin)
```
