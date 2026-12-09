# PowerMill Macro Command Reference

## 3. Language Reference

### 3.5 Arrays

Syntax:

```
BASIC-TYPE ARRAY name[n] = {…}
```

Rules:

- The size is fixed at declaration and cannot change.
- Every member must be initialised, and all members must have the same basic type.
- The first element has index `0`.
- If the size in brackets is left empty, PowerMill infers it from the initialisation list.

```powerMILL
STRING ARRAY MyArray[3] = {'First','Second','Third'}
STRING ARRAY MyArray2[] = {'First','Second','Third','Fourth'}
PRINT = size(MyArray2)
```

Access elements by subscript:

```powerMILL
INT Index = 0
WHILE Index < size(MyArray) {
    PRINT MyArray[Index]
    $Index = Index + 1
}
```

### 3.6 Lists

Lists are dynamic: items can be added and removed. A list can be created empty, from an initialisation list, or from an array.

```powerMILL
STRING LIST MyStrings = {}
STRING LIST MyListTwo = {'First','Second'}
STRING LIST MyListFromArray = MyArray
```

Lists can be used anywhere an array is accepted, including `FOREACH` and function arguments:

```powerMILL
INT LIST MyList = {10,20,30,40}
INT Val = MyList[2]
```

Mutation semantics:

| Function | Return value |
|---|---|
| `add_first(list, item)` | New number of items |
| `add_last(list, item)` | New number of items |
| `remove_first(list)` | The removed item |
| `remove_last(list)` | The removed item |
| `remove(list, value)` | `1` if the value was found and removed, otherwise `0` |
| `remove_duplicates(list)` | Number of items removed |
| `sort`, `reverse`, `set_union`, `intersection`, `subtract`, `extract`, `filter` | A new list |

`OBJECT ARRAY` is not allowed; use `OBJECT LIST`.