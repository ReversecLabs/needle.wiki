# Description

NeedleAgent is an open source iOS app supplementary to [needle](https://github.com/mwrlabs/needle), the iOS security testing framework. It allows needle to programmatically perform tasks natively on the device eliminating the need for third party tools. The agent plays the role of a server and listens for TCP connections so can be connected to by needle or any other TCP client over wifi/ethernet or over USB with usbmuxd.

Like needle, the agent is designed to be easily extensible: the agent has certain messages (opcodes) that it will respond to.
Adding an opcode to the agent only requires one method to be written.



# Architecture

The architecture of the agent is based on a client-server model. 

The agent acts as a server which waits for messages (called _"opcodes"_) from clients. 

The Agent has several opcodes it responds to, with each opcode corresponding to a method implemented within the agent. An opcode consists of the name of the method and 0 or more arguments, delimited by spaces. Opcodes must be terminated by a CRLF (`\r\n`) and this must be managed by the client (for example `SUM 1 2\r\n`).
 
The response from the agent varies depending on the command that is run but there will always be at least one message sent back that ends with a CRLF. Assume that only one CRLF terminated message will be sent back unless otherwise specified in the opcode documentation.

When a client connects to the agent, a socket object is created to handle the connection and to deal with sending and receiving messages. All messages received are sent to the command handler: this is where parsing of opcodes and arguments happens, as well as delegation to the helper classes to get the response messages.






# Building from source

Xcode and an apple developer account (the free one) are required to build the agent. [cocoa pods](https://cocoapods.org) are also needed to install the project dependencies.


#### Get a copy of the Agent
`$ git clone https://github.com/mwrlabs/needle-agent.git`


#### Install Dependencies

```
$ cd needleAgent
$ pod install
```

#### Build the Agent

Open `needleAgent.xcworkspace` with Xcode.

* Add the developer account to Xcode by going to `Xcode -> preferences`, then enter the account details by pressing the `+` on the left hand side of the account tab
* Click on the `needleAgent` project file, then select the developer account from earlier in the team dropdown in the general tab
* Plug the device in and it should appear at the top left of Xcode. Press play to run the agent.



