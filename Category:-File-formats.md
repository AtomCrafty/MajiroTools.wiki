# Category: File formats

Pages marked with **✓** next to them have had the known extent of their file structure fully documented.


## Majiro formats

<!--  **✓** -->

|Wiki Page|Extensions|Description|
|:--------|:---------|:----------|
|[[Arc archive\|Format: Arc archive]]|`.arc`|Archives for all Majiro files of a specific kind|
|[[Rct image\|Format: Rct image]]|`.rct`|Images with 24-bit RGB color|
|[[Rc8 image\|Format: Rc8 image]]|`.rc8`|Images with 8-bit indexed color<br>(often used as `.rct` alpha channel)|
|[[Mjo script\|Format: Mjo script]]|`.mjo`|Bytecode scripts for scenarios and library functions|


## Encryption and compression

|Wiki Page|Description|
|:--------|:----------|
|[[CRC hash\|Method: CRC hash]]|32-bit and 64-bit name hashes used for faster lookup|
|[[XOR cipher\|Method: XOR cipher]]|Encryption by XOR'ing bytes with a key|


## Data types

These are the data types present when explaining file specifications.

|Type     |Primitive|
|--------:|:--------|
|`byte`   |1-byte unsigned integer|
|`uint16` |2-byte unsigned integer|
|`uint32` |4-byte unsigned integer|
|`uint64` |8-byte unsigned integer|
|`sbyte`  |1-byte signed integer|
|`int16`  |2-byte signed integer|
|`int32`  |4-byte signed integer|
|`int64`  |8-byte signed integer|
|`bool`   |1-byte boolean (always `0` or `1`)|
|`bool32` |4-byte boolean (always `0` or `1`)|
|`float32`|4-byte single-precision floating point|

|Type       |Data|
|----------:|:---|
|`byte[n]`  |Array of `n` bytes|
|`char[n]`  |Fixed-length string of `n` **bytes**|
|*`cstring`*|Null-terminated string|


### Notes

* **Primitive** types are read in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte order.<!--format.-->
* **String** data types are read in [Shift JIS (Codepage 932)](https://en.wikipedia.org/wiki/Code_page_932_%28Microsoft_Windows%29) text encoding.
* The `char[n]` data type uses null characters as padding.
* Italicezed types are **not** fixed in length, and their size must be determined while reading the file.

***

## See also

### External links

* [**Wikipedia:** Endianness](https://en.wikipedia.org/wiki/Endianness#Little-endian)
* [**Wikipedia:** Shift JIS](https://en.m.wikipedia.org/wiki/Shift_JIS)
* [**Wikipedia:** Code page 932 (Microsoft Windows)](https://en.wikipedia.org/wiki/Code_page_932_%28Microsoft_Windows%29)
* [**Wikipedia:** Null-terminated string](https://en.wikipedia.org/wiki/Null-terminated_string)
* [**Wikipedia:** Cyclic redundancy check](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)
* [**Wikipedia:** XOR cipher](https://en.wikipedia.org/wiki/XOR_cipher)