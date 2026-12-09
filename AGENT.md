# AGENT.md

Instructions for AI agents working in this repository.

## 1. Overview

This repository is a **documentation reference** (Markdown) for the Autodesk PowerMill macro language. It is **not** a software project and contains no runnable code.

- Single source of truth: official Autodesk documentation (Macro Programming Guide, PowerMill Help, Support Articles).
- Prose is English. Keep command names, function names, and parameters exactly as PowerMill uses them.
- Never invent commands, functions, or parameters that are not documented.
- Community material (forums, blogs) belongs only in a clearly separated appendix marked as unofficial.

## 2. File structure

- Files use numbered prefixes: `NN_Topic.md`. Sub-groups share a prefix (`03_*`, `07_*`, `10_*`, `14_*`).
- `00_Index.md` is the table of contents and must be updated whenever files are added, removed, or renamed.
- `15_Sources.md` is the registry of official sources; add every new source there.
- Section numbers inside headings (`### 4.5 ...`) must be **sequential and unique** within a chapter.
- Inline source references use: `> **Documented in:** Macro Programming Guide, pp. 25, 43.`

## 3. Formatting conventions

- Chapter heading: `# PowerMill Macro Command Reference`, then `## <number>. <Chapter name>`, then `### <n>.<m> <Title>`.
- Command blocks use ` ```powerMILL ` (note the casing).
- Tables use standard Markdown syntax; never use a leading `+` instead of `|`.
- One blank line between blocks; `---` between chapters.
- Never leave orphan code fences (` ``` ` without a pair) or duplicated lines.

## 4. Editing rules (mandatory)

1. **No duplication**: each topic has exactly one canonical location; cross-reference (`see Section X.Y`) instead of copying content.
2. **Unified error catalog** lives only in `11_Error_Handling_and_Debugging.md`. Do not duplicate the `V*/C*/IO*/M*` tables in 03/04/06.
3. **Renumber** sections sequentially after any delete/merge, and update all affected references.
4. **Removed files**: do not keep a duplicate copy; delete it and update `00_Index.md`.
5. **Verbatim quotes** from the official guide are allowed for examples, with the page number cited.
6. **Do not change meaning**: any technical correction must be backed by an official source.

## 5. Pre-finish validation checklist

Run these checks after every edit:

- [ ] No orphan code fences: find unpaired ` ``` `.
- [ ] No duplicate headings.
- [ ] Section numbers are sequential with no gaps or duplicates.
- [ ] Tables are well-formed (equal column count per row).
- [ ] `00_Index.md` matches the actual files.
- [ ] Every new source is logged in `15_Sources.md`.
- [ ] No duplicated content across files.

## 6. Helper commands

- Find orphan fences: `rg -n '^```\s*$' -g '*.md'`
- Find duplicate headings: `rg -N '^#{2,3} ' -g '*.md' | sort | uniq -d`
- List files in order: `ls *.md | sort`
