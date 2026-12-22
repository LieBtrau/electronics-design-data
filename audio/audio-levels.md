# Audio levels
## Analogue
### Reference level
* Consumer : 0 dBV (CM108B, Tuxedo laptop)
* Headphone output on Blackview smartphone : 0.295 Vrms
* Headphone output on Blackview smartphone : 0.460 Vrms

### Nominal signal levels
#### Professional
0 VU = +4 dBu = 1.228 Vrms

#### Consumer
* Line-out level audio  = -10 dBV  = 0.316 Vrms = -7.78 dBu
* Mic level = -60 to -40 dBV 
* If Mic level on smartphone goes > -12 dB ( = around 10 mVrms), then it seems to go in another mode.  Asking for Hello Google etc.

#### Professional vs Consumer
20 * log10 (0.316/1.228) = -11.78.  So when connecting commercial grade output to professional input, it will be about 12 dB too low.

## Digital
### Alignment level
* Digital systems : -18 dBFS

## Alignment mapping
There is no fixed conversion: dBFS is a digital level and dBu an analog voltage, and the link between them is however your converters are calibrated.

### Professional 
* EBU R68 recommendation, so 0 dBu reads -18 dBFS.
* American post-production, +4 dBu = 0 VU = -20 dBFS

### Consumer
0 dBFS = 1.02 Vrms ~ 0 dBV (tested on CM108B, Tuxedo laptop)