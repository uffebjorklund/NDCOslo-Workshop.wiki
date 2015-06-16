Add two new methods on the `Monitor` controller.
* EnableIrTemp
* DisableIrTemp

Both should take a `guid` (connectionId) as parameter.
These methods should then send a message to the `Sensor` client that has a matching `connectionId` and pass the corresponding topic (enableIrTemp/disbaleIrTemp)  

[next](https://github.com/uffebjorklund/NDCOslo-Workshop/wiki/Sensor-confirm-change)