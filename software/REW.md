Be sure to checkout AudMeS as a simpler and more stable alternative to REW.

# Versions
* REW_linux_no_jre_5_31_3 : doesn't run (correct java jre needs to be installed.  Who still has java jre installed in 2026?)
* REW_linux_AMD64_5_40_beta_154-api : 
  * not stable.  Sometimes says "unable to select the device because little endian is not supported on 48 kHz" and sometimes works just fine.
  * make sure the OS's audio settings window is not open when clicking "Preferences" in REW.  

# Hardware setup
The laptop generates a lot of noise on the output channels.  It helps a lot to connect an 100nF capacitor from left and right output to ground to filter out high frequency noise.

1. In absence of this filter, a standard Nedis CAGB22150K02 audio splitter cable can be used.
2. Do not direct connect audio from speaker to mic input.  Always use AC-coupling with capacitor of at least 10 µF (to put the corner frequency < 10 Hz). MIC-input is more positive than speaker output.

# Software Setup
Preferences > Soundcard > Soundcard Calibration > Calbrate Soundcard...
1. Select output device : PCM default
2. Output : L
3. Select input device : Default Device
4. Input : R
5. Set output level at 50%
6. Tune the mic input level to about the same level, which will likely be around 20-25% or so.

# Measurements
## Frequency Response
1. Select "Measure"
2. Select "SPL"
3. Set start and end frequency
4. Check the levels.  -6dBFS on the input is a good compromise between distortion and noise floor.  Adjust the mic level if needed.

## Stepped sine
1. Open RTA window and select "Stepped sine"

# Reference
* [#413 Your PC Soundcard is an Oscilloscope, a Signal Generator, and a Spectrum Analyzer (Arta, REW)](https://youtu.be/dX0QkL8xMmE)
* [LieBtrau's SoftwareModem tests](https://github.com/LieBtrau/digital-walkie-talkie/tree/master/SoftwareModem)