StrangeIO wants to run as fast as it can, so it's best to suspend Pulseaudio and interface directly with the driver.

## Configuring a virtual device

ALSA splits all the sound cards on the system into _cards_ and _devices_.  On most modern GNU/Linux systems the **default** device is Pulseaudio which we don't want to use but we also don't want to unhook that -- just work around it -- so we want to create a virtual device which hooks into a specific hardware card's playback device.

### Find the Card and Device

First we need to know which card outputs to the speakers:

    aplay --list-pcms
    [...]
    front:CARD=PCH,DEV=0
        HDA Intel PCH, ALC3227 Analog
        Front speakers
    [...]

This is what we're interested in - the PCH card sends the signal to the speakers through device 0 (DEV=0). However, we don't know what the card number is, so we look at the file listing the ALSA cards:

    cat /proc/asound/cards
    0 [HDMI           ]: HDA-Intel - HDA Intel HDMI
                          HDA Intel HDMI at 0xc3210000 irq 49
    1 [PCH            ]: HDA-Intel - HDA Intel PCH
                          HDA Intel PCH at 0xc3214000 irq 48

Your output will likely look different. The important part is the card we found earlier (PCH) is the card number 1, so we know the card and device we're going to be using is `hw:1,0`.

### Creating virtual device

