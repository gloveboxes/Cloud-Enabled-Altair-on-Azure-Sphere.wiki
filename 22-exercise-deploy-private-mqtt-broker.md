In this exercise, you will learn how install your own Mosquitto MQTT Broker. This is an advanced topic and assumes you are comfortable with Linux.

## Where to install

The Mosquitto MQTT broker can be installed in a number of locations including:

1. Your desktop computer if you are running Linux or Windows 
2. On a device like a Raspberry Pi
3. In a Virtual Machine running in a public cloud provider like Azure.

## What to install

1. The Mosquitto MQTT Broker.
2. Certificate tools.
3. Lets Encrypt support.

You can download the Mosquitto MQTT Broker from the [Mosquitto download page](https://mosquitto.org/download/)

## Installing on Linux

Installing the Mosquitto MQTT Broker on Linux is the easiest option as most package managers have the latest builds included.

You can install into a Virtual Machine running Ubuntu on Azure or a device like a Raspberry Pi running Raspberry Pi OS or Ubuntu.

## Installing a Mosquitto MQTT Broker on an Ubuntu Server Virtual Machine on Azure

If you are installing an Ubuntu Server in Azure then install Ubuntu Server 20.04 LTS. The workload is very very light and you will only need a General purpose B1 SKU which costs approximately $US2.50 per month.

The following article is a great guide to installing an [Ubuntu Server on Azure](https://k21academy.com/microsoft-azure/az-104/az-104-create-and-connect-an-ubuntu-virtual-machine-in-azure/).

## Installing a Mosquitto MQTT Broker on a Raspberry Pi

You can install the Mosquitto MQTT Broker on Raspberry Pi running Raspberry Pi OS or Ubuntu. 

Follow the following guides to get started:

* [How to install Ubuntu Server on your Raspberry Pi](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview)
* [Raspberry Pi OS Standard Installation](https://www.raspberrypi.org/documentation/installation/)

## Installing the Mosquitto MQTT Broker

You can install the Mosquitto MQTT Broker and Client tools onto a Debian/Ubuntu Linux distrubution with the following command:

```bash
sudo apt install mosquitto mosquitto-clients
```

## Securing the Mosquitto MQTT Broker

The following steps are required to set up certificates to secure the communications between the Altair emulator and the Web Terminal.










