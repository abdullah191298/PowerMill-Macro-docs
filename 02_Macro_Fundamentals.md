# PowerMill Macro Command Reference

## 2. Macro Fundamentals

### 2.1 What a macro is

A macro is a file containing a sequence of PowerMill commands. Macros automate recurrent operations and can call other macros. Recorded macros use the `.mac` extension and appear under the **Macros** branch of the Explorer.

There are two categories:

| Type | Description |
|---|---|
| Initialisation macro | `pmuser.mac`, run automatically when PowerMill starts. A blank copy ships in `C:\Program Files\Autodesk\PowerMillxxxxx\lib\macro`. It can also be placed in the `pmill` folder directly below the Home area for per-login settings. |
| User-defined macro | Any macro you create to automate operations. |

### 2.2 Creating a macro

Two documented methods:

1. **Record** a sequence of commands in PowerMill.
2. **Write** the macro in a text editor.

### 2.3 Recording a macro

Only values that you **change** in dialogs are recorded. To capture a value that is already set, re-enter it during recording.

1. From the Macros context menu, select **Record**.
2. Choose a directory and file name, then click **Save**. The macro icon turns red while recording.
3. Perform the operations. Re-enter any dialog value you want recorded.
4. From the Macros context menu, select **Stop**.

### 2.4 Running a macro

1. Expand **Macros**, select the macro.
2. From the individual macro menu, select **Run**.

Alternatively, double-click the macro name in the Explorer.

A newly recorded macro is placed in the local folder (the folder to which the project is saved) and is added to the macro search path. The list is not refreshed dynamically; collapse and re-expand the **Macros** node to regenerate it.

### 2.5 Editing a macro

1. Expand **Macros** and select the macro.
2. From the individual macro menu, select **Edit**. The file opens in the application associated with `.mac` files (WordPad by default).
3. Edit the commands and save.

### 2.6 Running macros from within macros

Small single-purpose macros can be called from a larger macro:

```powerMILL
macro h400_prefs
macro iniblock
```

Precede a line with `//` to comment it out.

### 2.7 Macro search paths

Manage paths from **Macros > Macro Paths**, or **File > Options > Customise Paths**. PowerMill searches these folders automatically and lists the macros in the Explorer.

| Token | Meaning |
|---|---|
| `.` | Local folder (the folder to which the project is saved) |
| `~` | Home directory |

Only paths that contain at least one macro are shown. Use the promote/demote buttons to change search order, then close the dialog and re-expand the **Macros** node.

### 2.8 Macro security (Trusted Macros)

PowerMill 2022.1 introduced a security check that inspects macros for potentially hazardous commands before running them. When a macro is flagged, the user can:

- **Trust it** - adds the macro to the trusted list and bypasses the warning next time.
- **Don't trust** - halts the macro.
- **Inspect** - opens the macro text for review.

A complete folder can be marked safe in the security options. (Source: Autodesk Advanced Manufacturing, "Trusted Macros Tutorial - PowerMill 2022.1".)

### 2.9 Initialisation macro (pmuser.mac)

The initialisation macro `pmuser.mac` is automatically run when PowerMill starts. By default, a blank copy exists in `C:\Program Files\Autodesk\PowerMillxxxxx\lib\macro`. This macro can be used to:

- Set default parameters and settings for all new projects
- Configure macro security preferences
- Define custom toolbar ribbons or menu items
- Set up frequently used tool definitions or parameters
- Configure environment defaults (workplanes, units, etc.)

The `pmuser.mac` can also be placed in the `pmill` folder directly below the Home area, which enables personalized macro settings for individual login accounts. When PowerMill starts, it searches the default location first, then the home-area `pmill` folder, allowing per-user customization while maintaining system-wide defaults.

**Trusted Macros Tutorial - PowerMill 2022.1** provides detailed guidance on creating safe initialization macros.

### 2.10 Running without GUI feedback

Use `NOGUI` (for example inside a `MODE` command) to suppress GUI items. It is equivalent to issuing `GRAPHICS LOCK` at the start of the mode. Some interactive selection operations, such as pattern segment selection, may not work in this mode.

---
