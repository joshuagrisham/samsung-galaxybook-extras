# Samsung Galaxy Book Extras

The [samsung-galaxybook](https://docs.kernel.org/admin-guide/laptops/samsung-galaxybook.html) x86 Platform driver has now been moved to Linux Mainline starting with version 6.15.

- Kernel documentation page: [Samsung Galaxy Book Driver](https://docs.kernel.org/admin-guide/laptops/samsung-galaxybook.html)
- Mainline source: [drivers/platform/x86/samsung-galaxybook.c](https://web.git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/platform/x86/samsung-galaxybook.c)

The module can be used with any kernel version starting 6.14.0 and higher. If you build it yourself, you will need to ensure that all required dependencies are selected; see [SAMSUNG_GALAXYBOOK config](https://web.git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/platform/x86/Kconfig?id=7cdabafc001202de9984f22c973305f424e0a8b7#n792) for details (at least as of 6.15-rc1) and can build the driver either in-tree of your 6.14+ source or out-of-tree using the approperiate headers.

Should you wish to use the driver with a kernel version <= `6.13.x`, there is a [pre-6.14](https://github.com/joshuagrisham/samsung-galaxybook-extras/tree/pre-6.14) branch in this repository which provides the latest copy of the original protytope and additional instructions for how to build and use it.

### If the driver does not seem to load or do anything

- Use the driver that comes with your kernel (6.15 or newer) instead of building it yourself, if you can.
- Remove any `acpi_osi=` options from your kernel command line. They can hide the Samsung device from Linux ([#68](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/68)).
- Check that your device has one of the supported IDs, for example using `ls /sys/bus/acpi/devices/ | grep SAM`.

## Reporting issues

Additional changes are not planned to the driver from this repository, but instead I will focus only on adding additional devices and fixing issues in the mainline driver.

You are welcome to create an issue in this repository with a problem or just a general question if you like and I will try to respond whenever I am able to do so; otherwise, the official channels can be used: for bugs with the platform driver itself, submit them in [Bugzilla](https://bugzilla.kernel.org/) under the product [Platform Specific/Hardware](https://bugzilla.kernel.org/describecomponents.cgi?product=Platform%20Specific%2FHardware) and component [x86-64](https://bugzilla.kernel.org/buglist.cgi?component=x86-64&product=Platform%20Specific%2FHardware&resolution=---). You can also utilize the bug-reporting services provided by your distrubtion of choice, as well as turn to the [platform-driver-x86 mailing list](https://lore.kernel.org/platform-driver-x86/) for any detailed technical questions and support.

## Additional features not covered by this driver

### Keyboard hotkey issues

Most of the relevant keyboard hotkeys should now be handled by the platform driver itself (see the above-linked driver documentation for more information on this).

Several of the other keyboard hotkey events have various "issues"; I have submitted a patch to help filter out these problematic keys as part of [systemd's 60-keyboard.hwdb](https://github.com/systemd/systemd/blob/be1f90d97fb1295247aed6bd1286ebcd42408c30/hwdb.d/60-keyboard.hwdb#L1918-L1929), so as long as you use a recent version of `systemd` which includes these changes then you should hopefully not have these problems (e.g. the Settings key indefinitely spamming `±` (plus-minus sign) after the first time you press it, etc).

Otherwise, you can manually add these rules yourself using the provided [61-keyboard-samsung-galaxybook.hwdb](./61-keyboard-samsung-galaxybook.hwdb) like in the below example:

```sh
sudo cp 61-keyboard-samsung-galaxybook.hwdb /etc/udev/hwdb.d/
sudo systemd-hwdb update
sudo udevadm trigger
```

### Sound from the speakers (enabling speaker amps)

On most of these devices, the speaker amps are not enabled by default and need support in the kernel's sound driver. There are two different types of hardware, so first find your subsystem ID:

```sh
grep Subsystem /proc/asound/card*/codec*
```

| Type | Typical models | Kernel support |
| --- | --- | --- |
| Amps that are part of the ALC298 codec | Galaxy Book2 Pro, Book3 Pro, Book3 Ultra | 6.11.3 and newer, more IDs added since |
| Separate MAX98390 amps | Galaxy Book4 Pro and Ultra, Book5 Pro, Book2 Pro SE | 7.5 and newer |

In both cases, the ID of your device must also be in the `alc269_fixup_tbl` quirk table in [alc269.c](https://web.git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/sound/hda/codecs/realtek/alc269.c). If it is not there, then you can test if one of the existing models works, and we can get your ID added.

#### Models with ALC298 amps

Most of these devices use Sound Open Firmware (SOF). Check this with `lsmod | grep snd_sof`; if there is any output, then set the model like this:

```sh
# Force using alc298-samsung-amp-v2-2-amps model
sudo tee /etc/modprobe.d/audio-fix.conf <<< 'options snd-sof-intel-hda-generic hda_model=alc298-samsung-amp-v2-2-amps'

# OR, force using alc298-samsung-amp-v2-4-amps model
sudo tee /etc/modprobe.d/audio-fix.conf <<< 'options snd-sof-intel-hda-generic hda_model=alc298-samsung-amp-v2-4-amps'
```

Only if you do **not** use SOF, use `options snd-hda-intel model=...` with the same model names instead. This option has no effect when SOF is used (thanks to [@PsychoPunkSage](https://github.com/PsychoPunkSage) for finding this in [#90](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/90)). If `modinfo snd-sof-intel-hda-generic` does not list `hda_model`, then your kernel is too old for this test.

Choose the 2 amp or 4 amp version depending on if your device has 2 or 4 speakers. Then power off your device completely, wait at least a few seconds, power it on again, and see if you are getting sound from the speakers.

If the speakers are now working, then your device ID can be added to the quirk table to use that specific model name (feel free to submit an issue here, or in Bugzilla under Drivers/Sound). Once that change is part of your kernel, you can remove `/etc/modprobe.d/audio-fix.conf`.

If you still do not have sound from the speakers, there is a LOT more information in [thesofproject/linux#4055](https://github.com/thesofproject/linux/issues/4055), including the recommendations from [my own comment from 13 September 2024](https://github.com/thesofproject/linux/issues/4055#issuecomment-2349301491). The original patch which added these models can be found [here](https://lore.kernel.org/linux-sound/20240909193000.838815-1-josh@joshuagrisham.com/).

#### Models with MAX98390 amps

The models and verb scripts for ALC298 amps do nothing on these devices, as the amps are separate chips which are connected using I2C. You have this type if `ls /sys/bus/acpi/devices/ | grep MAX98390` gives any output.

- Kernel 7.5 is the first version with support, for `144d:ca08` (Book5 Pro 14") and `144d:c892` (Book4 Pro 360). See [#71](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/71) for the status of other models.
- With kernel 7.5 or newer and 4 speakers, you can test another model by using `hda_model=alc298-samsung-max98390-4-amps` in the same way as above.
- For older kernels, [@Andycodeman](https://github.com/Andycodeman) has a package which works on many of these models: [samsung-galaxy-book-linux-fixes](https://github.com/Andycodeman/samsung-galaxy-book-linux-fixes).

### Fan speed reporting

I originally included support for fan speed reporting in this driver itself. Since then, I have instead submitted a patch the ACPI core so that all fans which have the `_FST` method will attempt to report their speed using this method even if all of the other ACPI 4.0 fan methods are missing ([see here for more information](https://lore.kernel.org/linux-acpi/20250222094407.9753-1-josh@joshuagrisham.com/)).

This patch is included in version 6.15 of the kernel and works well with Samsung Galaxy Book series devices. However, many of these devices have a bug in the BIOS which will cause the `_FST` method to throw an exception and speed will still not be correctly reported by the device. The "bug" is that the method is returning a reference to the location of where the speed value can be fetched, instead of the value itself.

**Kernel 7.5 and newer can handle this bug** ([a7205960c890](https://git.kernel.org/torvalds/c/a7205960c890)), so there you should not need to patch anything. The rest of this section is only for older kernels.

I have tried to report this issue to Samsung and did in fact receive the following response back:

```text
Received: Mon, 20 Jan 2025 18:55:52 +0000 (UTC)

Dear Joshua,

Thank you for bringing this issue to our attention and for your detailed explanation. We appreciate your efforts in identifying and patching the DSDT to address the fan speed bug.

We have forwarded your findings and the suggested BIOS update to our engineering team for further investigation. We will work on resolving this issue and aim to release an update to fix the fan speed bug for the affected devices.
```

As of April 2025 I had not heard anything else, and the fan code is unchanged in the latest BIOS for my own device (`P14RGF`, from July 2026). To fix this on an older kernel, you can patch your own DSDT: find the `_FST` method of your fan device(s), wrap the value in `DerefOf()`, rebuild the DSDT, and add it as part of your kernel's boot procedure.

A few warnings before you do this:

- **Make a new patched DSDT after every BIOS update, or remove it.** The table contains memory addresses which the BIOS fills in at boot, and they can change with an update.
- If you load the table from the initramfs, then its OEM revision must be higher than the original, or the kernel will ignore it without any message. Look for `Table Upgrade` in `dmesg` to see that it worked (thanks to [@RandintN](https://github.com/RandintN) for this).
- Secure Boot usually needs to be turned off, as the kernel does not allow replacing ACPI tables when it is locked down.

Here is a diff of the fix for my own device (the NP950XED):

```diff
diff --git a/dsdt/NP950XED-dsdt.dsl b/dsdt/NP950XED-dsdt.dsl
index 58cc73d..695ad36 100644
--- a/dsdt/NP950XED-dsdt.dsl
+++ b/dsdt/NP950XED-dsdt.dsl
@@ -82328,17 +82328,17 @@ DefinitionBlock ("", "DSDT", 2, "SECCSD", "LH43STAR", 0x01072009)
                 SFST [One] = Local0
                 If ((Local0 == Zero))
                 {
                     SFST [0x02] = Local0
                 }
                 Else
                 {
                     Local0--
-                    Local1 = FANT [Local0]
+                    Local1 = DerefOf ( FANT [Local0] )
                     Local1 += 0x0A
                     SFST [0x02] = Local1
                 }
 
                 Return (SFST) /* \_SB_.PC00.LPCB.FAN0.SFST */
             }
 
             Method (_DSM, 4, Serialized)  // _DSM: Device-Specific Method
```

For my own testing, I have just built the modified AML file and added it to GRUB in exactly the same way as is documented on [ArchLinux's DSDT wiki page](https://wiki.archlinux.org/title/DSDT#Using_the_AML_with_GRUB).

### Battery missing after booting without the charger (Galaxy Book4)

On some Galaxy Book4 models, the battery and charger are missing in Linux if you turn on the laptop without the charger connected. Turning it on with the charger connected avoids this. See [#117](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/117) for the explanation and a possible fix.

### Fan stays off in the balanced profile

If the fan does not start and the device gets hot, switch to `performance` and then back to `balanced`. This has been seen after using `low-power` and after a cold boot. See [#95](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/95) for the status.

### Tablet mode and screen rotation (Galaxy Book5 360 models)

These models need Samsung's own firmware for the Intel sensor hub, which can not be included in `linux-firmware`.

1. Get the firmware file, in one of these ways:
   - **From your Windows partition:** find the `.bin` file in `/Windows/System32/DriverStore/FileRepository/ishheciextensiontemplate.inf_amd64_*/FwImage/0003/`.
   - **Without Windows:** find your model in [Samsung's download center](https://www.samsung.com/global/galaxybooks-downloadcenter/) and download "Intel Sensor Hub - Motion sensor driver". Extract the file (for example with `7zz x`) and use the `.bin` file in `IshHeciExtensionTemplate/x64/FWImage/0003/`. Do not use the one in the `IshHeci` folder, as that is the generic firmware.
2. Copy it to `/lib/firmware/intel/ish/` with the right name for your model:
   - **Galaxy Book5 Pro 360:** `ish_lnlm_053dca6a.bin`
   - **Galaxy Book5 360 (NP750QHA):** copy it twice, as `ish_lnlm_053dca6a_6552a96d_31c276c4.bin` and `ish_lnlm_053dca6a_6552a96d.bin`
3. On Ubuntu, run `sudo update-initramfs -u -k all`.
4. Reboot. `sudo dmesg | grep -i ish` should show that your file was loaded.

The numbers in the names are made from your laptop's vendor, product name and SKU. If these names do not work, this shows the ones for your laptop:

```sh
python3 - <<'EOF'
import zlib

def crc(field):
    text = open(f"/sys/class/dmi/id/{field}").read().strip().upper()
    return format(zlib.crc32(text.encode()), "08x")

v, p, s = crc("sys_vendor"), crc("product_name"), crc("product_sku")
print(f"ish_lnlm_{v}_{p}_{s}.bin")
print(f"ish_lnlm_{v}_{p}.bin")
EOF
```

This was found by [@melvyn2](https://github.com/melvyn2), who has [a full explanation here](https://dnsense.pub/posts/9-book5-sensor-hub/). [@WaveDevelops](https://github.com/WaveDevelops) has written [steps for Fedora Atomic](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/57#issuecomment-2755726041), where `/lib/firmware` can not be changed directly. The names for the NP750QHA and the way without Windows come from [@AffidavitDonda](https://github.com/AffidavitDonda), [@LucaMimmo05](https://github.com/LucaMimmo05) and [@Dilbertpd-1](https://github.com/Dilbertpd-1) in [#113](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/113).

## Additional debugging

If something is controlled by Samsung's software in Windows but not by this driver, then a trace of what Samsung's software sends is often the only way to find out how it works. Here is a guide for [how to make a trace in Windows](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/31#issuecomment-2408983829).

To see more messages from the driver itself in `dmesg`:

```sh
echo 'module samsung_galaxybook +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

TODO: Add details on how to enable ACPI tracing and/or use eBPF tracing in conjunction with this device. I have tested both options, and both work quite well, though eBPF is a much "cleaner" solution (ACPI debugging can be REALLY verbose!).

This additional debugging information might be necessary for devices which are not working as expected with this driver.
