# Audacity
## Record desktop audio
[Recording desktop audio](https://www.audacityteam.org/manual/recording-desktop-audio/), select "Linux" tab
1. `sudo apt install pavucontrol`
2. In Audacity → Audio Setup
  * set Host to **ALSA**
  * set Recording Device to **pulse**
  * Click on the microphone and select "Silent Monitoring"
3. Open Pavucontrol : In the Capture from dropdown next to Audacity, select the Monitor of entry for the device the application you want to record plays through, typically **Monitor of Built-in Audio Analog Stereo**.  This will only be visible when microphone monitoring is active in Audacity.
4. Start playback in the application you want to record.
5. Drag the volume slider on the Recording tab until Audacity’s meter peaks below 0 dB. Around −6 dB is a good level.
6. Close `pavucontrol`
7. Audacity : disable "Silent Monitoring", or the recording feeds back into itself.

# AudMeS
already in Ubuntu package manager

# Pipewire
@DEFAULT_AUDIO_SINK@ and @DEFAULT_AUDIO_SOURCE@ will changeover to internal speaker/mic when the 3.5mm TRRS-jack is removed.

## Read audio volume
The following settings have been found (audio-sink is speaker output, audio-source is mic input):
```
$ wpctl get-volume @DEFAULT_AUDIO_SINK@   
Volume: 0.50
$ wpctl get-volume @DEFAULT_AUDIO_SOURCE@
Volume: 0.21
```

## Set audio volume
```
$ wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.50
$ wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 0.21
```

# PulseAudio (legacy)
## Read audio volume
```
$ pactl get-sink-volume alsa_output.pci-0000_00_1f.3.analog-stereo
Volume: front-left: 29417 /  45% / -20.87 dB,   front-right: 29417 /  45% / -20.87 dB
        balance 0.00
$ pactl get-source-volume alsa_input.pci-0000_00_1f.3.analog-stereo
Volume: front-left: 15267 /  23% / -37.96 dB,   front-right: 15267 /  23% / -37.96 dB
        balance 0.00
```

## Set audio volume
```
$ pactl set-sink-volume alsa_output.pci-0000_00_1f.3.analog-stereo 51%
$ pactl set-source-volume alsa_input.pci-0000_00_1f.3.analog-stereo 32%
```

# Alsa
## Disable Microphone AGC
Run alsamixer, press F6 to select your device, then F5 to show all controls; double-click "Auto Gain Control" to toggle it off and set levels to 0 dB.