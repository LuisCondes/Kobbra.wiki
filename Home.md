### Welcome to the Kobbra wiki! 
In here I'll try to put up as much as I can gather of information about the V14-V26 FUSE Light so this wiki can serve as support for more complex or comprehensive projects.

## Introduction
First I would like to introduce you to the finnish company Sulake founded in Helsinki, Finland at 2000. They did mess with something like an open source java aimed at web content and rivalizing Macromedia's Shockwave. The main difference being FUSE Light worked in all operating systems while shockwave did only work in MacOS and Windows. 

Macromedia shockwave won the plugin popularity fight and even Sulake integrated shockwave in their own projects: with a twist. What they did is to translate shockwave function calls into FUSE Light calls and their projects still worked with FUSE Light clients but also Shockwave clients with the fuse translator. Clever points for them.

Eventually they abandoned the FUSE Light protocol on the server, but the clients still talked in FUSE Light until Shockwave was finally ditched for Flash and HTML5 in newer versions of their products.

## The FUSE Light "protocol"
So, what a legacy Shockwave client with a FUSE Light translation layer uses its not really a protocol, but a series of FUSE Light command and info calls over a TCP/IP socket. Each project has a list of assigned command id's to work with and both client and server knew them. 

When some client make a request with an specific ID, the server generates a response with another specific ID the client undestood as the appropiate answer for the question. Each request is blocking, so if a response to the client is made with an unmatching command ID, the client most likely will ignore it and it will be waiting until the proper message is sent.

Theres two kinds of messages:
* Atomic commands: It mostly declares confirmations or denials. Think of this as a 'hello', an 'operation successful' or 'go away punk!' after some kind of request. In very few occasions these commands are used as a reverse request to the client.
* Info commands: They convey information. Usually data. They can consist of just one variable or can contain a data set. More info on data sets later. In most occasions, the client needs data from the server and is served this way.


