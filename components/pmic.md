# Current monitor
## Analog output
* TI INA199x : SC-70-6
  * A (1.5%, older, less ESD protection), B (1.5%) or C (1%) grade
  * bidirectional current sense amplifier
  * 26Vmax
  * alternative Diodes ZXCT21x

# Battery Protection
[Lithium-Ion Battery Circuitry Is Simple](https://hackaday.com/2022/10/10/lithium-ion-battery-circuitry-is-simple/)
* Standard part
  * BQ29700DSER, also available from JLCPCB
  * Alternatives: 
    * Mitsumi MM3825: SON-6C package
    * Ablic S-8240A, S-8240B: SNT-6A package
    * TI BQ297xx: 6-WSON package
* AP9101CAK6-ANTRG1
  * obsolete, but still available
* DW01A : Doesn't do what it's supposed to do : 
  * [DW01A overdischarge protection](https://hackaday.io/project/182940-urban-edc-flashlight/log/201518-led-driver)
  * [ESP32 controller](https://github.com/LieBtrau/esp32-bluetooth-rc-car/tree/main/hardware/NewBrightCo_2015_Corvette)
  * Pin compatible alternative (to be tested): S-8240ADQ-M6T1U (requires charger to be connected after overdischarge event)
  * Measuring over-current by measuring voltage drop over the NMOS is not reliable.  The voltage drop is temperature dependent.

# Li-Ion Charger
* BQ25186
  * 1A I²C-controlled linear battery charger with power path and solar input support
  * MPPT for solar input
  * low quiescent current
* Microchip MCP73831T-2ACI/OT
  * 500mA charger
  * 4.2V end voltage
  * ! no Thermistor control
  * LTC4054, STC4054 and TP4057 share same pin layout.
* TI BQ21040DBVR :
  * higher Vin than MCP73831 : 28V
  * higher charge current : 0.8A
  * 10㏀ thermistor control input

# Current Sense Amplifier
* [INA226](https://jlcpcb.com/partdetail/TexasInstruments-INA226AIDGSR/C49851): 36Vmax, 10µA input leakage on analog inputs 
* [INA238AIDGSR](https://jlcpcb.com/partdetail/TexasInstruments-INA238AIDGSR/C2868250) : 85Vmax, 2.5nA input leakage on analog inputs
  * probably FFF-alternative is ISL28022

# Power Distribution Switches, Load Switch
## USB load switch
* AP22653W6 (LCSC C2158037)
  * adjustable current limit
  * slew rate controlled internally
  * reverse current blocking
  * over current, over temperature, short-circuit protections
  * positive enable logic
  * alternative : TPS2553DDBVR (LCSC C521201), AP2553, RT9728BHGE

## Ultra low power
* TPS22917
  * cheap (€0.39)
  * Vin : 1V to 5.5V
  * 2 A
  * 0.5µA Iq ON, 10 nA OFF
  * reverse current blocking
  * no input reverse polarity protection
  * output discharge
  * inrush current control

# Integrated ideal diode
## Low voltage, integrated FET
* LM66100, NID5100GW 
  * Simple and cheap
  * 1.2 V to 5.5 V
  * 1.5 A 
  * input polarity protected
  * low quiescent current (150nA @ 25 °C, 300 nA over full T-range)
  * no inrush current control

  Tie /CE low for reverse polarity protection, but allow for current flow in both directions.  When /CE is high, the device behaves like a normal ideal diode, blocking reverse current flow.

## Higher voltage, external FET(s), including OVLO
Depending on connection of external FETs: 
* 2 FETs : reverse polarity + over voltage protection 
* 1 FET : reverse polarity protection
* 1 FET : over voltage protection (but power dip will drain capacitor bank)

-Q (low gate drive version) also allows for limiting inrush current by adding external R & C.

* Diodes AP74502, TI LM74502

## Higher voltage, external FET, no OVLO
For higher voltages (>24V), but requires external N-MOSFETs (only starts at 4V):
* AP74700QW6-7
* LM74700QDBVRQ1, LM74700QDBVTQ1
* TPS65R01Q-S6TR-S
* NCV68061SNAIT1G : only -18V blocking

Be sure to read the MOSFET selection paragraph in the datasheet :
* maximum continuous Id > maximum continuous load current
* maximum Vds > highest differential voltages in the application (60 Vds preferred)
* maximum Vgs = ±20 V, or a zener must be added
* maximum body diode current > inrush current (can be > 50A for a 24V power supply and a 2 m lead!)
* (20mV/ILoad(Nominal)) ≤ Rds(ON) ≤ (50mV/ILoad(Nominal)).  Too small Rds(ON) makes it hard to detect reverse current flow.
* Vgs_th should be 2 V to 2.5 V

 NCV68061SNAIT1G can also be used for reverse polarity protection when configured correctly.  It will continue to block reverse polarity, but they will allow current to flow in both directions when the MOSFETs are turned on.  This is ideal for reverse polarity protection on battery-powered devices, where the battery current needs to flow in both directions (charging and discharging).  See [AND90146/D](https://www.onsemi.com/download/application-notes/pdf/and90146-d.pdf) for details.

## All-in-one : eFuse
### High voltage
* TPS26600
  * 4.5V - 60 V, max. 2 A
  * reverse current flow blocked
  * input reverse polarity protected
  * adjustable current limit
  * programmable UVLO
  * programmable OVLO

### Low voltage
* [LM73100](https://www.ti.com/product/LM7310/part-details/LM73100RPWR)
  * Input voltage : 2.7V to 23V
  * reverse current flow blocked
  * input reverse polarity protected
  * inrush current protection
  * input UVLO
  * input OVLO
  * Not suitable for battery applications (high quiescent current)

For zero Iq : LM74610-Q1 Zero IQ Reverse Polarity Protection Smart Diode Controller
* not ground referenced
* will temporarily turn mosfet off to recharge capacitor.  So the output voltage will drop during this time.
* at low currents (<1mA), the NMOS will not turn on. 
* expensive (€1.50)

# LED Driver
## 16-channels
4.4mm wide TSSOP-24 package, 16 outputs, max. 5.5V, serializable via SPI
* ST STP16CPC26XTR
* TI TLC5928PWPR (with LED error detection)
* TI TLC59282DBQR (many at JLCPCB)
* Sunmoon SM16306S, JLCPCB C2830324 (€0.07/pce)

## 2-terminal Linear LED driver
* OnSemi NSI450xxx series : 45V
* Diodes AL5809