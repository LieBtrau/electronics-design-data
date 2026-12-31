# How to mount multiple boards together?
## Why a backplane instead of stacking?
When three or more boards that share a common reference need to be connected, it's not ideal to simply stack them.  The ground reference from the top board is far away from the one on the bottom board.  Using the backplane technique, every board has a short reference connection to the backplane.  The loop area of the current loops is reduced considerably.

## Mounting PCBs parallel to the backplane or at right angles?
### PCBs mounted parallel to the backplane
Mounting all PCBs parallel to the backplane, next to each other, is the easiest route when no mounting accessories are available.  SMT pin headers can be used to provide electrical connection, while SMT board spacers provide mechanical connection (and electrical connection to the reference).

All PCBs are immediately accessible and can be swapped without having to unmount other PCBs first.

### PCBs mounted at right angles to the backplane
Making the electrical connection to the backplane can be done with right-angled pin headers and female sockets.  No issues here.  The problem lies in providing a reliable mechanical connection.  There seems to be very little right angled mounting hardware available.  There's the WE 7466303R, but it's expensive.

You generally need extra mechanical ways to fix your boards, such as card guides and front panels on 19" racks or a custom board "plate" as on edge cards that slot in PC mother boards.

# Spacer
## Coating
* Sn on brass is best
* Cr is ok
* Ni must be avoided because it doesn't provide long term contact

## Western Manufacturers:
* Wuerth
* Keystone
* [In-saiL](https://www.in-sail.com/en)
* Mac8 (Comdes)
* [PennEngineering](https://www.pemnet.com/eu/)

## Eastern Manufacturers:
[LCSC Home → Products → (Maintenance, Repair & Operations)→ Hardware, Fasteners, Accessoires → Board Spacers, Standoffs](https://www.lcsc.com/category/1989.html)

### SMD spacers
* [XFCN Connectors Co., Ltd](https://www.xfconn.com/)
  * [XFCN TS30556-1153](https://www.lcsc.com/product-detail/C54900377.html) : €0.17/pce
* [Dongguan Bozhong New Energy Materials Co., Ltd. , DGBZ or BZXC](https://www.dgbzxny.com)
* [Shenzhen Yiyuan Technology Co., Ltd.](https://www.yiyuanxny.com/en-US/)

### Hex standoff male-female
* Shuntian (on LCSC)
  * Shuntian M3x10+6Cu (LCSC Part#: C551322)
  * [Shuntian M3x7+4Br](https://www.lcsc.com/product-detail/C39675863.html) : good for 1.27mm B2B with 0.8 mm thick PCBs

# Enclosures
## Extruded aluminium
size width 106 mm, height 55 mm is popular
* [length 100 mm](https://nl.aliexpress.com/item/1005007731109547.html)
* [length 150 mm](https://nl.aliexpress.com/item/1005008727122160.html)

## JLCMC
see [Aluminum-Box](https://jlcmc.com/product/U01/Aluminum-Box)
* [K19-5423-H6-L80](https://jlcmc.com/product/b/U01/BR9198/aluminum-box-jlc-54-23-80-monolithic)
  * PCB 51 mm wide, 2 PCB slots, Monolithic 54mm*23mm*80mm
  * 2x M3-screws
  * 1.4 mm wall thickness
  * 12.40 mm inter PCB distance, 2mm above top PCB, 2mm below bottom PCB
* [K13-5021-H7-L80](https://jlcmc.com/product/b/U01/BR9249/aluminum-box-jlc-50-21-80-monolithic)
  * PCB 47.5mm wide, 2 PCB slots, Monolithic 50mm*21mm
  * 4x M2-screws
  * 1.3 mm wall thickness
  * 11.20 mm inter PCB distance, 2.80 mm above top PCB, 2.80 mm below bottom PCB
* [K12-5020-H7-L80](https://jlcmc.com/product/b/U01/BR9219/aluminum-box-jlc-50-20-80mm-split)
  * PCB 47.5 mm wide, 2 PCB slots, Split 50mm*20mm (only held together by front- and back panel)
  * wall thickness only 1.1 mm
  * M2 screws
* [K9-4423-H7-L65](https://jlcmc.com/product/b/U01/BR9220/aluminum-box-jlc-44-23-65-monolithic)
  * PCB 40 mm wide, 1 PCB slot, Monolithic 44mm*23mm*65mm
  * 15.50 mm from top of PCB to "ceiling" inside housing
  * only 1 slot, so mounting of top PCB can be freely chosen to match mating height of board-to-board connector.
