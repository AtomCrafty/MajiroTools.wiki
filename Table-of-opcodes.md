# Table of opcodes

<!-- table style reference: <https://en.cppreference.com/w/cpp/keyword> -->
<!-- GitHub allowed HTML: <https://gist.github.com/seanh/13a93686bf4c2cb16e658b3cf96807f2> -->

<table><thead>
<tr><th align="center">A-B</th><th align="center">C-O</th><th align="center">P-Z</th></tr>
</thead><tbody>
<tr><td align="left" valign="top">

<a href="#add"><samp>add.</samp></a> <kbd>operator +</kbd> <br>
<a href="#alloca"><samp>alloca</samp></a> <br>
<a href="#and"><samp>and</samp></a> <kbd>operator &amp;</kbd> <br>
<a href="#andl"><samp>andl</samp></a> <kbd>operator &amp;&amp;</kbd> <br>
<a href="#argcheck"><samp>argcheck</samp></a> <br>
<a href="#bgecase"><samp>bge.case</samp></a> <kbd>case &lt;</kbd> <br>
<a href="#bgtcase"><samp>bgt.case</samp></a> <kbd>case &lt;=</kbd> <br>
<a href="#blecase"><samp>ble.case</samp></a> <kbd>case &gt;</kbd> <br>
<a href="#bltcase"><samp>blt.case</samp></a> <kbd>case &gt;=</kbd> <br>
<a href="#bnecase"><samp>bne.case</samp></a> <kbd>case ==</kbd> <br>
<a href="#br"><samp>br</samp></a> <kbd>goto</kbd> <br>
<a href="#brfalse"><samp>brfalse</samp></a> <kbd>if()</kbd> <br>
<a href="#brtrue"><samp>brtrue</samp></a> <kbd>if(!)</kbd> <br>
<a href="#brcase"><samp>br.case</samp></a> <kbd>switch()</kbd> <br>
<a href="#bsel"><samp>bsel.1</samp></a> <br>
<a href="#bsel"><samp>bsel.2</samp></a> <br>
<a href="#bsel"><samp>bsel.3</samp></a> <br>
<a href="#bsel"><samp>bsel.4</samp></a> <br>
<a href="#bsel"><samp>bsel.5</samp></a> <br>
<a href="#bselclr"><samp>bsel.clr</samp></a> <br>
<a href="#bsel"><samp>bsel.x</samp></a> <br>
<a href="#bseljmp4"><samp>bsel.jmp.4</samp></a> <br>

</td><td align="left" valign="top">

<a href="#call"><samp>call</samp></a> <kbd>func()</kbd> <br>
<a href="#call"><samp>callp</samp></a> <kbd>func()</kbd> <br>
<a href="#ceq"><samp>ceq.</samp></a> <kbd>operator ==</kbd> <br>
<a href="#cge"><samp>cge.</samp></a> <kbd>operator &gt;=</kbd> <br>
<a href="#cgt"><samp>cgt.</samp></a> <kbd>operator &gt;</kbd> <br>
<a href="#cle"><samp>cle.</samp></a> <kbd>operator &lt;=</kbd> <br>
<a href="#clt"><samp>clt.</samp></a> <kbd>operator &lt;</kbd> <br>
<a href="#cne"><samp>cne.</samp></a> <kbd>operator !=</kbd> <br>
<a href="#conv"><samp>conv.</samp></a> <kbd>type cast</kbd> <br>
<a href="#ctrl"><samp>ctrl</samp></a> <kbd>\\a \\a()</kbd> <br>
<a href="#div"><samp>div.</samp></a> <kbd>operator /</kbd> <br>
<a href="#ld"><samp>ld</samp></a> <kbd>load var</kbd> <br>
<a href="#ldc"><samp>ldc.</samp></a> <kbd>literal</kbd> <br>
<a href="#ldelem"><samp>ldelem</samp></a> <kbd>load var\[\]</kbd> <br>
<a href="#ldstr"><samp>ldstr</samp></a> <kbd>literal</kbd> <br>
<a href="#line"><samp>line</samp></a> <br>
<a href="#mul"><samp>mul.</samp></a> <kbd>operator \*</kbd> <br>
<a href="#neg"><samp>neg.</samp></a> <kbd>unary -</kbd> <br>
<a href="#not"><samp>not</samp></a> <kbd>unary ~</kbd> <br>
<a href="#notl"><samp>notl</samp></a> <kbd>unary !</kbd> <br>
<a href="#or"><samp>or</samp></a> <kbd>operator \|</kbd> <br>
<a href="#orl"><samp>orl</samp></a> <kbd>operator \|\|</kbd> 

