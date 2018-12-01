# Hoverboard Hacking - Building your own TranspOtter

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/transpotter_top.jpg)

Table of Contents
=================

* [1. Foreword](#1-foreword)
* [2. Prequisites](#2-prequisites)
    * [2.1. Tools](#21-tools)
    * [2.2 Materials](#22-materials)
    * [2.4 Toolchain](#24-toolchain)
       * [Windows (10)](#windows-10)
       * [Linux (Ubuntu/Debian)](#linux-ubuntudebian)
       * [Linux (Arch)](#linux-arch)
* [3 Hardware](#3-hardware)
    * [3.1 Chassis](#31-chassis)
    * [3.2 Motor Brackets](#32-motor-brackets)
    * [3.3 Motors and Wheels](#33-motors-and-wheels)
    * [3.4 Gametrak](#34-gametrak)
    * [3.6 Sturdiness](#36-sturdiness)
* [4. Electronics](#4-electronics)
    * [4.1 Mainboard](#41-mainboard)
    * [4.2 Wiring](#42-wiring)
* [5. Assembly](#5-assembly)
    * [5.1 GameTrak](#51-gametrak)
    * [5.2 Battery](#52-battery)
    * [5.3 Mainboard](#53-mainboard)
* [6. Software](#6-software)
    * [6.1 Compiling](#61-compiling)
        * [Windows (10)](#windows-10-1)
        * [Linux](#linux)
    * [6.2 Flashing](#62-flashing)
        * [Windows](#windows)
        * [Linux](#linux-1)

 
 ## 1. Foreword

TranspOtter is an open source semi self driving transportation platform based on hoverboard hardware. Its targed audience is everyone ranging from urban living people to students and teachers. The main goal of this documentation is to enable the simple and cost-effective assembly of a TranspOtter.
 
 Since TranspOtter is semi self-propelled, its use may be restricted, please check your local laws.
 
 ## 2. Prequisites
 ### 2.1. Tools
 
 - Soldering Iron
 - Basic screwdriver sets (Torx, Hexagon, Phillips, ...)
 - Jigsaw
 - (Cordless) Drill + Drills

 ### 2.2 Materials

 - Wood (~400*600mm for the base)
 - Hoverboard mainboard
 - Two hoverboard motors
 - Hoverboard battery
 - Gametrak
 - Various screws
 - Wood glue

 ### 2.4 Toolchain
 #### Windows (10)
1. Activate the `Linux Subsystem for Windows`. Further instructions on how to do that can be found [here](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/).
2. Install the `Ubuntu` App from the Microsoft Store. 
3. Open the `Ubuntu` shell from the start menu and follow the instructions.
4. Now install the arm-gcc toolchain and the build-essential by entering the following three commands into the ubuntu shell:  
`sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
`sudo apt update`
`sudo apt install gcc-arm-embedded build-essential`
1. To flash the firmware to the mainboard, you need to download and install the "ST-Link Utility for Windows" from [ST](https://www.st.com/en/development-tools/stsw-link004.html).  
Scroll down to the bottom and get the "STSW-LINK004" file.

#### Linux (Ubuntu/Debian)

1. Install the arm-gcc toolchain by entering the following commands:  
`sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
`sudo apt update`
`sudo apt install gcc-arm-embedded build-essential openocd`
1. Also download and install the `stlink` tool from [GitHub](https://github.com/texane/stlink).

#### Linux (Arch)

1. Install the arm-gcc toolchain by entering the following command:
`pacaur -Sy arm-none-eabi-gcc openocd`

## 3 Hardware
### 3.1 Chassis

The chassis of transpOtter may consist of wood that is cut to size. The recommended dimension is 400x600mm as this is the format of Euro crates or two beverage crates. To prevent boxes and crates from sliding off the chassis, a border frame with an internal size of 380x580mm and a height of 10mm can be glued on.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/base.jpeg)
(The handle is additional)

Next to the slot for the crates, a cutout can be milled for the battery. That makes the transpOtter much flatter.

### 3.2 Motor Brackets

The original Hoverboard frame can be used as motor brackets. The bracket must be cut to size as these are far too wide.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/motor_bracket_hacksaw.jpg)

This can be accomplished with a hacksaw. In the next step at least three holes with a diameter of 8mm should be drilled. These will be used for mounting the bracket to the base.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_mount_alu.jpg)

Brackets should be deburred to protect the wiring.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/motor_bracket_deburr.jpg)

### 3.3 Motors and Wheels

Now the motors and wheels can be mounted to the base. To do this, you will need to drill a few holes accordingly to the mounting holes present in the motor brackets and wheels.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/wheel.jpg)

The Motor will be held by the original motor mount.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/motor_bracket_mount.jpg)

### 3.4 Gametrak

The Gametrak mechanics can be obtained from a Playstation 2 Gametrak [Playstation 2 Gametrak Controller](https://en.wikipedia.org/wiki/Gametrak), each controller contains two Gametrak mechanics.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/gametrak.png)

To open the Gametrak, six screws need to be unscrewd per side. The cable to the mechanic can be cut.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/gametrak_opened.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/gametrak_removed.jpg)

### 3.6 Sturdiness

The electronics as well as the battery should be protected from mechanical impact and stress. To prevent mechanical stress, protruding components (transistors/capacitors) can be reinforced with hot snot aka. hot-glue adhesive. 

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/hot_glue.jpg)

The whole PCB/battery assembly should be covered to prevent damage from debris and dirt.

## 4. Electronics

### 4.1 Mainboard

If you want to use the mainbaord from your hoverboard, disconnect all cables from the printed circuit board and unscrew it.
However, it is highly recommended to buy a new replacement board from eg. ebay for \$20, because espacially with used hoverboards you can't be sure if they still work.

Independently of how you got your mainboard, you need to flash a custom firmware onto the board.
You need to make the programming interface accessable. The easiest way to do this is to solder a pin header onto the pads on the mainboard

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/pinheader_detail_wo.jpg)

On most mainboards, you can't access the back of the pcb without removing the aluminium heatsink. This makes it a bit tricky to solder in the pin headers.
One way that works for us is to insert the pinheader upside down, and sodering it in from the top of the baord. After you soldered all four pins, you can gently push down the 
plastic of the pinheader to leave more space for the jumper wires.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/pinheader_detail_unsoldered.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/pinheader_detail_soldered.jpg)

The ADC input range of the mainboard is 0V - 3.3V, so we need to power the gametrak hardware from 3.3V. Unfortuantly this voltage is not available on any of the sensor wires by default.
To change this, we need to cut the 15V (red) cable of the left sensor wire (the longest connector with 4 wires) and connect it to 3.3V, which can be accessed from the programming header.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/which_cable_to_cut.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_solder_3V3.jpg)

### 4.2 Wiring

Next step is to connect the gametrak to the mainboard. For this, remove the connector of the left sensor wire (the longest connector with 4 wires) and tin the tips of the four wires with a soldering iron.
![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/remove_connector.jpg)

Then separate the individual wires of the flat cable coming from the gametrak, and remove the red wire. Connect the remaining four wires to the four wires of the mainbaord according to this picture:
![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/gametrak_cable_connection.jpg)

Make sure to isolate these solder connection with heatshrink tube, electrical tape or hot glue so they don't touch each otter.

## 5. Assembly

### 5.1 GameTrak

Disconnect the cable you just made from the gametrak pcb.
This makes it easier to mount the gametrak on the wooden baseplate.

Just use the four holes in the gametrak to screw it to the wood. Don't tigthen them too strong or the gametrak will break eventually.
Also, use some washers between the gametrak and the wood as spacers so the axis of the gametrak can rotate freely.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_mount_gametrak.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_mount_gametral_washer.jpg)

### 5.2 Battery

TranspOtter is powered from a LiIon hoverbard battery and charged from its charger.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_mount_battery.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/board_bare_overview.jpg)

The battery is placed into the fitting battery cutout in the base and fixed in place with cable ties. It should sit loose/shock reistand to prevent it from getting damaged.

The original charging port adapter can be connected to the mainboard later, this allows you to charge your transpOtter with the original charger. This will also be covered in the assembly section later.

If you want to be able to disconnect the battery from the electronics (eg. for safety reasons or long-term storage) you can place the actual XT60 connection outside of the enclosure:

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/xt60_safety.jpg)


### 5.3 Mainboard

Use four screws to fix the mainboard to the baseplate. 

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/howto_mount_mainboard.jpg)

Next, connect the cable with the gametrak connector to the gametrak and fix it to the baseplate (eg. with hot glue, strippers...)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/gametrak_wire.jpg)

Connect the power button and the charging jack to the to the corresponding connectors on the mainboard, and mount them so some kind of frontplate (or glue them in place).

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/charger_and_button.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/panel_overview.jpg)

If you plan to enclosure the electronics, you can add an programming connector that is accessible from the outside of your transpOtter.
This makes updating the firmware way easier. What you use is up to you, we decided to use a SUB-9 connector for this.

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/charger_and_button.jpg)

![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/connect_programming_jack.jpg)


## 6. Software

### 6.1 Compiling
#### Windows (10)
First make sure that you've installed the complete toolchain as described in 2.4
1. Open the Ubuntu App (Start Menu -> Ubuntu)
2. Navigate to the downloaded/cloned folder (either you've cloned the repo or downloaded and unpacked the .zip). For example if the folder is located on your Desktop enter the following into the ubuntu shell:
`cd /mnt/c/Users/[Your Windows Username goes here]/Desktop/hoverboard-firmware-hack/`
and after that:
`make`
3. Now plenty of text should show up in the shell and after the compiling finished you should find a `hover.bin` in the `build/` folder. If so you can continue with flashing it to the board.

#### Linux
Just `make` it.


### 6.2 Flashing
Connect a battery to the mainboard and the ST-Link programmer to the programming header on the hoverboard mainboard. Also make sure that you have the power button connected to the mainboard.
![](https://raw.githubusercontent.com/NiklasFauth/hoverboard-firmware-hack/transpotter/Image/ST-Link_Connection.png)

#### Windows
After installing the ST-Link Utility as described in chapter 2.4, you can now use it to flash the firmware.
1. Start the ST-Link Utility and open the `hover.bin` firmware binary that is located in the `build/` folder after compiling it (See 6.2).
1. Connect the programmer/ST-Link to the mainboard (assuming that you've already soldered the pinheaders to it, see 4.2). From ST-Link to the mainboard connect:  
GND --> GND  
SWDIO --> DIO  
SWDCLK --> CLK  
![](https://raw.githubusercontent.com/Jan--Henrik/transpOtterNG/master/Image/docs/st-link_connection.jpg)
If the pins aren't described via a silkscreen print on the PCB see the pinout reference here (Pinout description on the upper right "SWD Programming"):
![](https://raw.githubusercontent.com/NiklasFauth/hoverboard-firmware-hack/master/pinout.png)
1. When the programmer is connected properly, hold down the power button of the hoverboard and keep it held. Now click on the "Target --> Program & verify" button in the ST-Link Utility.
1. On the resulting pop-up click the "Start" button (while still holding the power button down!)
1. When the mainboard beeps it's flashed and ready to be used.

#### Linux

1. Connect the programmer to the mainboard like described in the Windows instructions above (point 2)
1. If you never flashed your mainboard before, it needs unlocking. This can be done with the following command in bash:  
`openocd -f interface/stlink-v2.cfg -f target/stm32f1x.cfg -c init -c "reset halt" -c "stm32f1x unlock 0"`
1. After building the firmware, hold down the power button and run the following command inside the hoverboard-firmware-hack folder:
`st-flash --reset write build/hover.bin 0x8000000`

If you need mor information about the flashing process in Linux, see the [GitHub repository](https://github.com/NiklasFauth/hoverboard-firmware-hack#flashing) for more details.