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
<a href="#bgev"><samp>bge.v</samp></a> <br>
<a href="#bgtv"><samp>bgt.v</samp></a> <br>
<a href="#blev"><samp>ble.v</samp></a> <br>
<a href="#bltv"><samp>blt.v</samp></a> <br>
<a href="#bnev"><samp>bne.v</samp></a> <br>
<a href="#br"><samp>br</samp></a> <kbd>goto</kbd> <br>
<a href="#brfalse"><samp>brfalse</samp></a> <kbd>if()</kbd> <br>
<a href="#brtrue"><samp>brtrue</samp></a> <kbd>if(!)</kbd> <br>
<a href="#brv"><samp>br.v</samp></a> <br>
<a href="#bsel"><samp>bsel.1</samp></a> <br>
<a href="#bsel"><samp>bsel.2</samp></a> <br>
<a href="#bsel"><samp>bsel.3</samp></a> <br>
<a href="#bsel"><samp>bsel.4</samp></a> <br>
<a href="#bsel"><samp>bsel.5</samp></a> <br>
<a href="#bselclr"><samp>bsel.clr</samp></a> <br>
<a href="#bsel"><samp>bsel.x</samp></a> <br>
<a href="#bseljmp4"><samp>bsel.jmp.4</samp></a> <br>

</td><td align="left" valign="top">

<a href="#call"><samp>call</samp></a> <br>
<a href="#call"><samp>callp</samp></a> <br>
<a href="#ceq"><samp>ceq.</samp></a> <kbd>operator ==</kbd> <br>
<a href="#cge"><samp>cge.</samp></a> <kbd>operator &gt;=</kbd> <br>
<a href="#cgt"><samp>cgt.</samp></a> <kbd>operator &gt;</kbd> <br>
<a href="#cle"><samp>cle.</samp></a> <kbd>operator &lt;=</kbd> <br>
<a href="#clt"><samp>clt.</samp></a> <kbd>operator &lt;</kbd> <br>
<a href="#cne"><samp>cne.</samp></a> <kbd>operator !=</kbd> <br>
<a href="#conv"><samp>conv.</samp></a> <kbd>type cast</kbd> <br>
<a href="#ctrl"><samp>ctrl</samp></a> <br>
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
<a href="#proc"><samp>proc</samp></a> <br>
<a href="#rem"><samp>rem</samp></a> <kbd>operator %</kbd> <br>
<a href="#ret"><samp>ret</samp></a> <br>
<a href="#shl"><samp>shl</samp></a> <kbd>operator &lt;&lt;</kbd> <br>
<a href="#shr"><samp>shr</samp></a> <kbd>operator &gt;&gt;</kbd> <br>
<a href="#st"><samp>st.</samp></a> <kbd>assign =</kbd> <br>
<a href="#compound-store"><samp>st.\_.</samp></a> <kbd>compound \_=</kbd> <br>
<a href="#st"><samp>stp.</samp></a> <kbd>assign =</kbd> <br>
<a href="#compound-store"><samp>stp.\_.</samp></a> <kbd>compound \_=</kbd> <br>
<a href="#stelem"><samp>stelem.</samp></a> <kbd>assign \[\] =</kbd> <br>
<a href="#compound-store"><samp>stelem.\_.</samp></a> <kbd>compound \[\] \_=</kbd> <br>
<a href="#stelem"><samp>stelemp.</samp></a> <kbd>assign \[\] =</kbd> <br>
<a href="#compound-store"><samp>stelemp.\_.</samp></a> <kbd>compound \[\] \_=</kbd> <br>
<a href="#sub"><samp>sub.</samp></a> <kbd>operator -</kbd> <br>
<a href="#switch"><samp>switch</samp></a> <br>
<a href="#syscall"><samp>syscall</samp></a> <br>
<a href="#syscall"><samp>syscallp</samp></a> <br>
<a href="#text"><samp>text</samp></a> <br>
<a href="#xor"><samp>xor</samp></a> <kbd>operator \^</kbd> <br>

</td></tr>
</tbody></table>

[top]: <#table-of-opcodes> "return to top"


***



# Opcode Definitions

***

