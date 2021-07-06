In this exercise, you will learn how to learn how to get started with the Altair emulator

The Azure Sphere is running an Open Source Intel 8080 emulator, and on top of the emulator, we are layering Altair BASIC and CP/M. On CPM there is support for 3 languages - assembler, BASIC, and C - C and Assembler apps can be edited with Wordmaster.

## Altair Basic

On startup, the Altair emulator will load the Altair BASIC and you will be prompted for the following information:

1. **MEMORY SIZE?** If you plan to just run Altair BASIC then just press the Enter key. If you plan to boot into CP/M then enter 32000 followed by the Enter key.
1. **TERMINAL  WIDTH?** Press the Enter key to accept the default.
1. **WANT SIN-COS-TAN-ATN?** Y or N

Altair BASIC will respond with the amount of memory and version information.

> [!div class="mx-imgBorder"]
> ![The illustration shows an example of the GitHub action running.](media/altair-basic-init.png)

### Type your first program

```basic
10 for i = 1 to 1000
20 print i
30 next i
```

To run the program, type

```basic
run
```

and press Enter.

### Useful commands

* list
* new
* load


Refer to the [Altair 8800 BASIC Reference Manual](http://vtda.org/docs/computing/MITS/MITS_Altair8800Basic4.1Reference_April1977.pdf) for the complete guide to the Altair BASIC language.

### Loading applications

There are six preloaded Altair BASIC applications:

* STARTREK.BAS
* TICTACTOE.BAS
* SIMPLE.BAS
* LOOPY.BAS
* WEATHER.BAS
* IOT.BAS

To load an application type load followed by the application name in speech marks. For example:

```basic
load "TICTACTOE.BAS"
```

Then run the application.

```text
run
```

## Understanding the Altair front panel configurations

The Altair front panel is made up of status LEDs and switches used to set the state of the Altair emulated Intel 8080 CPU.

The Altair emulator on the Azure Sphere has three possible front panel configurations:

1. Virtual Front Panel
1. The 4x4 keypad and 8x8 LED panel MikroE Click boards
1. The Altair Front panel

See the [Intel 8080 Assembly Language Programming Manual](resources/8080asm.pdf?azure-portal=true) for information on the Intel 8080 instruction set.

### The Virtual Front Panel

To access the Virtual Front panel you must be connected to the Altair emulator via the Web Terminal. 

1. From the Web Terminal press <kbd>ctrl+M</kbd> to enter the CPU Monitor.
1. You can enter binary strings to represent the switches on a real Altair front panel. For example, if you entered *0000000011110000* followed by Enter, then you are setting 12 switches off and 4 switches on.
1. You can enter Altair control commands as follows:
    * **e** = EXAMINE
    * **en** = EXAMINE NEXT
    * **d** = DEPOSIT
    * **dn** = DEPOSIT NEXT
    * **s** = SINGLE STEP
1. If you wanted to set a three byte Intel 8080 Jmp instruction to address 0x0000 at address 0x0100 then you would do the following:
    * Type **100000000** (0x0100) followed by Enter.
    * Type **e** for EXAMINE, followed by Enter to set the CPU current instruction point to address 0x0100.
    * Type **11000011** (The Intel 8080 opcode for Jmp) followed by Enter.
    * Type **d** followed by Enter to DEPOSIT the instruction at address 0x0000.
    * Type **0** followed by Enter to set the high order address for the Jump instruction.
    * Type **dn** followed by Enter to DEPOSIT NEXT to increment the CPU instruction point to the next address location and deposit the high order byte of the Jmp instruction.
    * Type **dn** followed by Enter to DEPOSIT NEXT to increment the CPU instruction point to the next address location and deposit the low order byte of the Jmp instruction.
    
1. To execute the instructions you entered you would type:
    1. Type **100000000** (0x0100) followed by Enter
    1. Type **e"" followed by Enter to set the CPU instruction pointer to address 0x0100.
    1. Type **s** followed by Enter to SINGLE STEP the CPU.
    1. Type **s** followed by Enter to SINGLE STEP the CPU and you will see the CPU address will now be s0x0000 after executing the jump to address 0x0000.
    
        ```text
        Single step: Address bus: 00000000 00000000 (0x0000), Data bus 11000011 (0xc3), JMP adr          (3 byte instruction)
        ```
1. To exit CPU Monitor mode press <kbd>ctrl+M</kbd>
1. Note, you are directly setting memory addresses and you will likely overwrite something importand and crash the Altair emulator, if this happens then just reset and experiment again.
    
  

### The MikroE Click Panel

### The Altair Front Panel


## Booting CP/M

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

