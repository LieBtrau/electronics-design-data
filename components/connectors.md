# Contact material
* Phosphor bronze : common, good spring properties
* Beryllium copper : better spring properties, more expensive, sometimes used for high-reliability connectors

# Contact terminals finish
## Noble finishes
* lower insertion force
* more mating cycles
* thin plating

### Gold finish
* Selective plating to avoid Au embrittlement: Au is good for contacting, but it's hard to solder.
* It is best to avoid fully gold-plated SMT components (RF connectors?) if there are selective plated alternatives available (as on most SMT pin headers)
* For analog signals, Au finish is preferred, as it has lower contact resistance and better corrosion resistance.

### Silver finish
* ceramic RF-filters often use silver finish
* very prone to tarnishing

## Non-noble finishes
Tin-plating
* commodity, low cost
* low number of mating cycles

## Galvanic compatibility
* [The Tin Commandments: Guidelines For The Use Of Tin On Connector Contacts](https://www.ramoem.com/uploads/4/4/0/7/44075859/tin_commandments.pdf)
  * Don't mix tin and gold!

# Barrel connectors
## Audio connector
### 2.5mm, phone jack female, SMD RA, 4mm between studs, 3 conductors, no switch
* CUI SJ2-25103A-SMT-TR
* Switchcraft MDSMT2BRATRX
* XKB PJ-209X-3B-SMT (JLCPCB C500083)

### 2.5mm, phone plug male, 3 conductors, no switch
* CUI SP-2533-01
* Tensility 50-00400
* Tensility 50-00406 

### 3.5mm, phone jack female, SMD RA, 6mm between studs, 3 conductors, two switches
* CUI SJ2-35863B1-SMT-TR
  * pin 1 & 5 : normal open, closes when plug inserted
  * pin 2 & 4 : normal closed, opens when plug inserted
  * in case of a 4 pin cable, R2 is connected to pins 1 and 5.  The sleeve is not connected.
  * the mounting pegs are ⌀0.8mm, so the holes in the PCB should be ⌀1.0mm, not ⌀1.2mm.
* Adam-Tech ASJ-106-K-G-T/R
* Amphenol 10038075-A1PLF
* JLCPCB C381135 PJ-327A0-SMT

### 3.5mm, phone jack female, SMD RA, 7mm between studs, 4 conductors
* Tensility 54-00177 : no switch
* LCSC C7507452 : two switches

### 3.5mm, phone plug male, 3 conductors, no switch
* Tensility 50-00396
* CUI SP-3533-01

### 3.5 mm, phone plug male, 4 conductors
* [Audio Jack - 3.5mm Male TRRS - Plastic - 15mm](https://www.tinytronics.nl/en/cables-and-connectors/connectors/audio/audio-jack-3.5mm-male-trrs-plastic-15mm) : for prototyping purposes

# Wire to board

## 2.0mm pitch SMD, right angle
* Wuerth WR-WTB range : 620 1xx 131 822
* JST SxB-PH-SM4-TB(LF)(SN)
* Also from TE, CviLux and EDAC

# Modular jack
## Through hole, right angle
| Pin count | LEDs | Part number | Order number | Price | Remark |
| 8 | none | X12ADGWA3DY1027 | LCSC C2916453 | 0.47 \[€\] | Alternative : Wuerth WR-MJ 615008140621 |

# USB-C 
## 24p socket right angle THR
Through hole reflow mount is a combination of SMT pads and through hole pins.  All pads are visible, so inspection is easy.  Always check the pin length.  Not all connectors are suitable for 1.6mm thick PCBs.

* Wuerth 632 723 300 011
* G-switch GT-USB-7056
* Slightly longer distance from front edge to mounting post: Stewart SS-52400-003

## 24p plug right angle
* Globtek PLUG-USBC-241SMT-TH-4BC2LS, XKB U261-241N-4BC2LS (JLCPCB C2880648)
  * Not so popular on JLCPCB
  * Pins closest to PCB edge are through hole, so they can be routed on on the inner layers.
* Globtek PLUG-USBC-241SMT-4BC2SS, XKB U261-241N-4BC2SS (JLCPCB C2938597), XUNPU TYPEC-951-ARP24 (JLCPCB C2856663)
  * Looks like it's SMT, so this wouldn't require a special fixture for straddle mounting.
  * How the heck can you route the traces to the pins closest to the PCB edge?  The pads are only 0.3mm wide, and the pins are 0.5mm apart.  Microvias will be needed..
  * More than 3 sources on JLCPCB

# SATA
## 7p plug right angle SMT
* Molex 0470804001
* Adam-Tech SATA-A-PL-SMT-K
* HYCW02-SATA07-250B (JLCPCB C2926811)
  
# Battery holders
## 1x18650
* Avoid the [MPD BH-18650-PC](https://www.trustedparts.com/en/search/BH-18650-PC)
  * expensive
  * cheap clones melt far too easily
  * not possible to mount a temperature sensor close by
  * doesn't prevent wrong polarity insertion

## SMD
* Keystone 254TR / Myoung MY-18650-02
  * Can be SMD soldered
  * Allows for different battery lengths
  * Leaves metal connections open, so only for closed spaces.
  * Leaves more space for a temperature sensor or PTC-fuse.

# FFC
## 0.5mm pitch, 24p, bottom contact, right angle
* Amphenol F33Z-1A7Q1-E8C24
* JLCPCB C262669

Make footprint compatible to:
* GCT FFC2B35-24-G
* Hirose FH12-24S-0.5SH(55)
* Molex 5051102491

## 0.5mm pitch, 24p, top contact, right angle
### Au-finish
* Amphenol F32Q-1A7H1-11024
* FH12A-24S-0.5SH(55) : JLCPCB C506794

### Sn-finish
* CviLux CF20241U0R0-NH
* WE 68712414022
* AFC07-S24ECA-00 : JLCPCB C262643

# SD card socket
## Elevated
[HOAUC HYCW104-TF08-375B](https://www.lcsc.com/product-detail/C2962029.html): LCSC C2962029
[Molex 473092651](https://www.lcsc.com/product-detail/C587826.html) : LCSC C587826
[SOFNG TF-021B-H265](https://www.lcsc.com/product-detail/C498185.html) : LCSC C498185

# RF 
## SMA end launch, right angle, 50Ω, 1.6mm PCB, 6.5 x 6.5 mm
* RF Solutions CON-SMA-EDGE-S
* Bat Wireless BWSMA-KE-P001, LCSC C496550
* DOSIN-806-0134, LCSC C709670

## BNC right angle
BNC is ideal for antenna connections : easy connect and disconnect.
A BNC telescopic antenna is probably also sturdier than an SMA one and doesn't drop down so quickly.

* [Dosinconn DOSIN-801-0078](https://jlcpcb.com/partdetail/dosinconn-DOSIN_8010078/C709676)
  * with screw thread, so can be used to mount PCB to a panel
  * 3.5 mm bossing avoids having to mount the connector on the edge of the board.
  * single source :-(

# Board to board 
## Rectangular connectors
2.00 mm and 2.54 mm are still cheap, abundant and available (HCTL, Yxcon) in multiple mating heights



### 1.27 mm
1.27 mm is even more common, but might not allow for bottom entry.  
For 7 mm board-to-board stacking.  Might use [M3x7+6 standoff](https://www.lcsc.com/product-detail/C52976091.html)

* [male headers](https://www.lcsc.com/category/792.html)
  * 1.27 mm : typ. insulation height : 1.5 mm
    * 2x6p : LCSC C3975189, C41370963
* [female sockets](https://www.lcsc.com/category/793.html)
  * 1.27 mm : typ. height : 4.6 mm
    * 2x6p : [LCSC C41397115](https://www.lcsc.com/product-detail/C41397115.html)

### 2.00 mm
For 7 mm board-to-board stacking, same as 1.27 mm pitch.  So 1.27 mm pitch is preferred for standard height because of the smaller footprint.  2.00 mm pitch male headers might however offer more options for other mating lengths.

* Typical male insulation height : THT: 2.0 mm | SMD : 2.5 mm
* Typical male mating length : 3.9 mm
* Typical female height : 4.3 mm (no cheap variation here, or use Samtec)

### 2.54 mm
For 12 mm board-to-board stacking

* Typical male insulation height : THT : 2.5 mm, SMD : 3.2 mm
* Typical male mating length : 6.0 mm
* Typical female height : THT & SMD : 8.50 mm

## Edge connectors
36p PCIe-X1 connectors (e.g. 10018784-10200TLF) : 
* high speed
* easy to solder
* easily available
* require no mating connector
* mating PCB requires Au-finish, which makes it expensive if Au is only needed for the connector.