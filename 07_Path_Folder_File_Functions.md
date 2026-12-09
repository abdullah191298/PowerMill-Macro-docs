# PowerMill Macro Command Reference

## 7. Built-in Function Library

### 7.7 Path, folder and file functions

| Function | Description |
|---|---|
| `pathname(entity ref)` | Full folder name of an entity, or `""` if it does not exist |
| `pathname(string type, string name)` | Same, by type and name |
| `dirname(string path)` | Directory prefix of a path |
| `basename(string path)` | Non-directory suffix of a path |
| `project_pathname(bool basename)` | `0` = full project path, `1` = project name |
| `active_folder()` | Name of the currently active Explorer folder |
| `folder_list(folder_name)` | Names of folders in the project |
| `get_folders(folder)` | List of subfolders below a path |
| `folder_exists(path)` | True if an Explorer folder path exists |
| `dir_exists(path)` | True if a disk directory exists |
| `file_exists(path)` | True if a disk file exists |
| `list_files(string flags, string directory[, string filetype])` | Files matching flags: `"all"`, `"files"`, `"dirs"`; a `+` suffix recurses |
| `file_list(<type>, directory, filespec)` | Same family of functionality |
| `string pwd()` | Path of the current working directory. |

Examples:

```powerMILL
STRING LIST files = list_files("files", pwd())
$files = list_files("files", "c:\temp", ".stl")
$files = list_files("dirs+", pwd())
```