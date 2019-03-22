## Ahoy!
This page may be quite a technical dive in some maths, cryptography and software RE. If you don't feel so adventurous i wrote the TL'DR up here so you can catch up with the rest of the wiki :)

FUSE server uses three kids of "security" layers:
1. What I call FLB64. Its just like base64 but it has `@` as 0 and starts counting at `A` it reads just like a number so `@@@@@A` is still 1
2. VL64. Its a signed, text transform into numbers and back. Has `H` as 0 and starts counting there (`I` is 1, `J` is 2) . Has a special way to tell if the number is signed. It is used for booleans, too.
3. Some kind of text substitution or translation. It is used to encrypt the messages when encryption is on and uses a secret random key per access to salt the encryption. The research here is WIP

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 