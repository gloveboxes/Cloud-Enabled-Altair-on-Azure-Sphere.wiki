


## Starting the Virtual Disk Server

The virtual disk server can run on your desktop, a local computer, such as a Raspberry Pi, or in a cloud based Azure Virtual Machine. With the Virtual Server running **Disk B:** on the Altair emulator is read/write enables and you can save your programs to disk drive B:

Disk sectors reads and writes for drive B: are redirected over MQTT to the Mosquitto MQTT Broker and then to a backend Python based virtual disk server. Disk sectors are also cached on one of the real time cores to significantly improve performance.

![Altair Web Terminal Architecture ](media/altair-web-terminal.png)

### Run the Python Virtual Disk Server

From terminal window:

1. Ensure Python3 is installed on your computer. You can install from [Python.org](www.python.org)
1. Navigate to **AltairPY_virtual_disk_server** directory.
1. Start the Python Virtual Disk Server

    ```bash
    python3 PyDiskSvr.py --channelid <YOUR DEVICE CHANNEL ID FROM IOT CENTRAL>
    ```
1. Leave the PyDiskSvr Python application running in the background.


### Read/Write Drive

B:


## Starting CPM

There are three ways that you can boot up CP/M depending on your hardware configuration.

When the Altair emulator starts it loads Altair 8k Basic at address 0x0000 and the disk image loader at address 0xff00 HEX (111111110000000 Binary).
To load CP/M we are going to set the CPU instruction pointer to 0xff00 HEX and tell the CPU to run the code from that address.
The disk loader will run and will load CP/M from (virtual) disk 1 aka Disk A:.

### For all hardware configurations

1. Enter CPU Monitor Mode.

    1. In the Web Terminal, press Ctrl+M. This will stop the CPU and you will now be in CPU Monitor Mode.
    1. Press **Button A** on the Azure Sphere. CP/M will load.

    For the more adventurous:

    1. In the Web Terminal, press Ctrl+M. This will stop the CPU and you will now be in CPU Monitor Mode. Now set the CPU instruction pointer to 0xff00 HEX (111111110000000 Binary).
    
    1. Type the following:

        ```text
        1111111100000000
        ```

        Set the CPU current instruction pointer with the Examine (e) command.

        ```text
        e
        ````

        Then press Ctrl+M to exit CPU Monitor Mode and start the CPU running.

        This will start load up CP/M.


## Avnet starter kit with the 4x4 keypad and 8x8 LED panel clicks 

The 4x4 keypad has two modes of operation, command mode, and input mode. The modes are selected by pressing **Button B** on the Avnet Azure Sphere starter kit. If you have the 8x8 LED Click panel then **C** or **I** will briefly be displayed on the panel. 

### Command Mode


In **Command Mode**, the buttons take on the role of the command switches on the Altair. In this mode you have access to CPU STOP, CPU RUN, SINGLE STEP, EXAMINE, EXAMINE NEXT, DEPOSIT, and DEPOSIT NEXT. 

![The illustration shows an example of the GitHub action running.](media/altair-command-mode-buttons.png)|

### Input Mode

In **Input Mode**, the buttons take on the role of setting bit values on the data bus and address bus.

![The illustration shows an example of the GitHub action running.](media/altair-input-mode-buttons.png) 

## The 8x8 LED Panel Click layout

The top row of LEDs are the Altair status indicators. In **CPU STOP** mode, the middle row of LEDs displays the bits set on the Data Bus, the bottom two rows display the bits set on the Address Bus. In **CPU RUN** mode, the Data and Address bus LEDs are are sampled every 20 milliseconds and a more of an indicator of activity.

![The illustration shows an example of the GitHub action running.](media/altair-click-panel-leds.png)


1. Press the **CPU Stop** button
1. Press **Button A** on the Azure Sphere board to enter Input Mode
1. Using the keypad you need to turn off all the LED on the bottom row of the 8x8 LED click and turn on all the LEDs on the second the bottom row of the 8x8 LED click. 
1. Press **Button A** to return to Command Mode
1. Press the **Examine** button







[CP/M Reference Manual](http://www.cpm.z80.de/manuals/cpm22-m.pdf)

### Virtual Disk Server

## CPU Monitor Mode

## WordStar

### Web Terminal Line mode and Character mode