When the nodejs client (on the raspberry pi) has received a disable/enable message it should send back confirmation to the `sensor` controller. 

Implement 2 methods:
* IrTempEnabled
* IrTempDisabled

None of the methods will take a parameter, but they will notify all client on the `monitor` controller about the change and pass the `connectionId` with the topic irtempdisabled/irtempenabled  

[next](https://github.com/uffebjorklund/NDCOslo-Workshop/wiki/Putty-custom-protocol)