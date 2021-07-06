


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

    1. In the Web Terminal, press Ctrl+M. This will stop the CPU and you will now be in CPU Monitor Mode. 
    1. Now set the CPU instruction pointer to 0xff00 HEX (111111110000000 Binary).
    
        1. Type the following:
    
            ```text
            1111111100000000
            ```
    
        1. Set the CPU current instruction pointer with the EXAMINE (e) command.
    
            ```text
            e
            ````

    1. Then press Ctrl+M to exit CPU Monitor Mode and start the CPU running.

        This will start load up CP/M.


## Avnet starter kit with the 4x4 keypad and 8x8 LED panel clicks 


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