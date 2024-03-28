Since I don't have a HoloLens 2 of my own, I'm going to use the official emulator to test the app and setting it up by following the official documentation ([Using the HoloLens Emulator](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-the-hololens-emulator)).

# Setup
**⚠️ The emulator uses Hyper-V, so you're going to need Windows Pro**

Make sure these are supported and enabled in BIOS:
- Hardware-assisted virtualization
- Second Level Address Translation (SLAT)
- Hardware-based Data Execution Prevention (DEP)
> They were enabled by default for me, so you're probably fine to try booting the emulator before rooting through your BIOS.

Download the latest build of the emulator from the [HoloLens 2 Emulator archive](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/hololens-emulator-archive).

⚠️ As of writing, the latest build of the emulator is not available for download on the site. Download the latest one listed (10.0.22621.1254 as of writing) and you will be prompted to update on launch. When you accept, it will download an installer named identically to the first one. **Although it has the same file name, it does not install the same version of the emulator as the installer you got from the archive.** Run this new installer to get the latest version of the emulator.

![](https://docs.google.com/drawings/d/e/2PACX-1vT472hlFCEgnYKa07NulhyL7DW_Rml8_oB_BzVu-aeD7qyGWXOvt44XVqqaxrr1DPtCRT26bnkpbB28/pub?w=496&h=263)

> After installing and launching the next version (10.0.22621.1263) I was prompted to update to version x.1266, but when I said yes to the prompt it just downloaded the x.1263 installer again. I was able to locate the packages' metadata on [NuGet](https://www.nuget.org/packages/Microsoft.MixedReality.HoloLens.Emulator.2/) and it looks like version x.1266 is from March 12th, 2024 (barely two weeks before this writing) so maybe in a week or so the prompt will download the correct installer. For reference, version x.1263 is from February 13, 2024.

# Deploy and debug apps from Visual Studio
1. Run Visual Studio **with admin privileges** (otherwise the emulator fails to boot)
1. Go to **File > Open** or press **Ctrl + O** to open the `.sln` generated when you built your Unity project.
    - You might get a message about enabling developer mode, which you'll need to enable or the debug bootstrapper will fail. [Enable your device for development](https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)
1. Look along the top at your Debug settings and make sure:
    - **Platform** is either **x86** or **x64**, **whichever matches your build settings**
    - **Target device** is the desired version of the **HoloLens 2 Emulator**
1. Go to **Debug > Start Debugging** or press **F5** to launch the app.

It takes a while to launch so do some wrist stretches while you wait and don't shut down the emulator until you're done debugging.

For controls, see [Basic emulator input](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-the-hololens-emulator#basic-emulator-input)