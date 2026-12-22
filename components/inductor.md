# Measurements
* [Measuring inductor saturation](http://www.vk2zay.net/article/200)
* A simulation model (Rs, L, C) can be derived by measurements according to [NFC-antenna design](../circuits/NFC-antenna_design/NFC-impedance-matching.ipynb)
* Measure Q-factor with a network analyzer
  * Use the shunt method
  * Use NanoVNASaver and make it show "S21 R+jX Series"

# Selection for low losses
Use Wuerth Red-Expert Power Inductor : Losses calculator.
* f=13.56MHz
* Duty cycle = 0.5
* I<sub>L_AVG</sub> = 0.7A
* ΔI<sub>L</sub> = 0.15A
Then go to the P<sub>TOT</sub>-column and reduce maximum value until less than 100 items are left.  After that, you can sort that column from low to high to find the best inductor.

# Signal inductor
## Air core inductor (Q > 100 @100MHz)
Air core inductors have higher Q (about x2) than ceramic inductors of the same value.

### Size 4248 (4.2x4.8mm) : 22 nH ≤ L ≤ 150 nH
* Wuerth WE-CAIR : 4248 : 100 nH, 120 nH, ~~150nH~~
* XR XRSMS1812 (JLCPCB) : 22 nH to 150 nH
* [Sunltech SCA1812H](https://www.lcsc.com/datasheet/C5178936.pdf) (JLCPCB) : 100nH, ~~120nH~~ (exists, but NA at JLCPCB), 150nH
* [Abracon AIAC-1812](https://abracon.com/Magnetics/chips/AIAC-1812.pdf): 100nH, 120nH, ~~150nH~~
* [Bourns AC4842R](https://www.bourns.com/docs/product-datasheets/ac4842r.pdf) : ≤ 150nH
* [Walsin LSI293A](https://www.passivecomponent.com/wp-content/uploads/inductor/LSI293A.pdf) : ≤ 120nH
* [Coilcraft 1812SMS](https://www.coilcraft.com/getmedia/c6fe1f83-b176-469d-a071-e2edb068fef2/midi.pdf) : ≤ 150nH

### Size 5910
* [Bourns AC1060R](https://www.bourns.com/docs/product-datasheets/ac1060r.pdf?sfvrsn=5f802cf6_3) (Mouser, Digikey)
* Wuerth WE-CAIR 5910
* Coilcraft 132-XXSM (Mouser)

### each value has different size
* Coilcraft 1515SQ, 2222SQ, 2929SQ Series (Mouser)
* Sunltech SCA1515H, SCA2222H, SCA2929H (JLCPCB)
* Walsin LSQ1515A, LSQ2222A, LSQ2929A

### Other sizes
* Abracon AIAC-4125C (Mouser, Digikey)

## Ceramic-core inductor
* Non-magnetic properties (µ_r=1).  Its main purpose is to provide a form for the coil.
* Ceramic has a very low thermal coefficient of expansion. 
* high inductance stability over the operating temperature ranges.  Use ceramic for RF signal inductors (oscillators)
* higher Q (lower core losses).

For RF applications, Rdc is much less important.  At higher frequencies, the core losses will exceed the Rdc losses.

### 1008-size (2520 metric) : 3.9 nH to 10 µH
Compare for Q with 1210 size, but most of the time, the difference is small.

* Guangdong Fenghua FHW1008UC
  * FHW1008UC1R8JGT : 1.8 µH, 160 MHz SRF, 2.8 ohm Rdc, Q = 28 @ 50 MHz
  * FHW1008UC6R8 : 6.8 µH, 50 MHz SRF, 8.20 ohm Rdc, Q > 18 @ 7.9 MHz
* MYX MWI1008UC
* Abracon AISC-1008 : LCSC
* Laird IWC1008
* Wuerth WE-KI 1008

### 1210-size (3225 metric) : 3.9 nH to 10 µH
Compare for Q with 1008 size, but most of the time, the difference is small.

* APV AHW3225C
  * AHW3225C-6R8JTF : 6.8 µH, 40 MHz SRF, 9.0 ohm Rdc, Q = 15 @ 7.9 MHz
* **FH FHW1210HC**
  * FH FHW1210HC1R8JGT : 1.8 µH, 160 MHz SRF, 2.25 ohm Rdc, Q = 30 @ 50 MHz
  * FHW1210HC6R8JGT : 6.8 µH, 55 MHz SRF, 8.0 ohm Rdc, Q > 20 @ 7.9 MHz
* MYX MWI1210UC
  * MWI1210UC6R8JST-HF : 6.8 µH, 40 MHz SRF, 9.0 ohm Rdc, Q = 15 @ 7.9 MHz

## Carbonyl Iron Powder
* inherent air gap through coating of the iron particles
  * soft saturation
  * lower permeability
* better temperature stability than ferrite

# RFC (radio frequency choke)
J.J.Carr: Secrets of RF Circuit Design :
* <10MHz : 2.5mH
* 10MHz → 30MHz : 1mH
* 30MHz → 100MHz : 100µH
* 100MHz → 300MHz : 10µH

These values are not critical and are given only as guidelines. Although it might be a bit tricky to get a 1 mH RFC to operate well at 100 MHz, there is no really hard boundary for these bands.

* Bourns CPW3230A
* muRata LQW32FT
  * Murata LQW32FT470M0HL : FIXED IND 47uH 300mA 900mΩ 1210 (LCSC C907956)
* KOHERelec ACMA3225POC-470M : 47 µH, 0.9 Ω, 300 mA, SRF = 30 MHz (LCSC C42408080, not available at JLCPCB)
* TDK ADL3225V-470MT-TL000

* Ferrite inductors are better for higher power handling.
* might be suitable for use in EMC filters.

## Toroidal cores
Applications of ferrite cores: EMI suppression, RF transformers

* Type 43 :
  * inductors up to 1MHz (tested)
  * EMI suppression 20MHz - 250MHz (Fair-Rite data sheet)
* Type 61 :
  * inductors up to 20MHz (tested)
* Type 67 :
  * inductors up to 75MHz (tested)
* [Wire length calculator](http://www.calculatoredge.com/electronics/coilwinding.htm#toroid)
  
## 1008-size (2520 metric) : 120 nH to 220 µH
* FH FHW1008IF
  * FHW1008IF6R8 : 6.8 µH, 35 MHz SRF, 2.00 ohm Rdc, Q > 12 @ 7.96 MHz
* MYX MWI1008IF

## 1210-size (3225 metric) : 120 nH to 560 µH
* APV AHW3225F
  * AHW3225F-6R8 : 6.8 µH, 35 MHz SRF, 1.5 ohm Rdc
* FH FHW1210IF
  * FHW1210IF6R8 : 6.8 µH, 35 MHz SRF, 1.5 ohm Rdc, Q > 12 @ 7.9 MHz
* MYX MWI1210IF
  * MWI1210IF6R8 : 6.8 µH, 35 MHz SRF, 1.5 ohm Rdc

# Ferrite beads
[Shall We Use a Ferrite Bead in Power Rail or Not? | Explained by Eric Bogatin](https://youtu.be/HaLMjVkKYMw?t=267):
* Do not place ferrite bead in series with power supply!  Power rail droop: The voltage across the inductor (dI/dt) by switching will cause a voltage drop and every other device on that power rail will see it.  You can only do it when you place the feedback loop after the ferrite bead (WE ANP0022).  This LC-filter causes a phase shift and can cause instability.
* When placing ferrite beads in signal lines, always check the inductance (e.g. at 10 MHz).  Most ferrite beads are still mostly inductive at 10 MHz.  Better still, put it in the component value together with the impedance at 100 MHz: e.g. 1.8 µH/120E
* Application 1 : If board is a source of noise to analog IC.  Make LC-filter to power the analog chip.
* Application 2 : If the chip is a source of noise.  Make a CL-filter to power the noisy chip.
* **Don't use ferrite bead above 20% to 30% of its rated current.**  It will saturate and loose its impedance.
* When using in multiple stage filters for DCDC converters, put the real inductors closest to the switching converter and ferrite beads further away (WE ANP0044).
* ferrite beads are vulnerable to surge currents.  Be careful when placing them on power input lines.

Trilogy of inductors, section "applications" explains where to use what ferrite bead.  The older version of the book on archive.org shows which component values to use.

## Low current power rails and analog signals
* WE 742792662 : 0603, 1kOhm, 100MHz, 830mA, 300mohm (LCSC C304312)
  * unsuitable for fast edges : 4.8µH at 5MHz, 3.7µH at 10MHz : this really distorts the signal
  * use on low current power rails for analog signals

## Digital signals
* Find the clock frequency of the signal and use a choke with a high CM-impedance and low DM-impedance at that frequency.
* 100MHz, 100ohm
  * TDK MPZ1608S121ATA
  * Samsung CIS10P121AC
  * Fair-Rite 2506031217Y2

## Medium current, for power rails
* WE 742792625 : 0603, 100ohm, 100MHz, 2.0A, 50mohm
* WE 742792651 : 0603, 600ohm, 100MHz, 1.0A, 50mohm 
  * (used on [WE's Filter Stick USB2.0](https://www.we-online.com/en/components/products/EMC_FILTER_BAGS_STICKS_USB_2_0_TYPA_FILTERSTICK))
  * probably under-rated : at 0A : 89ohm at 10MHz, at 1A: 5ohm at 10MHz
* Fair-Rite 2512061217Y5 : 1206
* Laird HI1206P121R-10 : 1206
* Pulse PE-1206PFB121ST : 1206

## High current, for power rails (1812)
* HI1812V101R-10 Laird
* 2518121217Y6 Fair-Rite
* JLCPCB C2894325

# Common mode chokes
## Basics
* [Parallel coupled inductors](https://www.translatorscafe.com/unit-converter/en-US/calculator/mutual-inductance-parallel/)
  * Inductance of the two coupled inductors in parallel equals the individual inductances, but you have twice the current carrying capability: [LTSpice](../circuits/CM-choke/coupledInductors.asc)
  * Inductance of two equal uncoupled inductors in parallel is half of the individual inductances.

## Hi-speed data
* WE 744232222, 1206, 2200ohm (3MHz - 300MHz) : USB 2.0
* WE 744233900, 0805, 90ohm, 131nH, JLCPCB C54888
* WE 744232090, 1206, 90ohm, 111nH, JLCPCB C131487

## Use as transformer
It might be better to use a LAN pulse transformer instead for that purpose.  It's cheaper, has a wider bandwidth and is the same size.

### 1812 (4.5 x 3.2mm)
* 1 MHz - 100MHz for 50 ohm systems : 22 µH, 3 kOhm @ 100 MHz
  * WE 744235220
  * LCSC C6364839 : €0.20
  * LCSC C49241520 : €0.14

## Medium current LF
9.2x6.0mm, 250µH, 1.2A (dT=40°C), 130mOhm (per coil), 1-70MHz (Z>1Kohm)

* WE 744224 (€4.32 Sinnuss.nl)
* YJYCOIN YLCM0905C-251T (JLCPCB C5137118)
* SXN(Shun Xiang Nuo Elec) SMCM090605-251 (JLCPCB C1692755)
* Sunltech Tech SMW9050S251ZTT (JLCPCB C878358)
* PROD Tech PSCLAQ0905-251Y (JLCPCB C2829004)

## High current LF
* 7x6mm is a common size (Pulse, Bourns, Wuerth)
* 9x7mm is also popular
* 12x10.8mm and 12x11mm are popular sizes

# Pulse transformers (LAN)
* 100 Mbps, 1 Gbps : 350 µH
* 2.5G to 5G : 120 µH to 180 µH

## non-PoE
* TDK ALT4532M-201-T001 (JLCPCB C2845101) : €0.71
* Wuerth 74930000, 74930030
* Pulse TC5G00, TC2G00, TC1G00
* CND-Tek GA050G00 (LCSC C41425875) : 240µH, €0.05
* Bourns SM453230-181N7Y (not fully footprint compatible)
* ~~LCSC C51018454 : 350µH, €0.10~~ : mirrored footprint, not compatible with TDK ALT4532M-201-T001

## PoE
* Bourns SM453230-231N7YP (not fully footprint compatible)
* Pulse : TC1G00P, TC5G00P

# Power inductor
## Materials
### Ferrite
< 0.5 T, hard saturation
* MnZn < 500 kHz
* NiZn < 1 MHz

### Carbonyl Iron Powder (CIP)
* < 1 T, soft saturation
* higher frequencies

7x7mm, 7x6.6mm is a common size for power inductors

| Value [µH] | Saturation current [A] | Size [mm x mm] | DC-resistance [ohm] | Type |
|------------|--------------------|------|---------------|------|
| 3.3 | 4.5 | 7 x 7 x 4 | 17.2m | WE 744311330, LCSC C167219 |
| 10 | 1.5A → 3.5A | 4.0x4.0 (1616) | <0.5 | LCSC C167879 <br/>Tai Tech HPC 4018NF-100M<br/>Abracon ASPI-4030S-100M-T |
| 33 | 2.5A | 7x6.6mm | 0.31 | LCSC C177245|

