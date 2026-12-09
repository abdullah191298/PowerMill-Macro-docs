# PowerMill Macro Command Reference

## 9. Files and Directories

### 9.1 Opening and closing files

```
FILE OPEN <pathname-of-file> FOR <READ|WRITE|APPEND> AS <handle>
FILE CLOSE <handle>
```

A handle cannot be used for more than one file at a time; close it before reuse.

```powerMILL
FILE OPEN "d:\my-files\fred.txt" FOR WRITE AS output
FILE CLOSE output
```

### 9.2 Writing

```
FILE WRITE $<variable> TO <handle>
```

| Variable type | Behaviour |
|---|---|
| Scalar (`INT`, `BOOL`, `REAL`, `STRING`) | Writes one line, unless the string itself contains newlines |
| Array or list | Writes every element on its own line |
| Subscripted element | Writes that element only, e.g. `FILE WRITE $greeting[1] TO "out"` |

### 9.3 Reading

```
FILE READ $<variable> FROM <handle>
```

| Variable type | Behaviour |
|---|---|
| Scalar | Reads one line and converts it to the variable type |
| Array | Reads one line per element starting at index 0; if EOF is reached first, the remaining elements are unchanged |
| List | Reads all remaining lines; existing elements are overwritten and the list is extended as needed |

### 9.4 File and directory utilities

| Command | Effect |
|---|---|
| `DELETE FILE <filename>` | Delete a file |
| `DELETE DIRECTORY <directory>` | Delete a directory |
| `COPY FILE <source> <destination>` | Copy a file |
| `COPY DIRECTORY <source> <destination>` | Copy a directory |
| `CD "path"` | Change working directory; bare `CD` returns to PowerMill's start directory |
| `MKDIR "path"` | Create a directory path, including missing intermediate directories |

### 9.5 Log pattern

```powerMILL
FILE OPEN "errorlog.txt" FOR APPEND AS log_file
FILE WRITE $log_entry TO log_file
FILE CLOSE log_file
```