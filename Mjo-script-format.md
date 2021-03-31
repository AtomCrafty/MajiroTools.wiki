# Mjo script format

Compiled Majiro scenario scripts (and other UI scripts like the console) use the `.mjo` extension. The extension most often seen for text source scripts is `.mjs` and `.txt`.

# File structure

|Data Type|Value|Description|
|--------:|:----|:----------|
|`char[16]`|"MajiroObj_1.000"|File Signature (`_` : X = encrypted, V = decrypted)|
|`uint32`|MainOffset|Bytecode offset to **$main** function|
|`uint32`|Unknown| |
|`uint32`|FunctionCount|Number of functions in following table|
|*[[Function\|Mjo script format#Function structure]]\[Count\]*|Functions|Function name hashes and their bytecode offsets|
|`uint32`|BytecodeSize|Size of following bytecode data.|
|*byte\[Size\]*|Bytecode|Bytecode instructions (encryption starts here)|

### Function structure

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint32` |Hash |Hash of original function name|
|`uint32` |Offset|Bytecode offset to function start|

## Bytecode structure

The bytecode is a continuous set of [[instructions|List of Majiro IL instructions]], each with variable length depending on the opcode.


### Opcode structure

|Data Type|Value|Description|
|--------:|:----|:----------|
|`uint16` |Opcode|Opcode ID that determines how the instruction is read|
|...      |*Operands*|All remaining data depends on the opcode. An opcode can have 0 bytes of operands|