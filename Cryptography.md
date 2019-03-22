### Ahoy!
This page may be quite a technical dive in some maths, cryptography and software RE. If you don't feel so adventurous i wrote the TL;DR up here so you can catch up fast with the rest of the wiki :)

### TL;DR
FUSE server uses three kinds of "security" layers:
1. What I call FB64. Its specific base64 for the FUSE server. It has `@` as 0 and starts counting at `A`. It reads just like a number so `@@@@@A` is still 1
2. VL64. Its a signed, text transform into numbers and back. Has `H` as 0 and starts counting there (`I` is 1, `J` is 2) . Has a special way to tell if the number is signed. It is used for booleans, too.
3. A text translation. It is used to encrypt the messages to the server when encryption is on. [WIP]

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 