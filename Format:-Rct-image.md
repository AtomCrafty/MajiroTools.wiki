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

```cs
static sbyte[] Rc8ShiftTable = {
    -16, -32, -48, -64,
    49, 33, 17, 1, -15, -31, -47,
    34, 18, 2, -14, -30,
};

static sbyte[] RctShiftTable = {
    -16, -32, -48, -64, -80, -96,
    49, 33, 17, 1, -15, -31, -47,
    50, 34, 18, 2, -14, -30, -46,
    51, 35, 19, 3, -13, -29, -45,
    36, 20, 4, -12, -28
};

static int CalculateShift(int width, sbyte shift) {
    int shiftRow = (shift & 0xf);
    return (shift >> 4) - (shiftRow * width);
}

static int[] InitShiftTable(int width, sbyte[] baseTable) {
    return baseTable.Select(s => CalculateShift(width, s))
                    .ToArray();
}
```


## Image data buffer

See [[here|Method: XOR cipher#Rct image key]] for information on image data encryption.

## Encoding

### Run-length command


<table><thead>
<tr><th></th><th colspan="3">Command (<samp>byte</samp>)</th><th>Extra (<samp>uint16</samp>)</th></tr>
</thead><tbody>
<tr><th>Read</th><td><code>0</code></td><td colspan="2" align="right"><code>nnnnnnn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>

<tr><th>Copy8</th><td><code>1</code></td><td><code>ssss</code></td><td align="right"><code>nnn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>

<tr><th>CopyT</th><td><code>1</code></td><td><code>sssss</code></td><td align="right"><code>nn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>

<tr><th></th><th>Flg</th><th>Shift</th><th>Num</th><th>Extra num</th></tr>
</tbody></table>

<!--

<table><thead>
<tr><th></th><th colspan="3">Command (<samp>byte</samp>)</th><th>Extra (<samp>uint16</samp>)</th></tr>
</thead><tbody>
<tr><th>Read</th><td><code>0</code></td><td colspan="2" align="right"><code>nnnnnnn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>

<tr><th>Copy</th><td><code>1</code></td><td><code>sssss</code></td><td align="right"><code>nn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>

<tr><th>Copy</th><td><code>1</code></td><td><code>ssss</code></td><td align="right"><code>nnn</code></td><td><code>eeeeeeee&nbsp;eeeeeeee</code></td></tr>
</tbody></table>

<table><thead>
<tr><th>Mode</th><th colspan="3">Bits</th><th>Extra size</th></tr>
</thead><tbody>
<tr><th>Read</th><td><code>0</code></td><td><code>nnn nnnn</code></td><td><code>eeeeeeee</code> <code>eeeeeeee</code></td></tr>
</tbody></table>


  <tr>
    <td>One</td>
    <td>Two</td>
  </tr>
  <tr>
    <td colspan="2">Three</td>
  </tr>
</table>

| |Mode|

|**Read**|`0`|
|**Copy**|`1`|


```cs
## READ: <0  nnnnnnn> [eeeeeeeeeeeeeeee]
                #         |  \_____|   |
                #  read flg        |---extra (if num == 0x7f)
                # read count: 1 + (num (0-0x7f) + [extra (0-0xffff)])
                ###############################################################
                n = cmd
                if n == 0x7f:  # add extra count?
                    n += unpack('<H', reader.read(2))[0]
                n += 1  # read count is always a minimum of 1

                assert(n <= left)  # bounds check: dst data
                buffer[pos:pos+n] = reader.read(n)

            else:##############################################################
                ## COPY: <1 ssss nnn> [eeeeeeeeeeeeeeee]
                #         | \__| \_|   |
                #  copy flg    |   |---extra (if num == 0x7)
                #    shift index   |
                # copy count: 3 + (num (0-0x7) + [extra (0-0xffff)])
                ###############################################################
                n = cmd & 0x7
                if n == 0x7:  # add extra count?
                    n += unpack('<H', reader.read(2))[0]
                n += 3  # copy count is always a minimum of 3

                # shift determines where data is copied from (always negative)
                s = shift_tbl[(cmd>>3) & 0xf]


```
-->

***

## See also

* [[Format: Rc8 image]]
* [[Method: XOR cipher]]