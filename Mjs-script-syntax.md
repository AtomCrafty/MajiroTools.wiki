# Mjs script syntax and grammar

The uncompiled `.mjs` script syntax looks like a fusion between C and JavaScript.


## Identifiers

### Prefixes and postfixes

Prefixes and postfixes are essential (and mandatory) for identifiers.

<table>
<tr><th>Prefix Identifiers</th><th>Postfix Types</th></tr>
<tr><td>

|    |Identifies|Storage   |
|:--:|:---------|:---------|
|`$` |function  | -        |
|`#` |variable  |persistent|
|`@` |variable  |savefile  |
|`%` |variable  |thread    |
|`_` |variable  |local     |
|` ` |*invalid* | -        |
</td><td>

|    |Type       |
|:--:|:----------|
|` ` |Int        |
|`%` |Float      |
|`$` |String     |
|`#` |IntArray   |
|`%#`|FloatArray |
|`$#`|StringArray|
</td></tr></table>

### Groups

Groups act as namespaces for identifiers. A group is defined in-script with the following line:
```cpp
#group "<NAME>"
```

|Group      |Scope |
|:----------|:-----|
|`@`        |local |
|`@GLOBAL`  |global|
|*`@<NAME>`*|user-defined|

### Identifier structure

| S |Identifier| T |Group|
|:-:|:--------:|:-:|:----|
|`$`|`handle_float`|`%`|`@GLOBAL`|


## Preprocessor

```cpp
#include "includes\stdio.mjh"
#group "MYNAMESPACE"
#define MY_MACRO  0  // Comments can appear with defines
#if
//#elif   // usage unknown
#else
#endif
```

## Keywords

```cpp
if, else if, else
for, while, do while
switch, case, default, break, unbreak
return, goto
void, func, var
setskip, constructor, destructor
```

## Special variables

```cpp
__SYS__NumParams // number of arguments passed to function
```

## Variable declaration

```js
var _onevar, _morevar;
var _local_var;       // value is stored in stack-frame
var %threadlocal_var; // value is stored in thread
var @savefile_var;    // value is stored in save-game
var #persistent_var;  // value is stored globally, and persists even when rebooting the game
```

## Function declaration

```js
void $function_without_return(void) {
}
func $function_with_return(void) {
}
void $function_with_args(_arg1, _another_arg, _str_arg$) {
}
```
