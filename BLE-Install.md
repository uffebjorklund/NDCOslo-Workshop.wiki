### Install dependencies
    
    sudo apt-get install libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev libbluetooth-dev
    
### Install bluez

####Download
    
    sudo mkdir bluez
    cd bluez
    sudo wget www.kernel.org/pub/linux/bluetooth/bluez-5.28.tar.xz
    
####Unzip, Compile, Install
    
    sudo unxz bluez-5.28.tar.xz
    sudo tar xvf bluez-5.28.tar
    cd bluez-5.28
    sudo ./configure --disable-systemd
    sudo make (this takes a while, go grab a coffee)
    sudo make install
    
Now, reboot with the BLE adapter inserted.