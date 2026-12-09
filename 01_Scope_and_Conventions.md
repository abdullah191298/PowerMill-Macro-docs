# PowerMill Macro Command Reference

## 1. Scope and Conventions

### 1.1 What this document covers

- The PowerMill macro language: variables, types, expressions, operators, statements, functions.
- The built-in function library documented in the Macro Programming Guide.
- Entity and parameter access from macros.
- Input/output, dialogs and file handling.
- PowerMill commands that the official guide uses in its macro examples.
- Error handling, debugging and documented programming tips.

### 1.2 Conventions used in this document

| Convention | Meaning |
|---|---|
| `$name` | Value of a variable or parameter. The `$` prefix is optional in most contexts but **mandatory on the left side of an assignment**. |
| `${expression}` | Substitutes the value of an arbitrary expression into a PowerMill command. |
| `;` | Placeholder for the active entity in a PowerMill command (e.g. `EDIT TOOLPATH ; CALCULATE`). |
| `#` | Special entity token meaning the last/new entity (e.g. `ACTIVATE TOOL #`). |
| `//` | Comment. Everything after `//` on the line is ignored. |
| `[ ]` | Optional argument in a function signature. |
| `TYPE` | One of `INT`, `REAL`, `STRING`, `BOOL`, `ENTITY`, `OBJECT`. |

Commands are case-insensitive: `FORM BLOCK`, `Form Block` and `foRm bLock` are identical.

### 1.3 Page references

Page numbers in this document refer to the printed page numbers of the Macro Programming Guide (the PDF footer), not to PDF viewer page indices.

---