# Operators

All float (**.r**) operators accept int values for all operands. A cast to float with **conv.r** is not required. As such, float operators are described as accepting **numeric** values. The only instance where the behavior changes between int and float is for [Divide by zero](#divide-by-zero).

## mul.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **mul.i**, **mul.r** (a \* b)

**Mul**tiply the last two operands on the stack, and push the result.

<details><summary><b>mul.</b> examples</summary>

```
; (2 * 30) -> 60
ldc.i       2               ; left operand   (2)
ldc.i       30              ; right operand  (30)
mul.i                       ; multiply   (2 * 30) -> 60
```

```
; (3.5 * 2) -> 7.0
ldc.r       3.5             ; left operand   (3.5)
ldc.i       2               ; right operand  (2)
mul.r                       ; multiply   (3.5 * 2) -> 7.0
```

</details>


## div.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **div.i**, **div.r** (a / b)

**Div**ide the last two operands on the stack, and push the result.

<details><summary><b>div.</b> examples</summary>

```
; (47 / 3) -> 15
ldc.i       47              ; left operand   (47)
ldc.i       3               ; right operand  (3)
div.i                       ; divide     (47 / 3) -> 15 (truncated)
```

```
; (10.5 / 2) -> 5.25
ldc.r       10.5            ; left operand   (10.5)
ldc.i       2               ; right operand  (2)
div.r                       ; divide     (10.5 / 2) -> 5.25
```

</details>

### Divide by zero

Dividing by zero will not crash, but *will* produce extremely unexpected results.

**If the divisor is 0 and an int:** `(dividend * 10000)` *(equivalent of `(dividend / 0.0001)`)*<br>
**If the divisor is 0 and a float:** `(dividend / 0.00001)` *(equivalent of `(dividend * 100000)`)*

<details><summary><b>div</b> by 0 examples</summary>

#### Divide by zero with int divisor

```
; (23 / 0) -> 230000
ldc.r       23              ; left operand   (23)
ldc.i       0               ; right operand  (0)
div.r                       ; divide     (23 * 10000) -> 230000
```

```
; (5.45 / 0) -> 54500.0
ldc.r       5.45            ; left operand   (5.45)
ldc.i       0               ; right operand  (0)
div.r                       ; divide     (5.45 * 10000) -> 54500.0
```

#### Divide by zero with float divisor

```
; (5.45 / 0.0) -> 545000.0
ldc.r       5.45            ; left operand   (5.45)
ldc.r       0.0             ; right operand  (0.0)
div.r                       ; divide     (5.45 / 0.00001) -> 545000.0
```

</details>


## rem[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **rem** (a % b)

**Rem**ainder of dividing one integer value by another.



## add.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **add.i**, **add.r**, **add.s** (a + b)



## sub.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **sub.i**, **sub.r** (a - b)



## shr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **shl** (a &gt;&gt; b)



## shl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **shl** (a &lt;&lt; b)



## cle.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cle.i**, **cle.r**, **cle.s** (a &lt;= b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## clt.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **clt.i**, **clt.r**, **clt.s** (a &lt; b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## cge.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cge.i**, **cge.r**, **cge.s** (a &gt;= b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## cgt.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cgt.i**, **cgt.r**, **cgt.s** (a &gt; b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## ceq.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ceq.i**, **ceq.r**, **ceq.s**, **ceq.iarr**, **ceq.rarr**, **ceq.sarr** (a == b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## cne.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **cne.i**, **cne.r**, **cne.s**, **cne.iarr**, **cne.rarr**, **cne.sarr** (a != b)

String comparisons are **case-insensitive**. Use syscall **$5c823701** `$strcmp(_a$, _b$)` for case-sensitive comparisons.



## xor[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **xor** (a \^ b)



## andl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **andl** (a &amp;&amp; b)



## orl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **orl** (a \|\| b)



## and[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **and** (a &amp; b)



## or[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **or** (a \| b)



## notl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **notl**, **nop.191**, \[~~notl.r~~\] (!a)



## not[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **not** (~a)



## neg.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **neg.i**, **neg.r** (-a)

**Neg**ate a numeric value. (- unary operator


## ~~pos.~~[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **nop.1a8**, **nop.1a9**, \[~~pos.i, pos.r~~\] (+a)~~


## conv.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **conv.i**, **conv.r** ((type)a)

**Conv**ert a numeric value to an **i**nteger or **r**eal.


***


# Store

## st.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **st.i**, **st.r**, **st.s**, **st.iarr**, **st.rarr**, **st.sarr** (var = a)<br>
> **stp.i**, **stp.r**, **stp.s**, **stp.iarr**, **stp.rarr**, **stp.sarr** (var = a *&ensp;//and pop*)


## stelem.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **stelem.i**, **stelem.r**, **stelem.s** (var\[\] = a)<br>
> **stelemp.i**, **stelemp.r**, **stelemp.s** (var\[\] = a *&ensp;//and pop*)



## Compound Store[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **st.\_.i**, **st.\_.r**, **st.\_.s**, **stp.\_.i**, **stp.\_.r**, **stp.\_.s** (var \_= a)<br>
> **stelem.\_.i**, **stelem.\_.r**, **stelem.\_.s**, **stelemp.\_.i**, **stelemp.\_.r**, **stelemp.\_.s** (var\[\] \_= a)<br>
> 
> **[add.](#add)**, **[sub.](#sub)**, **[mul.](#mul)**, **[div.](#div)**, **[rem](#rem)**, **[and](#and)**, **[or](#or)**, **[xor](#xor)**, **[shl](#shl)**, **[shr](#shr)**<br>
> *(int-only operators that exclude **.i** should do the same with compound stores)*


> **st.\_.i**, **st.\_.r**, **st.\_.s** (var \_= a)<br>
> **stp.\_.i**, **stp.\_.r**, **stp.\_.s** (var \_= a *&ensp;//and pop*)<br>
> **stelem.\_.i**, **stelem.\_.r**, **stelem.\_.s** (var\[\] \_= a)<br>
> **stelemp.\_.i**, **stelemp.\_.r**, **stelemp.\_.s** (var\[\] \_= a *&ensp;//and pop*)



***


# Load

## ldc.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldc.i**, **ldc.r** (literal #, #.f)

**L**oa**d** **c**onsant value (literal)

<details><summary><b>ldc.</b> examples</summary>

```
; push int value: 33
ldc.i       33
```

```
; push float value: 4.2
ldc.r       4.2
```

</details>


## ldstr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldstr** (literal "")

**L**oa**d** **str**ing value (literal)

<details><summary><b>ldstr</b> examples</summary>

```
; push string value: Hello world
ldstr       "Hello world"
```

</details>


## ld[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ld**


## ldelem[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ldelem**


***


# Branching

## br[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **br**, \[ **jmp** \]



## brfalse[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **brfalse**, \[ **brnull**, **brzero** \]



## brtrue[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **brtrue**, \[ **brinst** \]



## br.v[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **br.v**, **bne.v**, **bge.v**, **bgt.v*, **ble.v**, **blt.v**



## bsel.[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.1**, **bsel.2**, **bsel.3**, **bsel.x**, **bsel.4**, **bsel.5**



### bsel.clr[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.clr**



### bsel.jmp.4[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **bsel.jmp.4**



## switch[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **switch** (switch(){case...})



***


# Other

## call[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **call**, **callp** (func() with return, func() pop return)

User-defined function **call**. Also used for library functions provided by other `.mjs` scripts.



## syscall[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **syscall**, **syscallp** (sys() with return, sys() pop return)

**Sys**tem function **call**.



## ret[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ret** (return a)

**Ret**urn from function with a value (required).



## alloca[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **alloca** (declarations)

**Alloca**te local variables and assign types.



## argcheck[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]
<sup>(sigchk)</sup>

> **argcheck**, \[ **sigchk** \]

**Check** function **arg**uments for correct types.



## pop[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **pop**

**Pop** top value on the stack.



***


# VN-related

## line[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **line** (script line number)



## text[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **text**



## proc[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **proc**


## ctrl[<sup><sub>&nbsp;^&nbsp;</sub></sup>][top]

> **ctrl** (\\a())


