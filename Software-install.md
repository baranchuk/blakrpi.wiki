
## Sd card preparation

Get latest [Raspian image](https://www.raspberrypi.org/software/)
Write it to sd card (I use [balenaEtcher](https://www.balena.io/etcher/))

Prepare your [wpa_supplicant.conf](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) and clear .ssh file and copy it to your sd card. Now time to insert your sd card to your RPI0W at BlakRPI and power it up first time!

## First time commands

Find IP of your BlakRPI at your network. You can do it via your router interface or use IP scanner, I use [Angry IP scanner](https://angryip.org/download/).
SSH onto your BlakRPI
`ssh pi@[your_BlackRPI_IP]`