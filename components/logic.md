# Level translation
* 74LV1T34 : 
  * has lower input voltage thresholds to allow for level conversion
  * requires less external components than the 74LVC1T45 (dual power supply), but will need series resistors at input to avoid latch-up when not powered.
  * single direction
  * push-pull output (allows for much faster operation than open drain logic.)
  * single power supply.
  * can be quite fast, add source termination resistor

* 74LVC1T45 : 
  * dual supply (VCCA and VCCB from 1.2 V to 5.5 V) : "no precautions" to take when one of the two VCCs not powered.
  * convert from 1.2 V to 5.5 V or vice versa
  * direction bit
  * > 50 Mbps, so much faster than open-drain logic
  * design trick : secondary voltage can be sensed & fed by ideal-diode-OR-ing the UART signals, which are high at the IO-voltage most of the time.  Catches two birds with one stone : IO-voltage is auto-sensed **and** supplied
  * can be quite fast, add source termination resistor

* 74LVC2T45 : 
  * the dual channel version of the 1T45
  * only 1 direction pin.  Both channels share the same direction