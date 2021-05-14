# Method: XOR cipher

An [XOR cipher](https://en.wikipedia.org/wiki/XOR_cipher) is a common, basic form of encryption that performs an XOR operation on each byte with another byte from a key.

In the Majiro engine, this encryption method is used by [[Mjo scripts|Format: Mjo script]] when using a file signature with an `X` (which signals encryption). The operation is performed only on the bytecode data, and starts at keyOffset `0`.

## Implementation

This is a [reciprocal cipher](https://en.wikipedia.org/wiki/Symmetric-key_algorithm#Reciprocal_cipher), meaning the same function is used to perform both encryption *and* decryption.

The cipher key is simply the raw bytes (in little-endian) of the [[CRC-32 hash|Method: CRC hash]] lookup table. See [[here|Method: CRC hash#Tables]] for code to generate `Table32`.

When an index is beyond the bounds of the key length, it is wrapped back to the start.

```cs
static byte[] Key32 = Table32.SelectMany(
                BitConverter.GetBytes).ToArray();

public static void Crypt32(byte[] bytes, int keyOffset = 0) {
    for(int i = 0; i < bytes.Length; i++)
        bytes[i] ^= Key32[(keyOffset + i) % Key32.Length];
}
```

### Notes

An interesting aspect of the cipher key is that the first 4 bytes are always `0` (because the first CRC-32 table value is `0`). When encountering encrypted data, the first 4 bytes (and reoccurring every 1024 bytes) will be unencrypted.


***

## See also

* [[Method: CRC hash]]

### External links

* [**Wikipedia:** XOR cipher](https://en.wikipedia.org/wiki/XOR_cipher)
* [**Wikipedia:** Reciprocal cipher](https://en.wikipedia.org/wiki/Symmetric-key_algorithm#Reciprocal_cipher)
* [**Wikipedia:** Cyclic redundancy check](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)