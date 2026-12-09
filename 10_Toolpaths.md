# PowerMill Macro Command Reference

## 10. PowerMill Commands Used in Macros

### 10.3 Toolpaths

```powerMILL
CREATE TOOLPATH 'bbb' RASTER
ACTIVATE TOOLPATH $tp.Name
EDIT TOOLPATH ; CALCULATE
EDIT TOOLPATH $TpName CALCULATE
EDIT TOOLPATH $tp.Name CALCULATE
EDIT TOOLPATH LEADS RETRACTDIST "200.0"
EDIT TOOLPATH LEADS APPROACHDIST "200"
INVALIDATE TOOLPATH $tp.Name
RENAME TOOLPATH ; $NewName
RENAME TOOLPATH $tp.Name $NewName
IMPORT TEMPLATE ENTITY TOOLPATH "Finishing/Raster-Flat-Finishing.ptf"
IMPORT TEMPLATE ENTITY TOOLPATH "Drilling\Drilling.ptf"
BATCH PROCESS
```

`EDIT TOOLPATH ; CALCULATE` is the documented pattern for recalculating the active toolpath. The active entity can also be named explicitly: `EDIT TOOLPATH $Name CALCULATE`.

> **Documented in:** Macro Programming Guide, pp. 25, 35, 57, 59, 77, 89.