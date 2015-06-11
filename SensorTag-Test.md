Create a app.js file with nano

    
    nano app.js
    
Type a basic nodejs script for connecting to the sensortag. Since there might be many tags around we benefit from using the UUID of the tags

sensor.discoverByUuid(uuid, callback(sensorTag));