### Ahoy!
This page may be quite a technical dive in some maths, cryptography and software RE. If you don't feel so adventurous i wrote the TL;DR up here so you can catch up fast with the rest of the wiki :)

### TL;DR
FUSE server uses three kinds of "security" layers:
1. What I call FB64. Its specific base64 for the FUSE server. It has `@` as 0 and starts counting at `A`. It reads just like a number so `@@@@@A` is still 1
2. VL64. Its a signed, text transform into numbers and back. Has `H` as 0 and starts counting there (`I` is 1, `J` is 2) . Has a special way to tell if the number is signed. It is used for booleans, too.
3. A text translation. It is used to encrypt the messages to the server when encryption is on. [WIP]

## The FUSE Base64
### Encoding
The main operation on encoding FUSE B64 is the following one:

```
k = (l - i + 1) * 6
c = 64 + ((n >> k) & 63)
```

Where `l` represents the length in bytes of the result, `i` each byte to calculate, `n` the source and `c` the cipher. The cipher is represented as a UTF8 char. Enconding of n = 0 would be then:
1. length = 1, i = 0 => (1 - 1) * 6 = 0 = k
2. Shift n (0) an amount of k (0) times to the rigth. (0)
3. Mask the 0 with 63. (0)
4. Add 64 to 0. 64 => `@`

And that's correct! 0 is `@` in FB64. For completeness sake I'll demonstrate with n = 10, l = 2 now:
1. length = 2, i = 0 => (2 - 1) * 6 = 6 = k
2. Shift n (10) k (6) times right: 0
3. Mask the 0 with 63. (0)
4. Add 64 to 0. 64 => `@`
5. length = 2, i = 1 => (2 - 2) * 6 = 0 = k
6. Shift n (10) k (0) times rigth: 10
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
        c = 64 + ((number >> k) & 63)
        append c as utf8 to result
    return result
```

### Decoding
WIP
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 