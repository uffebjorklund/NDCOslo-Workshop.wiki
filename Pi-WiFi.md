The WiFi should already be configured for your Raspberry Pi, but if not you can connect to the workshop WLAN this way.

#### Find WiFi adapter & connect
    
    //To see the name of the adapter (probably wlan0)
    iwconfig
    
    //Enable wlan0 if not on already
    ifconfig wlan0 up

    //Connect to the WiFi. [name] is TeamXSockets and the key is not needed
    iwconfig wlan0 essid [name]
    //Note: If the router has a password the commands should look like below
    iwconfig wlan0 essid [name] key s:[password]
    