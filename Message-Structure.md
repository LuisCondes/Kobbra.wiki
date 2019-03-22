A Shockwave client with a FUSE server uses a series of FUSE command and info calls over a TCP/IP socket. Each project has a list of assigned command id's to work with and both client and server knew them. 

When some client make a request with an specific ID, the server generates a response with another specific ID the client undestood as the appropiate answer for the question. Each request is blocking, so if a response to the client is made with an unmatching command ID, the client most likely will ignore it and it will be waiting until the proper message is sent.

Theres two kinds of messages:
* Atomic commands: It mostly declares confirmations or denials. Think of this as a 'hello', an 'operation successful' or 'go away punk!' after some kind of request. In very few occasions these commands are used as a reverse request to the client.
* Info commands: They convey information. Usually data. They can consist of just one variable or can contain a data set. More info on data sets later. In most occasions, the client needs data from the server and is served this way.

### Structure of messages
The messages are byte based over TCP/IP and encoded in UTF-8 (not ascii, contrary to popular belief). If you wish to fully understand this part, please head to [Cryptography](https://github.com/LuisCondes/Kobbra/wiki/Cryptography#tldr) first, as it will help reading the examples provided.

**Sample atomic request**

`@@BCN`

Each message is prepended by a three byte length register encrypted in FB64 (refer to [Cryptography](https://github.com/LuisCondes/Kobbra/wiki/Cryptography#tldr)). In this case this is an atomic request so it has two bytes with the command id `CN` also encrypted in FB64.

**Sample mono string request**

`@@K@j@FasdasdH`

Decomposition:

Packet length: `@@K`

Command Id: `@j`

String: `@Fasdasd` 

In this case a single string was provided. This message has len `@@K` and the command id is `@j`. After knowing the ID, you can refer to the command spec to understand what format is this message in. In this case, there is a text field. The message includes then the length of the string encrypted in FB64: `@F` or literally 6. The final H (a VL64 0) is discarded. Careful with the encoding now. If the string had something like this: `ásdásd` both 'á' gliphs would take two bytes in UTF-8 instead of one byte in 'a' but the string length would still read as `@F` because there are still 6 chars there and the chars vs byte count would not match. A conversion from byte to UTF-8 is mandatory before parsing string messages.

_Note: Messages fly clear from/to the server due to limitations in shockwave. You can activate a sort of text crypto to shadow the channel. Not very secure these days, i warn you._

**Sample atomic response**

`DU\0x01`

Without length header, starting with a FB64 encrypted command id and ended with a byte with a value of 1. The value of 1 ends the message, gives turn to client to speak.

**Sample mono string response**

`@aLogin incorrect\0x01`

With the command id `@a`, ended with the 1 byte. Contains the string without length, it is assumed by the length of the buffer minus the header and the end of message (3 bytes). Some string fields require termination with a byte of value 2. 

### Data sets
Ok now it gets tricky. There are commands with a data set. A data set is a dictionary of sorts. The dictionary has keyvalue pairs where the keys are numeric but the values can be numeric, boolean or string.

**Sample DataSet Response**

`DAQBIIJHKHPAHQA\0x02RAHSAIPB\0x02QBH\0x01`

Ok ok, i'll split it up a bit:

`DA QB II JH KH PAH QA\0x02 RAH SAI PB\0x02 QBH \0x01`

The command id is `DA` but then a myriad of things come behind. The first to come is a VL64 (refer to [Cryptography](https://github.com/LuisCondes/Kobbra/wiki/Cryptography#tldr)) encrypted specifing the amount of key/value pairs. QB in VL64 is 9 so 9 are the fields comming:
* `II` is the first value pair. Has a VL64 ID of I: 1. It is a bool with a value of VL64 I: 1: True.
* `JH` is the second value pair. Has a VL64 ID of J: 2. Its also a bool with a value of VL64 H: 0: False.
* `KH` is the third value pair, also bool: 3, False.
* `PAH` also bool: `PA` in VL64 is ID 4, and is False.
* `QA\0x02` is the first string key value with ID 5 and an empty string. 
... 