Encodes a single character to its UTF-8 representation.
## Description:
- Converts a Unicode code point from UTF-16 to its UTF-8 equivalent. The conversion process depends on the range of the code point.
- The Unicode code point needs to be between 0 (`U+0000`) and 65535 (`U+FFFF`). Any number which is outside this range will cause the script to throw a runtime error.

## Parameters:
- None. The function operates on the string it is called on (`self`), where each character must represent a single code point between `U+0000` and `U+FFFF`.

## Returns:
- `string` The UTF-8 encoded hexadecimal representation of the Unicode code point. If the code point is outside the valid Unicode range, returns `null`.

## Example:
*For a character within U+0000 to U+007F:*
```lua 
print "$".encodeUtf8
```
prints `0x24`

---
*For a character within U+0080 to U+07FF: *
```lua
print "£".encodeUtf8
```
prints `0xC20xA3`

---
*For a character within U+0800 to U+FFFF:*
```lua
print "€".encodeUtf8
```
prints `0xE20x820xAC`

---
*For a character within U+10000 to U+10FFFF:*

> [!WARNING]
> !!! Throws Runtime error in script !!!

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

```lua
print "😀".encodeUtf8
```
prints `0xF00x9F0x980x80`