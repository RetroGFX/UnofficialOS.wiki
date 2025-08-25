# Instructions For BatleXP, GameConsole and Clone Units

## BatleXP G350

### Swap boot.ini

For the **G350** a swap of the boot.ini file is required due to issues with detection. **Please be aware that the boot.ini WILL GET REPLACED when updating, either manually or OTA, and will require these steps to be followed again.** This is temporary and should be worked out in a future update.

1. Flash the image like normal to your sd card.
2. Download the edited [boot.ini from here](https://drive.google.com/drive/folders/18ZQ3pszxtRF6xiMtj0VkK_ic29TmCI8F?usp=drive_link) and replace the existing `boot.ini` on the root of your UnofficialOS sd card.
3. Boot your device.

### Alternative Method (Manual boot.ini Edit)

This method is useful if you don't want to download the boot.ini every time you update or flash UnofficialOS.

1. After flashing/updating UnofficialOS, open the boot.ini on the root od your sd card.
2. Delete this section in the boot.ini with a text editor:
``` bash linenums="1"
if test ${hwrev} = 'rg351v'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-k36-clone.dtb
elif test ${hwrev} = 'r33s'; then
  load mmc 1:1 ${dtb_loadaddr} rk3326-gameconsole-r33s.dtb
fi
```
3. Replace the deleted lines with this line:
``` bash linenums="1"
load mmc 1:1 ${dtb_loadaddr} rk3326-batlexp-g350.dtb
```
4. Boot your device.

## GameConsole Devices

For **R3xS** units, there will be overlays in the [mipi-panel-overlays](https://github.com/RetroGFX/mipi-panel-overlays) repo. The R3xS units are pretty straight forward. NOTE: If your joysticks do not work once the device starts, the toggle must be flipped in the ES settings for R36S.

1. Create a folder on the root of your UnofficialOS SD card named `overlays`.
2. Download the right overlay for your device, and rename it to `mipi-panel.dtbo`, and place it in `overlays`.
3. Boot your device.
4. After install is complete, flip the switch in the EmulationStation settings that says `Device is R36S`. (Without this option, the R33S .dtb will be loaded by default, and the sticks will have issues.) UnofficialOS will reboot with the right .dtb loaded from that point on.  

## K36 And Clone Devices

For **K36 and CLONE** units there's a little extra that needs to be done. 

1. Go to the [UnofficialOS webtool](https://overlays.unofficialos.org/) and commit your stock dtb. That's the dtb that came with the original OS when you first bought the unit. It'll be on your stock SD card, and you can plug that into your computer.
2. Please do not invert the sticks with the webtool until you try to calibrate the sticks with the tool on the device itself. (If this doesn't work 100%, use the webtool to invert sticks if needed).
3. The webtool takes in that stock dtb file and will generate an overlay.
4. On your UnofficialOS SD card, create a directory called `overlays` and place the file that the webtool generates in there.
5. Boot your device.

The joypad setup tool can be found under the TOOLS menu in EmulationStation.

## Clone Devices With Audio Issues

There is a few devices that have issues with the audio, whether they use the `invert headphone detection` checkbox on the webtool or not. This is due to some boards having reversed polarity that conflicts with the device quirks on the unit. The way to know for sure if your unit has this issue is by:

1. Trying the webtool overlay twice, with the `invert headphone detection` checkbox checked and unchecked.
2. Speakers only work with the headphones plugged in, or after plugging them in and unplugging them.

The solution to this is described below. I suggest having the 2 inverted and uninverted overlays ready to try once these steps are completed.

1. Insert sd card into your PC, and go to the partition with the overlays folder, labeled `UNOFFICIALOS`
2. Find the .dtb named `rk3326-k36-clone.dtb` and either **delete** it, or **rename** it, example `rk3326-k36-clone.dtb.orig`
3. **RENAME** the .dtb named `rk3326-k36-clone-v2.dtb` to `rk3326-k36-clone.dtb`
4. Boot the device with one of the overlays and test your audio. Also check that under `START/System Settings/System Information` your device says **Game Console K36 V2**
5. If there still isn't audio, try the other overlay, one should work fine now. 

### Known Affected Units

1. Batman clones (T16Max, S600, H50Pro)
2. R36S clone
3. R36 Ultra

There may be more, but these are the known devices so far.