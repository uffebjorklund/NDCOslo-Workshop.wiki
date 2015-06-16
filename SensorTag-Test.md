Create a app.js file with nano
    
    nano app.js
    
Type some basic nodejs for connecting to the sensortag. Since there might be many tags around we benefit from using the UUID of the tags

1. Discover
2. Connect
3. Enable Service
4. Enable Notification
5. Setup Notification

***
    
    
    var init = function(){    
        // 1
        SensorTag.discover(function(tag) {
            // 2
            tag.connectAndSetUp(enableIrTemp);
        });
    };
    
    // 3
    function enableIrTemp() {
        console.log('enableIRTemperatureSensor');     
        tag.enableIrTemperature(startNotification);
    };
    
    // 4
    function startNotification() {
    	tag.notifyIrTemperature(listenForTempReading);
    };
    
    // 5
    function listenForTempReading() {
        tag.on('irTemperatureChange', function(objectTemp, ambientTemp) {
            console.log('\tObject Temp = %d deg. C', objectTemp.toFixed(1));
            console.log('\tAmbient Temp = %d deg. C', ambientTemp.toFixed(1));
        });
    };
    
    //Start
    init();
    

[SensorTag Documentation](https://github.com/sandeepmistry/node-sensortag)  

[next](https://github.com/uffebjorklund/NDCOslo-Workshop/wiki/XSockets-Self-hosted)