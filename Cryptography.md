### Ahoy!
This page may be quite a technical dive in some maths, cryptography and software RE. If you don't feel so adventurous i wrote the TL;DR up here so you can catch up fast with the rest of the wiki :)

### TL;DR
FUSE server uses three kinds of "security" layers:
1. What I call FB64. Its specific base64 for the FUSE server. It has `@` as 0 and starts counting at `A`. It reads just like a number so `@@@@@A` is still 1
2. VL64. Its a signed, text transform into numbers and back. Has `H` as 0 and starts counting there (`I` is 1, `J` is 2) . Has a special way to tell if the number is signed. It is used for booleans, too.
3. A text translation. It is used to encrypt the messages to the server when encryption is on. [WIP]

**Links of interest**

- [UTF-8 Table](https://www.utf8-chartable.de/unicode-utf8-table.pl?utf8=dec)

## The FUSE Base64
### Encoding
The encoding operation for FUSE B64 is the following one:

```
k = (l - (i + 1)) * 6
c = 64 + ((n >> k) & 63)
```

Where `l` represents the length in bytes of the result, `i` each byte to calculate, `n` the source and `c` the cipher. The cipher is represented as a UTF8 char. Enconding of n = 0 would be then:
1. length = 1, i = 0 => (1 - 1) * 6 = 0 = k
2. Shift n (0) an amount of k (0) times to the right. (0)
3. Mask the 0 with 63. (0)
4. Add 64 to 0. 64 => `@`

And that's correct! 0 is `@` in FB64. For completeness sake I'll demonstrate with n = 10, l = 2 now:
1. length = 2, i = 0 => (2 - 1) * 6 = 6 = k
2. Shift n (10) k (6) times right: 0
3. Mask the 0 with 63. (0)
4. Add 64 to 0. 64 => `@`
5. length = 2, i = 1 => (2 - 2) * 6 = 0 = k
6. Shift n (10) k (0) times right: 10
7. Mask the 10 with 63: 10
8. Add 64 to 10. 74 => `J`
9. Append results in step 4 and 8: `@J`

In this case we asked for a 2 byte result and got `@J` => (0)(10) as a result, the left `@` tells us a single byte would have sufficed in this case for just `J` as a result.
The pseudocode for the encoding then, would be:

```
Encode FUSE B64 (integer n, integer l):
    string result
    for i = 0, i < l, i = i + 1:
        k = (l - (i + 1)) * 6
        c = 64 + ((n >> k) & 63)
        append c as utf8 to result
    return result
```

### Decoding
The decoding operation for FUSE B64 is the following one:

```
x = c - 64
n = x * 64^m
```
Where `c` is a cyphered byte and `m` its position in the order of magnitude (0 for units, 1 for tens, 2 for cents...).The cipher is represented as a UTF8 char. Decoding of c = 'A',  m = 0 would be then:
1. x = 65 - 64 = 1
2. n = 1 * 64^0 = 1 * 1 = 1

And that's correct. `A` represents 1 in FB64. But what if that very same A was the second char in the string as in `A@`? Then we run the equation again, this time with c = 'A', m = 1:
1. x = 65 - 64 = 1
2. n = 1 * 64^1 = 1 * 64 = 64

And that's also correct. It also makes sense because it is a base 64 domain, so the "10", the `A@` is actually the base of the domain: 64.

Now it gets a little dark; the Macromedia director engine was specifically built on Apple computers using [RISC PowerPC](https://en.wikipedia.org/wiki/PowerPC) processors (from 1994 until 2006) the Macromedia director files speak instructions as the RISC processors did: big-endian. All Intel processors and humans use the little-endian as a way to write a number (Example: 123 has its rightmost glyph representing the lowest quantity). 

For us this means a reversal of the cyphered data if we plan to increment over the `m` parameter. Then there is two ways to implement this pseudocode:
1. Reverse the list, increment m:

```
Decode FUSE B64 (string ctext):
    string rev = reverse(ctext)
    integer result = 0
    for m = 0, m < length(rev), m = m + 1:
        x = integer(rev[m]) - 64
        result = result + x * 64^m
    return result
```
2. Decrement m, resolve index:

```
Decode FUSE B64 (string ctext):
    integer result = 0
    for m = length(ctext), m >= 0, m = m - 1:
        integer i = length(ctext) - m 
        x = integer(ctext[i]) - 64
        result = result + x * 64^m
    return result
```