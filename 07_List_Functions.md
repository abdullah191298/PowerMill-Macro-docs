# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.6 List functions

| Function | Description |
|---|---|
| `components(entity)` | Components of an object (NC Program, Group, feature set, model components, compound holes) |
| `fill(int size, object value)` | List of the given size, every element set to `value` |
| `folder(string folder)` | All entities in a folder, including subfolders |
| `is_empty(list)` | True if the list has no content |
| `member(list, value)` | True if the list contains the value |
| `list + list` | Concatenates lists/arrays |
| `remove_duplicates(list)` | Removes duplicates; returns the number removed |
| `set_union(list1, list2)` | Items from both lists, duplicates removed |
| `intersection(list1, list2)` | Items present in both lists |
| `subtract(list1, list2)` | Items in the first list but not the second |
| `add_first(list, item)` | Add at the start; returns the new item count |
| `add_last(list, item)` | Add at the end; returns the new item count |
| `remove_first(list)` | Remove and return the first item |
| `remove_last(list)` | Remove and return the last item |
| `remove(list, value)` | Remove the first occurrence; returns 1 if found |
| `extract(list, par_name)` | List of the named parameter extracted from each item |
| `filter(list, expression)` | Sub-list matching the expression; `this` refers to the current item |
| `sort(list)` | Sort scalars ascending |
| `sort(list, string field)` | Sort objects/entities on a scalar field |
| `reverse(list)` | Reverse order (used for descending sort) |
| `size(list/array/par)` | Number of items, or number of immediate sub-parameters |

Root folder names accepted by `folder()` are case-sensitive:

`MachineTool`, `NCProgram`, `Toolpath`, `Tool`, `Boundary`, `Pattern`, `Featureset`, `Workplane`, `Level`, `Model`, `StockModel`, `Group`.

Examples:

```powerMILL
STRING LIST TpNames = {}
FOREACH tp IN folder('Toolpath\MyFolder') {
    INT Size = add_last(TpNames, tp.name)
}

STRING LIST names = extract(folder('toolpath'), 'Name')
STRING LIST bad = filter(folder('toolpath'), "size(this.BadSurfaces.List) > 0")
```

Ordering note: to preserve Explorer order, pair `add_last` with `remove_first`, or `add_first` with `remove_last`.