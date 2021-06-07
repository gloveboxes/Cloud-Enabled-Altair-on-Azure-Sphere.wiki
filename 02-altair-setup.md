<!--# Altair on Azure Sphere Installation-->

If you are new to Azure Sphere development and IoT Central then it’s strongly recommended you complete the [Develop secure IoT solutions for Azure Sphere, Azure RTOS and Azure IoT Central](https://docs.microsoft.com/en-us/learn/modules/develop-secure-iot-solutions-azure-sphere-iot-central/) Microsoft Learn module before attempting to set up the Altair on Azure Sphere solution.

## Hardware requirements

There are three supported configurations for the Altair project on the Azure Sphere.

## Standalone Azure Sphere

Either an Avnet or Seeed Studio Azure Sphere.

| Seeed Studio Azure Sphere Developer Kit     | Avnet Azure Sphere Starter Kit Rev 1     |
|----------------|---------------|
| ![Seeed Studio Azure Sphere](media/seeed-studio-azure-sphere-rdb.jpg) | ![Avnet Azure Sphere](media/avnet-azure-sphere.jpg) |

### Altair MikroE Click panel

An Avnet Azure Sphere Starter Kit Rev 1 with the Mikroe 4x4 key click and 8x8 R Click LED matrix display.

> IMPORTANT: This Click board configuration is only compatible with the Avnet Azure Sphere V1 board. The Click board solution for Avnet Azure Sphere Starter Kits Rev 1 and Rev 2 will be available shortly.

![Avnet Azure Sphere with Mikroe Click panel ](media/avnet-click.jpg)

### Altair front panel

The Seeed Studio or Avnet with the Altair Front Panel. See Front Panel wiring section in the appendix.

![Avnet or Seeed Studio front panel](media/avnet-front-panel.jpg)




## Software requirments

There are five components to the cloud enabled Altair on Azure Sphere solution. These are:
1.	The Altair emulator running on the Azure Sphere.
2.	An IoT Central application for configuration and reporting.
3.	The Web Terminal Azure Static Website.
4.	The Virtual disk server.
5.	And optionally, a private MQTT Broker.
