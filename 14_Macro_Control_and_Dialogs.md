# PowerMill Macro Command Reference

## 14. Quick Reference

### 14.5 Macro control

```powerMILL
MACRO file.mac arg1 arg2
MACRO PAUSE "text"
MACRO RUN
MACRO ABORT
MACRO ABORT ALL
MACRO DEBUG file.mac args
DOCOMMAND $cmd
UNSET MACROFIX
SET MACROFIX
RESET LOCALVARS
```

`MACRO DEBUG` is documented in PowerMill Help ("To debug a macro"), not in the Macro Programming Guide.

### 14.6 Dialog and graphics suppression

```powerMILL
DIALOGS MESSAGES OFF
DIALOGS MESSAGE ON
DIALOGS ERROR OFF
DIALOGS ERROR ON
GRAPHICS LOCK
GRAPHICS UNLOCK
```

### 14.7 File handling

```powerMILL
FILE OPEN "path" FOR WRITE AS handle
FILE WRITE $var TO handle
FILE READ $var FROM handle
FILE CLOSE handle
DELETE FILE "path"
COPY FILE "source" "destination"
MKDIR "path"
CD "path"
```

### 14.8 Common functions

```powerMILL
size(list)
add_first(list, item)
add_last(list, item)
remove_first(list)
remove_last(list)
remove(list, value)
remove_duplicates(list)
sort(list)
sort(list, 'Name')
reverse(list)
set_union(a, b)
intersection(a, b)
subtract(a, b)
extract(list, 'Name')
filter(list, "expression")
member(list, value)
is_empty(list)
folder('Toolpath')
entity('toolpath','1')
entity_exists('tool', 'MyTool')
new_entity_name('workplane')
pathname('toolpath', 'name')
dirname(path)
basename(path)
limits(entity)
toolpath_cut_limits(toolpath)
segments(toolpath)
toolpath_component_count('toolpath','1','segments')
geometry_equal(a, b)
stockmodel_visible_volume(stockmodel)
pwd()
make_sequence(10,5,4)
next_in_sequence(seq)
components(entity)
values(parameter)
select(cond; a; b)
evaluate("5*5")
int(x)
real(x)
string(x)
trim(s)
ucase(s)
lcase(s)
substring(s, start, length)
position(s, target)
replace(s, target, replacement)
tokens(s)
max(list)
min(list)
ERROR expression
```

### 14.9 Operators

```powerMILL
+  -  *  /  %  ^
==  !=  <  <=  >  >=
AND  OR  XOR  NOT
()
[]
${expression}
```

### 14.10 Reserved and structural keywords

```powerMILL
INT REAL STRING BOOL ENTITY OBJECT ARRAY LIST OUTPUT
FUNCTION CALL RETURN INCLUDE Main
IF ELSE ELSEIF SWITCH CASE DEFAULT BREAK CONTINUE
WHILE DO FOREACH IN
MACRO PAUSE RUN ABORT DEBUG
PRINT PAR
INPUT ENTITY MULTIPLE CHOICE
QUERY MESSAGE INFO WARN ERROR
FILESELECT
FILE OPEN CLOSE READ WRITE
DOCOMMAND MODE NOGUI BATCH PROCESS
DIALOGS MESSAGES ERROR GRAPHICS LOCK UNLOCK
MACROFIX SET UNSET RESET LOCALVARS
```