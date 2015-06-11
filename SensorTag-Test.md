Create a app.js file with nano

    
    nano app.js
    
Type a basic nodejs script for connecting to the sensortag. Since there might be many tags around we benefit from using the UUID of the tags
    
    var uuid = '34b1f7d505d7'
    sensor.discoverByUuid(uuid,function(tag){
        console.log(tag);
    });
    