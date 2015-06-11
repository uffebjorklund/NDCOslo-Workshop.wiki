Create a app.js file with nano

    
    nano app.js
    
Type a basic nodejs script for connecting to the sensortag. Since there might be many tags around we benefit from using the UUID of the tags
    
    var uuid = '34b1f7d505d7'
    sensor.discoverByUuid(uuid,function(tag){
        console.log(tag);
        tag.connectAndSetUp(function(err){
            console.log('error connecting', err);
        });
        tag.enableIrTemperature(function(err){
            console.log('error enabling ir-temp', err);
        });
        sensorTag.on('irTemperatureChange', function(objectTemperature, ambientTemperature) {
            console.log('\tobject temperature = %d °C', objectTemperature.toFixed(1));
            console.log('\tambient temperature = %d °C', ambientTemperature.toFixed(1))
        });
    });
    