</td><td align="left" valign="top">

<a href="#pop"><samp>pop</samp></a> <br>
<a href="#pos"><samp><s>pos.</s></samp></a> <kbd><s>unary +</s></kbd> <br>
<a href="#proc"><samp>proc</samp></a> <br>
<a href="#rem"><samp>rem</samp></a> <kbd>operator %</kbd> <br>
<a href="#ret"><samp>ret</samp></a> <kbd>return()</kbd> <br>
<a href="#shl"><samp>shl</samp></a> <kbd>operator &lt;&lt;</kbd> <br>
<a href="#shr"><samp>shr</samp></a> <kbd>operator &gt;&gt;</kbd> <br>
<a href="#st"><samp>st.</samp></a> <kbd>assign =</kbd> <br>
<a href="#st_"><samp>st.\_.</samp></a> <kbd>compound \_=</kbd> <br>
<a href="#st"><samp>stp.</samp></a> <kbd>assign =</kbd> <br>
<a href="#st_"><samp>stp.\_.</samp></a> <kbd>compound \_=</kbd> <br>
<a href="#stelem"><samp>stelem.</samp></a> <kbd>assign\[\] =</kbd> <br>
<a href="#stelem_"><samp>stelem.\_.</samp></a> <kbd>compound\[\] \_=</kbd> <br>
<a href="#stelem"><samp>stelemp.</samp></a> <kbd>assign\[\] =</kbd> <br>
<a href="#stelem_"><samp>stelemp.\_.</samp></a> <kbd>compound\[\] \_=</kbd> <br>
<a href="#sub"><samp>sub.</samp></a> <kbd>operator -</kbd> <br>
<a href="#switch"><samp>switch</samp></a> <br>
<a href="#syscall"><samp>syscall</samp></a> <kbd>builtin()</kbd> <br>
<a href="#syscall"><samp>syscallp</samp></a> <kbd>builtin()</kbd> <br>
<a href="#text"><samp>text</samp></a> <br>
<a href="#xor"><samp>xor</samp></a> <kbd>operator \^</kbd> <br>

</td></tr>
</tbody></table>

[top]: <#table-of-opcodes> "return to top"


***

# Opcode Definitions

