# Format: Rokucho T (Rct) image


# File structure

|Type      |Value|Description|
|---------:|:----|:----------|
|`char[8]` |"六丁TC00" (`\x98\x5a\x92\x9a` `TC00`)<br>"六丁TS00" (`\x98\x5a\x92\x9a` `TS00`)<br>"六丁TC01" (`\x98\x5a\x92\x9a` `TC01`)<br>"六丁TS01" (`\x98\x5a\x92\x9a` `TS01`)|File Signature and Version<br>`C` = decrypted<br>`S` = encrypted|
|`uint32`  |Width|Image width in pixels|
|`uint32`  |Height|Image height in pixels|
|`uint32`  |DataSize|Size of image data buffer|

## Version V00

|Type      |Value|Description|
|---------:|:----|:----------|
|*`byte`\[Size\]*|DataBuffer|Image data buffer|

## Version V01

|Type      |Value|Description|
|---------:|:----|:----------|
|`uint16`  |BasenameLengh|Size of Base name string|
|*`char`\[Lengh\]*|Basename|Filename of base layer this image is overlaid on top of|
|*`byte`\[Size\]*|DataBuffer|Image data buffer|

<!--
## Basename (V01)

|Type      |Value|Description|
|---------:|:----|:----------|
|`uint16`  |BasenameLengh|Size of Base name string|
|*`char`\[Lengh\]*|Basename|File name of base layer this image is overlaid on top of|
|*`byte`\[Size\]*|DataBuffer|Image data buffer|
-->

## Shift table


## Image data buffer

See [[here|Method: XOR cipher#Rct image key]] for information on image data encryption.

## Encoding



***

## See also

* [[Format: Rc8 image]]
* [[Method: XOR cipher]]