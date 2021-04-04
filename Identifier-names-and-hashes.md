# Identifier names and hashes #

All identifier names (variables and functions) follow strict rules to maintain a type system without needing any extra work done at compile time.

## Prefixes and scope

Prefixes determine the location of variables, and also identify functions.

|Char|Scope     |Usage   |
|:---|:---------|:-------|
|`$` |*global*  |func    |
|`_` |local     |var<br>func argument|
|`#` |savefile  |var     |
|`%` |thread    |var     |
|`@` |persistent<br>(global)|var|

## Postfixes and type

Postfixes identify the type of a variable, and the type of a function's return. Although arrays can be accessed with 1~3 dimensions, **all arrays are 3D**, so the `#` postfix does not change with dimensions.

|Char|Type        |Code|Internal Name|
|:---|:-----------|:---|:------------|
|*none*|int       |`0` |             |
|`%` |float       |`1` |             |
|`$` |string      |`2` |             |
|`#` |int array   |`3` |INT\_ARRAY   |
|`%#`|float array |`4` |FIXED\_ARRAY |
|`$#`|string array|`5` |STRING\_ARRAY|

## Namespaces

Namespaces are placed *after* the identifier and postfix, and are used to avoid name conflicts.

**Example:** `#init@GLOBAL` defines a **savefile** scope, **int** type variable with the **GLOBAL** namespace.

Most scripts will use their own namespace. The source syntax for defining this is:

```cpp
#group "GROUPNAME"
```

Local variables and function arguments have no namespace, i.e. `_varname@` is the identifier.
Global variables have the `@GLOBAL` namespace.

**Compile behavior:** When no trailing `@` is added, the current scope is assumed, i.e. the current **#group** for the script, and `@` for inside a function. Variable (and possibly) function declarations can explicitly define a different scope if needed.

**Runtime behavior:** When using the `$get_variable` and `$set_variable` syscalls, `@GLOBAL` is appended by default if no namespace is included.

## Hashing

Identifier names are stored as a standard [CRC-32](https://en.wikipedia.org/wiki/Cyclic_redundancy_check) hash. The hash is done **with** prefixes, postfixes, and full namespace attached. Unfortunately, the hashes for **syscall** functions are not yet understood, so recreating system call names is near-impossible outside of relying on existing `.mjs` script files.

See the [unhash\_name](https://github.com/trigger-segfault/unhash_name) tool for brute-force reversing name hashes. Works best with short local variables.