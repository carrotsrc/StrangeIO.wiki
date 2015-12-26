StrangeIO wants to run as fast as it can, so it's best to suspend Pulseaudio (if you run it) and interface directly with the driver.

## Configuring a virtual device

ALSA splits all the sound cards on the system into _cards_ and _devices_ (and _subdevices_).  On most modern GNU/Linux systems the **default** device is Pulseaudio which we don't want to use but we also don't want to unhook that -- just work around it -- so we want to create a virtual device which hooks into a specific hardware card's playback device.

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

Your output will likely look different. The important part is the card we found earlier (PCH) is the card number 1, so we know the card and device we're going to be using is `hw:1,0` -- this will likely be different numbers on your system.

You can see more information by checking the device's info file. We want the _playback_ device (pcm0p), not the _capture_ device (pcm0c):

    cat /proc/asound/card1/pcm0p/info
    card: 1
    device: 0
    subdevice: 0
    stream: PLAYBACK
    id: ALC3227 Analog
    name: ALC3227 Analog
    subname: subdevice #0
    class: 0
    subclass: 0
    subdevices_count: 1
    subdevices_avail: 1

This will look similar with details of your own hardware

### Creating virtual device
We have enough information to create the virtual PCM (Pulse Code Modulation) device. If you don't have the file `~/.asoundrc` in your home directory, create it otherwise continue to edit by adding the following device:

    pcm.strangeio {
        type plug
        slave {
            pcm "hw:1,0"
        }
    }

Replacing the `hw:1,0` with whatever card and device you will be using. Finally restart ALSA using:

    alsactl restore

(You will probably have to elevate yourself with `sudo`).

If all went to plan, there should be a new virtual device hooked up to the card and playback device. You can check to see if the settings worked by using:

    speaker-test -Dstrangeio -c2

Because the configuration is in the `.asoundrc` file in your home directory, this device will always be available when you log in with your account.

## Notes

### Suspending and Resuming Pulseaudio

When you're using the device directly you can manually suspend Pulseadio using the command:

    pacmd suspend true

And resuming it with the command:

    pacmd suspend false
