# PowerMill Macro Command Reference

## 8. Entities, Parameters and Model Hierarchy

### 8.1 Entity variables

`ENTITY` variables reference existing entities; they cannot create entities.

```powerMILL
ENTITY Daffy = entity('boundary','Duck')
ENTITY tp = entity('toolpath','1')
ENTITY sm = entity('stockmodel','SM')
ENTITY activeNc = entity('ncprogram','')
```

An entity variable can be used anywhere PowerMill expects an entity name:

```powerMILL
ACTIVATE TOOLPATH $tp
```

### 8.2 Property access

Properties are accessed with dots and can be chained:

```powerMILL
$tp.Name
$tp.RootType
$tp.Tool
$tp.Tool.Diameter
$tp.Calculated
$tp.Computed
$tp.Tolerance
$tp.Block.Limits.ZMax
$tp.ReferenceTool
$item.Coolant.Value
$fset.num_items
$node.Components
```

The special parameter `_keys` lists the immediate sub-parts of a parameter:

```powerMILL
IF member(UserParameters._keys, 'laser') {
    PRINT "User parameter exists"
}
```

### 8.3 Multi-selection status

When a macro is run as an entity-specific macro over a multiple selection:

| Parameter | Meaning |
|---|---|
| `powermill.Status.MultipleSelection.First` | True for the first selected entity |
| `powermill.Status.MultipleSelection.Last` | True for the last selected entity |
| `powermill.Status.MultipleSelection.Count` | Current index |
| `powermill.Status.MultipleSelection.Total` | Total number of selected entities |

### 8.4 Model hierarchy

CAD models can be hierarchical; PowerMill exposes a parameterised tree.

- The root node is the `Hierarchy` property of the model entity.
- Node objects have the type name `ModelHierarchyElement`.

| Property | Type | Description |
|---|---|---|
| `Name` | `STRING` | Node name; the root name equals the model name |
| `Path` | `STRING` | Ancestor names from the root, backslash-separated, including the node's own name |
| `Parent` | `MAP` | Parent node; the root's parent is always an error |
| `Children` | `ARRAY` of `MAP` | Child nodes |
| `Components` | `DATA {ModelCompList}` | Model components associated with the node |
| `Parameters` | `MAP (ModelMetadata)` | Key-value metadata |
| `SelectedInGUI` | `BOOL` | Not currently used; always false |

Recursive walk:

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

Direct access:

| Function | Description |
|---|---|
| `OBJECT model_tree_node(ENTITY model[, STRING path])` | Node at a path, or the root if the path is omitted |
| `OBJECT model_tree_node(STRING model_name[, STRING path])` | Same, by model name |
| `OBJECT LIST model_tree_nodes(ENTITY model[, STRING path])` | The node plus all descendants as a flat list |
| `OBJECT LIST model_tree_nodes(STRING model_name[, STRING path])` | Same, by model name |

Component selection functions:

| Function | Description |
|---|---|
| `INT select_components(DATA components)` | Select all components in a `ModelCompList`/`ModelCompSet` |
| `INT deselect_components(DATA components)` | Deselect all components |
| `INT number_selected(DATA components)` | Number of currently selected components |

Example:

```powerMILL
OBJECT node = model_tree_node("1", "1\part\group1")
INT n = number_selected(node.Components)
```

### 8.5 Entity functions

| Function | Description |
|---|---|
| `BOOL entity_exists(entity)` | True if the entity exists. Also `entity_exists('tool','MyTool')` or `entity_exists(entity('toolpath',''))`. |
| `STRING new_entity_name(type[, basename])` | Next name PowerMill assigns to a new entity of `type`. Optional `basename` returns the copy/clone name, e.g. `2_1`. |
| `INT segments(entity)` | Number of segments in a toolpath, boundary or pattern. |
| `INT toolpath_component_count(toolpath, type)` | Count of `'segments'`, `'links'` or `'leads'` in a toolpath. |
| `REAL ARRAY limits(entity)` | Six XYZ limits `[MinX,MaxX,MinY,MaxY,MinZ,MaxZ]`. Supported: pattern, boundary, toolpath, featureset, model. Also `limits('model','MyModel')`. |
| `REAL ARRAY toolpath_cut_limits(toolpath)` | XYZ limits of cutting moves; the toolpath must be calculated. |
| `BOOL geometry_equal(a, b)` | Geometric equivalence of two tools or two workplanes. |
| `REAL stockmodel_visible_volume(stockmodel)` | Stock model volume for the current drawing option. |

```powerMILL
REAL ARRAY Lims[] = limits('model','MyModel')
REAL MinX = Lims[0]
REAL MaxZ = Lims[5]
```