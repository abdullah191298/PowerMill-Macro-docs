# PowerMill Macro Command Reference

## 12. Version and Documentation Availability

### 12.1 Documented availability

| Version | Macro Programming Guide | Other macro documentation | Notes |
|---|---|---|---|
| 2021 | `PM_Macro_Programming_Guide.pdf` | PowerMill Help 2021 (HTML) | Same core language |
| 2022 | `PM-Macro_Programming_Guide_0.pdf` | PowerMill Help 2022 (HTML) | Trusted Macros introduced in 2022.1 |
| 2023 / 2024 | `pm-macro-programming-guide.pdf` (build 2023-02-08) | PowerMill Help 2023/2024; Toolpath Point Parameters PDF | Distributed with the 2024 offline documentation set |
| 2025 | PDFs discontinued; content moved into Help | PowerMill Help 2025 | Guide available from the PowerMill Help navigation; no standalone PDF published |
| 2026 | HTML Help only | PowerMill Help 2026 | Current online documentation |

### 12.2 Stability of the language

The macro language described in the guide (variables, statements, functions, entity access) is stable across the versions above. The most recent standalone PDF in the official documentation set is the build dated 2023-02-08 distributed with PowerMill 2024; from 2025 onwards the guide is published through the PowerMill Help navigation.

**Note regarding "new macro commands":** A Feb 2023 Autodesk Forum thread ("Can't find documentation (new macro commands)") noted that some macro commands exist which are not described in the downloadable guide. These are typically newer commands added for specific workflows or PowerMill versions. The core language (variables, types, operators, control flow, built-in functions, entity access, file I/O) described in the guide is stable across PowerMill 2021-2026.

New functionality is documented in the Help parameter reference and in separate PDFs such as **Toolpath Point Parameters**. For version-specific parameters and commands, use the Help parameter reference shipped with your installed version.

### 12.3 Where to find parameters for a specific version

- **Help > Documentation > Parameters > Reference** inside PowerMill.
- **Help > Documentation > Parameters > Summary** for the list of usable parameters.
- Local HTML copy: `C:\Program Files\Autodesk\PowerMill <version>\lib\locale\C\PARREF\index.html`.
- Command discovery with **Echo Commands** and the **Command Window**.
- `HELP` in the Command Window lists available commands; `HELP EDIT TOOLPATH` narrows the list to a command family.