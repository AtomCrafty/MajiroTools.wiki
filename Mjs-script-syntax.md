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

|Group          |Scope         |
|:--------------|:-------------|
|`@`            |local         |
|`@GLOBAL`      |global        |
|`@MAJIRO_INTER`|system calls  |
|*`@<NAME>`*    |*user-defined*|

### Identifier structure

| S |Identifier| T |Group|
|:-:|:--------:|:-:|:----|
|`$`|`handle_float`|`%`|`@GLOBAL`|

## Comments

```cpp
// line comment
/* block
comment */
```

## Operators

**Note:** The following operators have never been observed in-script, but are known to exist: `%`, `^`, `~`, `++x`, `--x`

```cpp
// Unary:
x--; x++; --x; ++x; !x; -x; ~x; //unknown: +x;

// Binary:
x+y; x-y; x*y; x/y; x%y; x&y; x|y; x^y;
x&&y; x||y; x==y; x!=y; x<y; x<=y; x>y; x>=y;

// Assignment:
x=y;
// Compound:
x+=y; x-=y; x*=y; x/=y; x%=y; x&=y; x|=y; x^=y;
```

## Preprocessor

```cpp
#include "flags.txt"
#include "includes\stdio.mjh"
#group "MYNAMESPACE"
#group push|pop             // Push or pop current group from stack, allowing to temporarily overwrite the current group (used in headers)
#forcecr on|off             // If you put this in, line breaks will be normal (force carriage return?)
#forcegr "$foo();", "$bar$baz$"  // Possibly defines a list of functions that will automatically trigger the "$foo()" statements. "gr" may be shorthand for "graphics"
#forcewipeonblank on|off    // The last line is \p \w automatically
#subst "s/pattern/repl/"    // Regex replace macro, uses "\#"-style replacement and not "$#" (quotes do not end string until the '/' character)
#use_readflg on|off         // This source is judged as read (likely affects second field in .mjo script format)
#define MY_MACRO  0         // Comments can appear with defines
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

## Declarations

### Variable declaration
All user-variables are required to be defined ahead of time, in similar fashion to C. Though they do not need to appear immediately at the beginning of a function, just before their usage. Variables probably do not support declarations *with* assignment, which includes for declarations within for loops.
```js
var _onevar, _morevar;
var _local_var;       // value is stored in stack-frame
var %threadlocal_var; // value is stored in thread
var @savefile_var;    // value is stored in save-game
var #persistent_var;  // value is stored globally, and persists even when rebooting the game
```

### Function declaration
Function declarations also follow similar patterns to C. The **void** argument seems to be mandatory when no argument's exist.
```js
void $function_with_no_args(void) {
}
void $function_with_args(_arg1, _another_arg, _str_arg$) {
}
func $function_returns_int(void) {
}
func $function_returns_string$(void) {
}
func $function_returns_floatarray%#(void) {
}
// Optionals are defined with [], and can appear before or after a comma
func $function_with_optionals(_page[, _xin, _yin]) {
}
func $function_with_optionals2(_page, [_xin, _yin]) {
}
```

#### Function predeclaration

```cpp
// predeclared function contained within same script
func $check_font_change_only(void);

// predeclared functions from pic.mjo
func $picpic_shortfix$@PIC(_fn$);
void $pic_unpack_zyouzan@PIC(_to, _fn$[, _xin, _yin]);

// predeclared function from pic.mjo (within a function)
void $ame_stop@PIC();
$ame_stop@PIC(); // called immediately afterwards
```

## Special block syntaxes

There are 3 identified types of special blocks seen in Majiro source scripts.

#### constructor
The constructor acts as an initialization for the function/thread(?) it's defined in. Usage of this block is not fully understood, as it's only appearance in available source scripts is immediately at the beginning of a function. If there are opcodes used specifically for the constructor, it's possible they are not required if the constructor is immediately run. This block has only ever been observed in a function also containing a destructor block, however its likely they can be used independently if there is no required cleanup.
```cpp
constructor {
  //...
}
```

#### destructor
The destructor block acts as a cleanup method for the function/thread(?) it's defined in. A destructor only becomes active once execution in the function reaches the block. After which, it will be called during thread cleanup. There is potential that defining more than one destructor in a single function is supported, but any new destructor block would replace the old block, causing the old to never execute. There is one opcode dedicated to the destructor's functionality.
```cpp
destructor {
  //...
}
```

#### setskip
This is a VN-related syntax. It's usage isn't fully understood, but it acts as some sort of loop and contains many type of wait executions. There are multiple opcodes used specifically for this block's functionality.
```cpp
setskip {
  //...
}
```