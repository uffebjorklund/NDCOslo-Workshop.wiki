The WiFi should already be configured for your Raspberry Pi, but if not you can connect to the workshop WLAN this way.

#### Find WiFi adapter & connect
    
    //scan for networks
    iwlist wlan0 scan
    
    //Edit the wpa_supplicant file to use "TeamXSockets" network
    nano /etc/wpa_supplicant/wpa_supplicant.conf
    
    //Add the network to the file
    network={
        ssid="TeamXSockets"
        key_mgmt=NONE
    }
    
    //Check status with
    iwconfig wlan0
    ip addr show wlan0

If there is no connection after a few seconds you can do
    
    ifdown wlan0
    ifup wlan0
    
or
    
    reboot

[next](https://github.com/uffebjorklund/NDCOslo-Workshop/wiki/Pi-Update)
    