Installing NodeJS on a Raspberry Pi is very easy.
    
    wget http://node-arm.herokuapp.com/node_latest_armhf.deb 
    dpkg -i node_latest_armhf.deb
    
Then you can verify the version by running (and this will probably output v0.12.1)

`node -v`