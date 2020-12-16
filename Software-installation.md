
## Sd card preparation

Get latest [Raspian image](https://www.raspberrypi.org/software/).
Write it to sd card (I use [balenaEtcher](https://www.balena.io/etcher/))

Prepare your [wpa_supplicant.conf](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) and clear .ssh file and copy it to your sd card. Now time to insert your sd card to your RPI0W at BlakRPI and power it up first time!

## First time commands

Find IP of your BlakRPI at your network. You can do it via your router interface or use IP scanner. I use [Angry IP scanner](https://angryip.org/download/). 

Open terminal, ssh onto your BlakRPI

`ssh pi@[your_BlackRPI_IP]`

default credentials
user:pi
password:raspberry

Now you can change password using `passwd` command

Run [configuration utility](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)

`sudo raspi-config`

At menu select `Interfacing option` and enable I2C, SPI, serial, but disable serial console. 
At Advanced option menu select `Resize sd card` option. 
Exit utility and reboot your BlakRPI 

`sudo reboot`

## Kernel compilation

