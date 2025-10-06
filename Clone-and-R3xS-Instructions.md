# Instructions For GameConsole and Clone Units

## GameConsole Devices

For **R33S/R35S/R36S** devices, there will be overlays in the [mipi-panel-overlays](https://github.com/RetroGFX/mipi-panel-overlays) repo. These units are pretty straight forward. NOTE: If your joysticks do not work once the device starts, the toggle must be flipped in the ES settings for R36S.

1. Create a folder on the root of your UnofficialOS SD card named `overlays`.
2. Download the right overlay for your device, and rename it to `mipi-panel.dtbo`, and place it in `overlays`.
3. Boot your device.
4. After install is complete, flip the switch in the EmulationStation settings that says `Device is R36S`. (Without this option, the R33S .dtb will be loaded by default, and the sticks will have issues.) UnofficialOS will reboot with the right .dtb loaded from that point on.  

## K36 And Clone Devices

For the **K36 and CLONE** devices an edit of the boot.ini file is required due to issues with detection. **Please be aware that the boot.ini WILL GET RESET when updating, either manually or OTA, and will require these steps to be followed again.** Also, these units have a tool that will create the needed overlay for your device. This overlay will handle the panel, audio, and analog sticks. NOTE: **IF YOUR DEVICE IS A MY MINI** you can download the needed [mipi-panel.dtbo here](https://github.com/RetroGFX/mipi-panel-overlays/tree/main/My-Mini). 

### Editing the boot.ini

1. Flash the image like normal to your sd card.
2. Before removing the sd, go into the `UNOFFICIALOS` partition, and open the boot.ini with a text editor.
3. Find this section in the boot.ini:
``` bash linenums="1"
if test ${hwrev} = 'g350'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-batlexp-g350.dtb
#  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone.dtb
#  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone-v2.dtb
elif test ${hwrev} = 'r33s'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-gameconsole-r33s.dtb
elif test ${hwrev} = 'xumini'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-magicx-xu-mini-m.dtb 
fi
```
4. **Comment out** the `rk3326-batlexp-g350.dtb` line with a `#` at the beginning of the line, and **uncomment** the `rk3326-k36-clone.dtb` by removing the `#` so it looks like this:
``` bash linenums="1"
if test ${hwrev} = 'g350'; then
#  load mmc 1:1 ${dtb_loadaddr} rk3326-batlexp-g350.dtb
  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone.dtb
#  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone-v2.dtb
elif test ${hwrev} = 'r33s'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-gameconsole-r33s.dtb
elif test ${hwrev} = 'xumini'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-magicx-xu-mini-m.dtb 
fi
```
5. Proceed to the overlay setup.

### Overlay Setup

1. Go to the [UnofficialOS webtool](https://overlays.unofficialos.org/) and upload your stock dtb. That's the dtb that came with the original OS when you first bought the unit. It'll be on your stock SD card, and you can plug that into your computer.
2. Use the checkboxes for audio, sticks and rotation if needed. You will have to test with a normal overlay first to know if these steps are needed or not ([MyMini overlay can be found here](https://github.com/RetroGFX/mipi-panel-overlays/tree/main/My-Mini)).
3. The webtool takes in that stock dtb file and will generate an overlay.
4. On your SD card, go to the `UNOFFICIALOS` partition and create a folder called `overlays` and place the mipi-panel.dtbo in the overlays folder.
5. Boot your device.

## Clone Devices With Audio Issues

There is a few devices that have issues with the audio, whether they use the `invert headphone detection` checkbox on the webtool or not. This is due to some boards having reversed polarity that conflicts with the device quirks on the unit. The way to know for sure if your unit has this issue is by:

1. Trying the webtool overlay twice, with the `invert headphone detection` checkbox checked and unchecked.
2. Speakers only work with the headphones plugged in, or after plugging them in and unplugging them.

The solution to this is described below. I suggest having the 2 inverted and uninverted overlays ready to try once these steps are completed.

1. Insert sd card into your PC, and go to the partition with the overlays folder, labeled `UNOFFICIALOS`.
2. Open the boot.ini with a text editor and find this section:
``` bash linenums="1"
if test ${hwrev} = 'g350'; then
#  load mmc 1:1 ${dtb_loadaddr} rk3326-batlexp-g350.dtb
  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone.dtb
#  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone-v2.dtb
elif test ${hwrev} = 'r33s'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-gameconsole-r33s.dtb
elif test ${hwrev} = 'xumini'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-magicx-xu-mini-m.dtb 
fi
```
3. **Comment out** the `rk3326-k36-clone.dtb` line with a `#` at the beginning of the line, and **uncomment** the `rk3326-k36-clone-v2.dtb` by removing the `#` so it looks like this:
``` bash linenums="1"
if test ${hwrev} = 'k36'; then
#  load mmc 1:1 ${dtb_loadaddr} rk3326-batlexp-g350.dtb
#  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone.dtb
  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone-v2.dtb
elif test ${hwrev} = 'r33s'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-gameconsole-r33s.dtb
elif test ${hwrev} = 'xumini'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-magicx-xu-mini-m.dtb 
fi
```
4. Boot the device with one of the overlays and test your audio. Also check that under `START/System Settings/System Information` your device says **Game Console K36 V2**
5. If there still isn't audio, try the other overlay, one should work fine now. 

### Known Affected Units

1. Batman clones (T16Max, S600, H50Pro)
2. R36S clone
3. R36 Ultra

There may be more, but these are the known devices so far.