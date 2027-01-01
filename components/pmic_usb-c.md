# PSE
* Injoinic IP6538_AC
  * available on JLCPCB
  * 5V, 9V, 12V and PPS (3.3V to 11.1V output)

#### References
* [A Primer on USB Type-C® and USB Power Delivery Applications and Requirements](https://www.ti.com/lit/wp/slyy109b/slyy109b.pdf)
* [Overview](https://hackaday.com/2020/10/23/a-plethora-of-power-delivery-potential/)

#### Options
##### USB-PD 1.0 or higher (if more than 5V is needed)
* USB-PD (Power Delivery) IC needed: https://hackaday.com/2020/10/23/a-plethora-of-power-delivery-potential/
* Onsemi
    * [FUSB302](https://hackaday.io/project/176680-pd-micro-usb-c-pd30-pps-trigger)
    * [USB-PD-Breakout](https://github.com/ReclaimerLabs/USB-PD-Breakout) : source code
    * [Open-Source Firmware for ZY12PDN USB-PD](https://github.com/manuelbl/zy12pdn-oss)
    * [Notes on USB PD Triggers (And ZY12PDN Instructions)](https://www.alexwhittemore.com/notes-on-usb-pd-triggers-and-zy12pdn-instructions/)
    * [Fusb302mpx](https://jlcpcb.com/partdetail/Onsemi-Fusb302mpx/C442699)
    * [Pinecil schematic](https://files.pine64.org/doc/Pinecil/Pinecil_schematic_v2.0_20220608.pdf)
    * No control for external FETs
    * No internal LDO
    * power consumer, provider and dual-role
* Microchip: to be researched
* No QFN24 pin compatible solution
* Diodes : 
    * No output discharge?  So what happens after connecting to a 5V device after a 20V device had been connected?
    * [AP33771] : QFN24, no firmware configuration needed
    * [AP33772S] : QFN24, I²C interface
        * featured by [Great Scott Gadgets](https://youtu.be/kcmpGbR6xZc)
        * much simpler firmware implementation than FUSB302
        * needs access to USB-data pins
* Hynetek HUSB238
    * [Adafruit HUSB238 USB Type C Power Delivery Breakout](https://learn.adafruit.com/adafruit-husb238-usb-type-c-power-delivery-breakout?view=all)
* Infineon
    * [CYPD3177-24LQXQ](https://jlcpcb.com/partdetail/3345638-CYPD317724LQXQ/C2959321)
       * no programming needed.  Voltage can be set by resistors.
* Rohm, TI : no solution with 24 pins or less
* ST
    * [STUSB4500](https://hackaday.com/2021/04/21/easy-usb%E2%80%91c-power-for-all-your-devices/) : QFN24
    * [STUSB4500QTR](https://jlcpcb.com/partdetail/Stmicroelectronics-STUSB4500QTR/C2678061) : $2.1,  220pcs
    * Most popular on [JLCPCB](https://jlcpcb.com/partdetail/Stmicroelectronics-STUSB4500QTR/C2678061)
    * [SparkFun Power Delivery Board - USB-C (Qwiic)](https://cdn.sparkfun.com/assets/9/2/6/8/6/SparkFun_PowerDeliveryBoardSchematic.pdf)
    * power consumer only
    * Includes control for external FETs
    * LDO included
    * Has non-volatile memory, so can can independently once programmed.
* NXP
    * [PTN5110] : QFN16 2.6x2.6mm
* Richtek
    * [RT1711P]
* Injoinic
    * [IP2721](https://hackaday.io/project/173717-usb-c-pd-max-trigger-board) : TSSOP16
    
#####  UFP USB 2.0 without USB PD (5V only & ≤15 W)
USB power capability is advertized by the DFP.  The UFP is responsible to respect this.
When using GPIOs, the current capability will only be read upon attaching the cable.  Later changes (e.g. DFP reduces current capability because of power adapter disconnection) will not be reflected in the GPIO-status.
* [TUSB320LAIRWBR]()
* [WUSB3801Q-12/TR]
* [NXP PTN5150A]
* [Onsemi FUSB303B]
* [Diodes PI5USB30216CXUAEX]

#### Choice
**FUSB302** : cheap, small, available, open source firmware