* [Operators](#operators)
  * [Arithmetic](#arithmetic-operators)
  * [Bitwise](#bitwise-operators)
  * [Boolean](#boolean-operators)
  * [Cast](#cast-operators)
* [Store](#store)
  * [Assign](#assign-store)
  * [Compound](#compound-store)
* [Load](#load)
* [Branching](#branching)
  * [Standard](#standard-branching)
  * [With Case](#branch-with-case)
  * [Selectors](#branch-selectors)
* [General](#other)
* [VN-related](#vn-related)


***
# Operators #
<details open><summary><i>click to hide/show section</i></summary><br>

All float (**.r**) operators accept int values for any/all operands. A cast to float with **conv.r** is not required. As such, float operators are described as accepting **numeric** values. The only instance where the behavior changes between int and float is for [Divide by zero](#divide-by-zero).

All string comparisons <kbd>== != &lt; &lt;= &gt; &gt;=</kbd> are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.


<hr align=left width=80%>

## Arithmetic Operators ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### add.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **add.i**, **add.r**, **add.s** (a + b)

**Add** values. Concatenation is performed for strings.



### sub.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **sub.i**, **sub.r** (a - b)

**Sub**tract values.



### mul.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **mul.i**, **mul.r** (a \* b)

**Mul**tiply the last two operands on the stack, and push the result.

<details><summary><b>mul.</b> examples</summary>

```cil
; (2 * 30) -> 60
ldc.i       2               ; left operand   (2)
ldc.i       30              ; right operand  (30)
mul.i                       ; multiply   (2 * 30) -> 60
```

```cil
; (3.5 * 2) -> 7.0
ldc.r       3.5             ; left operand   (3.5)
ldc.i       2               ; right operand  (2)
mul.r                       ; multiply   (3.5 * 2) -> 7.0
```

</details>


### div.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **div.i**, **div.r** (a / b)

**Div**ide the last two operands on the stack, and push the result.

<details><summary><b>div.</b> examples</summary>

```cil
; (47 / 3) -> 15
ldc.i       47              ; left operand   (47)
ldc.i       3               ; right operand  (3)
div.i                       ; divide     (47 / 3) -> 15 (truncated)
```

```cil
; (10.5 / 2) -> 5.25
ldc.r       10.5            ; left operand   (10.5)
ldc.i       2               ; right operand  (2)
div.r                       ; divide     (10.5 / 2) -> 5.25
```

</details>

#### Divide by zero

Dividing by zero will not crash, but *will* produce extremely unexpected results.

**If the divisor is 0 and an int:** `(dividend * 10000)` *(equivalent of `(dividend / 0.0001)`)*<br>
**If the divisor is 0 and a float:** `(dividend / 0.00001)` *(equivalent of `(dividend * 100000)`)*

<details><summary><b>div</b> by 0 examples</summary>

##### Divide by zero with int divisor

```cil
; (23 / 0) -> 230000
ldc.r       23              ; left operand   (23)
ldc.i       0               ; right operand  (0)
div.r                       ; divide     (23 * 10000) -> 230000
```

```cil
; (5.45 / 0) -> 54500.0
ldc.r       5.45            ; left operand   (5.45)
ldc.i       0               ; right operand  (0)
div.r                       ; divide     (5.45 * 10000) -> 54500.0
```

##### Divide by zero with float divisor

```cil
; (5.45 / 0.0) -> 545000.0
ldc.r       5.45            ; left operand   (5.45)
ldc.r       0.0             ; right operand  (0.0)
div.r                       ; divide     (5.45 / 0.00001) -> 545000.0
```

</details>


### rem[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **rem**, \[ **mod** \] (a % b)

**Rem**ainder of dividing one integer value by another. Will return negative values as normal with negative operands (signed modulus).



### neg.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **neg.i**, **neg.r** (-a)

Arithmetic **neg**ate a numeric value. (- unary operator)


### ~~pos.~~[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **nop.1a8**, **nop.1a9**, ~~\[ pos.i, pos.r \] (+a)~~

Removed opcodes that appear directly after **neg.**. It's theorized that these were the *useless* **pos**itive unary operator to compliment the **neg**ative unary operator.


</details><hr align=left width=80%>

## Bitwise Operators ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### and[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **and** (a &amp; b)

Bitwise **AND** of two values.


### or[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **or** (a \| b)

Bitwise **OR** of two values.


### xor[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **xor** (a \^ b)

Bitwise **XOR** of two values.


### shl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **shl** (a &lt;&lt; b)

**Sh**ift **l**eft.


### shr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **shr** (a &gt;&gt; b)

**Sh**ift **r**ight.


### not[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **not** (~a)

Bitwise **NOT** of a value.


</details><hr align=left width=80%>

## Boolean Operators ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### ceq.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ceq.i**, **ceq.r**, **ceq.s**, **ceq.iarr**, **ceq.rarr**, **ceq.sarr** (a == b)

**C**ompare **eq**uals.


### cne.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cne.i**, **cne.r**, **cne.s**, **cne.iarr**, **cne.rarr**, **cne.sarr** (a != b)

**C**ompare **n**ot **e**qual.


### clt.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **clt.i**, **clt.r**, **clt.s** (a &lt; b)

**C**ompare **l**ower *(less)* **t**han.


### cle.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cle.i**, **cle.r**, **cle.s** (a &lt;= b)

**C**ompare **l**ower *(less)* or **e**qual.


### cgt.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cgt.i**, **cgt.r**, **cgt.s** (a &gt; b)

**C**ompare **g**reater **t**han.


### cge.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cge.i**, **cge.r**, **cge.s** (a &gt;= b)

**C**ompare **g**reater or **e**qual.


### andl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **andl** (a &amp;&amp; b)

**Logical** boolean **and** of two values.


### orl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **orl** (a \|\| b)

**Logical** boolean **or** of two values.


### notl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **notl**, **nop.191**, ~~\[ notl.r \]~~ (!a)

**Logical** boolean **not** of a value.



</details><hr align=left width=80%>

## Cast Operators ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### conv.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **conv.i**, **conv.r** ((type)a)

**Conv**ert a numeric value to an **i**nteger or **r**eal.

Unlike other operators, **conv** **must** be passed a value of the opposite numeric type from the stack. **conv.i** accepts floats and **conv.r** accepts ints.


</details>
</details><hr>

# Store #
<details open><summary><i>click to hide/show section</i></summary>


<hr align=left width=80%>

## Assign Store ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### st.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **st.i**, **st.r**, **st.s**, **st.iarr**, **st.rarr**, **st.sarr** (var = a)<br>
> **stp.i**, **stp.r**, **stp.s**, **stp.iarr**, **stp.rarr**, **stp.sarr** (var = a *&ensp;//and pop*)

**St**ore a value in a  variable.


### stelem.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **stelem.i**, **stelem.r**, **stelem.s** (var\[i\] = a)<br>
> **stelemp.i**, **stelemp.r**, **stelemp.s** (var\[i\] = a *&ensp;//and pop*)

**St**ore an **elem**ent in an array type variable.



</details><hr align=left width=80%>

## Compound Store ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### st.\_.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]
### stelem.\_.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **st.\_.i**, **st.\_.r**, **st.\_.s**, **stp.\_.i**, **stp.\_.r**, **stp.\_.s** (var \_= a)<br>
> **stelem.\_.i**, **stelem.\_.r**, **stelem.\_.s**, **stelemp.\_.i**, **stelemp.\_.r**, **stelemp.\_.s** (var\[i\] \_= a)<br>
> 
> **[add.](#add)**, **[sub.](#sub)**, **[mul.](#mul)**, **[div.](#div)**, **[rem](#rem)**, **[and](#and)**, **[or](#or)**, **[xor](#xor)**, **[shl](#shl)**, **[shr](#shr)**<br>
> *(int-only operators that exclude **.i** should do the same with compound stores)*


> **st.\_.i**, **st.\_.r**, **st.\_.s** (var \_= a)<br>
> **stp.\_.i**, **stp.\_.r**, **stp.\_.s** (var \_= a *&ensp;//and pop*)<br>
> **stelem.\_.i**, **stelem.\_.r**, **stelem.\_.s** (var\[i\] \_= a)<br>
> **stelemp.\_.i**, **stelemp.\_.r**, **stelemp.\_.s** (var\[i\] \_= a *&ensp;//and pop*)


</details>
</details><hr>

# Load #
<details open><summary><i>click to hide/show section</i></summary>


### ldc.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldc.i**, **ldc.r** (literal #, #.f)

**L**oa**d** **c**onsant value (literal)

<details><summary><b>ldc.</b> examples</summary>

```cil
; push int value: 33
ldc.i       33
```

```cil
; push float value: 4.2
ldc.r       4.2
```

</details>


### ldstr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldstr**, \[ **ldc.s** \] (literal "")

**L**oa**d** **str**ing value (literal)

<details><summary><b>ldstr</b> examples</summary>

```cil
; push string value: Hello world
ldstr       "Hello world"
```

</details>


### ld[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ld** (var)

**L**oa**d** a variable.


### ldelem[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldelem** (var\[i\])

**L**oa**d** an **elem**ent from an array type variable.


</details><hr>

# Branching #
<details open><summary><i>click to hide/show section</i></summary>


<hr align=left width=80%>

## Standard Branching ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>

### br[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **br**, \[ **jmp** \]



### brfalse[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **brfalse**, \[ **brnull**, **brzero** \]



### brtrue[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **brtrue**, \[ **brinst** \]



### switch[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **switch** (switch(){case...})

**Switch** statement.


</details><hr align=left width=80%>

## Branch with Case ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>

> **br.case**, **bne.case**, **bge.case**, **bgt.case**, **ble.case**, **blt.case** <br>
> \[ **br.v**, **bne.v**, **bge.v**, **bgt.v**, **ble.v**, **blt.v** \]


### br.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **br.case**, \[ **br.v** \] (switch(a))

**Br**anch with **case** register. These opcodes usually appear in-place of the [**switch**](#switch) opcode when there are non-sequential cases. **br.case** is the initial switch condition, which stores the condition in a variable register. And generally only **bne.case** is used for case statements.


### bne.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bne.case**, \[ **bne.v** \]  (case b:)

**B**ranch if **case** register is **n**ot **e**qual.


### bge.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bge.case**, \[ **bge.v** \] (case &lt; b:)

**B**ranch if **case** register is **g**reater or **e**qual.


### bgt.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bgt.case**, \[ **bgt.v** \] (case &lt;= b:)

**B**ranch if **case** register is **g**reater **t**han.


### ble.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ble.case**, \[ **ble.v** \] (case &gt; b:)

**B**ranch if **case** register is **l**ower *(less)* or **e**qual.


### blt.case[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **blt.case**, \[ **blt.v** \] (case &gt;= b:)

**B**ranch if **case** register is **l**ower *(less)* **t**han.


<details><summary><b>br.case</b> example</summary>

```cil
; switch(...) {
; case <10:
; case 10:
; case 11:
; case 12:
; case >19:
; }
 br.case     @case_lt10
case_lt10:
 ldc.i       10
 bge.case    @case_eq10
case_eq10:
 ldc.i       10
 bne.case    @case_eq11
case_eq11:
 ldc.i       11
 bne.case    @case_eq12
case_eq12:
 ldc.i       12
 bne.case    @case_gt19
case_gt19:
 ldc.i       19
 ble.case    @switch_end
```

</details>

</details><hr align=left width=80%>

## Branch Selectors ##
<details open><summary><sup><i>click to hide/show subsection</i></sup></summary>


### bsel.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.1**, **bsel.2**, **bsel.3**, **bsel.x**, **bsel.4**, **bsel.5**

**B**ranch **sel**ector instructions. These are special-behavior instructions for special syntax blocks like `setskip {}`, *UNK*, and `destructor {}`. Internally these instructions will set **AIP**'s (alternative instruction pointers), but do not actually perform a jump. <sup>\[citation needed\]</sup>

<!--(used for mouse input with **bsel.1-3** and **bsel.x**)-->


### bsel.clr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.clr**

**B**ranch **sel**ector **cl**ea**r**. Clears all assigned **AIP**'s (alternative instruction pointers) from **bsel.#** instructions.


### bsel.jmp.4[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.jmp.4**

**B**ranch **sel**ector **j**u**mp** to AIP **4**. Jump to AIP registered by **bsel.4**. Seems to be an old instruction.


</details>
</details><hr>

# General #
<details open><summary><i>click to hide/show section</i></summary>


### call[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **call**, **callp** (func() with return, func() pop return)

User-defined function **call**. Also used for library functions provided by other `.mjs` scripts.



### syscall[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **syscall**, **syscallp** (sys() with return, sys() pop return)

**Sys**tem function **call**.



### ret[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ret**, \[ **return** \] (return a)

**Ret**urn from function with a value (required).



### alloca[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **alloca** (declarations)

**Alloca**te local variables and assign types.



### argcheck[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **argcheck**, \[ **sigchk** \]

**Check** function **arg**uments for correct types.



### pop[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **pop**

**Pop** top value on the stack.


</details><hr>

# VN-related #
<details open><summary><i>click to hide/show section</i></summary>


### line[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **line** (script line number)

**Line** number. States the current line number in the script. This is used by both the debugger for branching, and by story scripts for marking line numbers as *read*. *(yes it's by line, not by actual number of messages)*

Lines are only used to mark *read* content if the script was compiled with the preprocessor setting: `#use_readflg on`. This changes the second field after the signature in `.mjo` sciprts to that of the last line number.

**Interesting observations:** The **line** opcode may appear multiple times in a row. It seems that `MajiroCompile.exe` will include **line** instructions for every *non-empty* line (including comments). This means lines with opening or closing `{` `}` will appear as their own line, even if nothing else is done. This makes it easier to more-accurately analyze and reproduce some of the original code in a script.


## text[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **text**

Push **text** to the message buffer. This is used to display character names and message text.


### proc[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **proc**

**Proc**ess text in the message buffer. Called after a message has been populated by **text** instruction and is ready to begin *(and then wait for user input)*.


### ctrl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ctrl** (\\a())

**C**on**tr**o**l** sequence. Special escapes for the message buffer. These can change font, color, produce newlines, etc. Their syntax in-script looks like `\o(10, 20)` for escapes with arguments, and `\x` for escapes without.

**Note:** The engine only checks the first character to determine the subcode type, meaning sequences such as `\nFooBarBaz` would still be treated as `\n`.

The internal representation of each issued control sequence is appended to the global text buffer, presumably so their effect can be reproduced in history mode.

- `\c(color, flags)`  
  Internal: `\c0x{color:x8}0x{flags:x8}`  
  Sets the text color and some flags (?) of the current text box.

- `\d(value*)`  
  Internal: `\d{value}`  
  Appends a string representation of the operand to the text buffer.
  Value can be of type int, float or string.

- `\f(width, height, lineSkip, isProportional, fontname$)`  
  Internal: `\f0x{width:x8}0x{height:x8}0x{lineSkip:x8}0x{isProportional:x8}{fontname}`  
  Sets various font parameters.  
  The integer values can be set to -1, which means "keep current value".

- `\g(a1, a2, a3, a4, a5, a6)`  
  Internal: `\g0x{a1:x8}0x{a2:x8}0x{a3:x8}0x{a4:x8}0x{a5:x8}0x{a6:x8}`  
  Takes 6 integer arguments and passes them to callback `d3ca70e5` (`GAIZI_OUT`), removing all with the value -99.

- `\l(x, y)`  
  Internal: `\l0x{x:x8}0x{y:x8}`  
  Overwrites the text cursor position.

- `\n`  
  Internal: `\n`  
  Issues a line break.
  If the text is currently inside of an unbalanced quote, `\n` will resolve to the internal representation `N` instead.  
  Invokes callback `04ae36bd` (`CRLF`).

- `\N`  
  Internal: `\N`  
  Issues a line break and indents the next line.  
  Invokes callback `04ae36bd` (`CRLF`).

- `\o(x, y)`  
  Internal: `\o0x{x:x8}0x{y:x8}`  
  Enters "offset text" mode. This saves the current text parameters and moves the cursor to the specified location. Offset text mode can be reset with `\r`.

- `\p`  
  Internal: `\p`  
  Waits for input. Invokes callback `20ce505d` (`PAUSE`).

- `\P`  
  Internal: `\P`  
  Clears `\z` and sets `\s(-1)`, then invokes callback `7ee67053` (`PAUSE_IN_HISTORY`).

- `\r`  
  Internal: `\r`  
  Resets "offset text" mode. This restores the previous text settings saved by the last `\o` sequence.

- `\s(speed)`  
  Internal: `\s0x{speed:x8}`  
  Sets the current moji speed (whatever that is).

- `\t(time)`  
  Internal: `\t0x{time:x8}`  
  Sets the wait timer to `time` ms in the future, effectively a delay command.

- `\vFclipname`  
  Internal: `\vFclipname`  
  Plays a voice clip with flags F (a single decimal digit, possibly even a boolean value).  
  This control sequence does not accept any parameters, the clip name has to be hard coded into the instruction itself.

- `\w`  
  Internal: `\w`  
  Clears (wipes) the console and invokes callback `93b38a0b` (`CONSOLE_CLS`).  
  This also resets various other settings like `\o` and `\z`.

- `\x(command$)`  
  Internal: `\x{command}`  
  Calls a user defined control code handler, callback `ec771b85` (`X_CONTROL`).

- `\z`  
  Internal: `\z`  
  Probably switches to "immediate" text display mode.  
  Functionally equivalent to syscall `30fa2a29` (`$console_setzerotime()`).

</details>