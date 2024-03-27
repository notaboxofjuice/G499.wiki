Since I don't have a HoloLens 2 of my own, I'm going to use the official emulator to test the app and setting it up by following the official documentation ([Using the HoloLens Emulator](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-the-hololens-emulator)).

# Setup
**⚠️ The emulator uses Hyper-V, so you're going to need Windows Pro**

Make sure these are supported and enabled in BIOS:
- Hardware-assisted virtualization
- Second Level Address Translation (SLAT)
- Hardware-based Data Execution Prevention (DEP)
> They were enabled by default for me, so you're probably fine to try booting the emulator before rooting through your BIOS.

Download the latest build of the emulator from the [HoloLens 2 Emulator archive](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/hololens-emulator-archive).

⚠️ As of writing, the latest build of the emulator is not available for download on the site. Download the latest one listed (10.0.22621.1254 as of writing) and you will be prompted to update on launch. When you accept, it will download an installer named identically to the first one. **Although it has the same file name, it does not install the same version of the emulator as the installer you got from the archive.** Run this new installer to get the next version of the emulator.

> After installing and launching the next version (10.0.22621.1263) I was prompted to update to version x.1266, but when I said yes to the prompt it just downloaded the x.1263 installer again. I have not been able to find the x.1266 installer and since it only prompts for the next version in sequence I have no idea what the truly newest version of the emulator is. Hopefully the x.1263 version is good enough.

![](https://docs.google.com/drawings/d/e/2PACX-1vT472hlFCEgnYKa07NulhyL7DW_Rml8_oB_BzVu-aeD7qyGWXOvt44XVqqaxrr1DPtCRT26bnkpbB28/pub?w=496&h=263)

Once you've got it downloaded, run the emulator **with administrator privileges**. It takes a while to boot, so sit tight and do some wrist stretches.
# Deploying apps
WIP