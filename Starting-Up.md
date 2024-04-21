It’s tricky out here, the Microsoft docs and Unity docs contradict themselves and each other pretty often, and the YouTube videos are usually equally confused. Here’s a running list of documentation and video tutorials I’ve been following.

I’ve found more descriptive tutorials for previous versions of MRTK, but it’s been overall more useful to rely on the limited tutorials on MRTK3 and just fill in the gaps the best you can from the documentation.

**At minimum**, you will need:
- A Windows 10 or 11 PC
- Visual Studio 2022 **with the following workloads:**
  - .NET desktop development
  - Desktop development with C++
  - Universal Windows Platform (UWP) development
  - Game development with Unity (if planning to use Unity)
  - USB Device Connectivity
  - C++ (v142) UWP Tools
- Windows 10 SDK 10.0.18362.0 or later
- Unity Hub with Unity 2021.3.21f1 or newer installed
- The following packages via the [Mixed Reality Feature Tool](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/welcome-to-mr-feature-tool):
  - Platform Support → Mixed Reality OpenXR Plugin
  - Spatial Audio → Microsoft Spatializer (Optional, but recommended)
  - MRTK3 → Select All (I'd really only uncheck things if you know what you're doing)

## Base tutorials

- Basic features and deployments (pre-MRTK3): [Unity development for HoloLens - Mixed Reality](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/unity-development-overview?tabs=arr,D365,hl2)

- The mouth of the rabbit hole - fall in with caution: [Mixed Reality Toolkit 3 Developer Documentation - MRTK3](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/)

- Prepping your dev env: [Setting up your development environment](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/getting-started/setting-up/setup-dev-env)

- Project setup: [Starting from a new project](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/getting-started/setting-up/setup-new-project)

- Project setup with Dilmer Valecillos (YouTube video): [MRTK 3 Mixed Reality Toolkit Is Here !](https://youtu.be/mkDwCW62vRo?si=nokRuMmaJyKHbPtd)

- Deploying: [Deploying to HoloLens 2](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/test-and-deploy/hololens2-deployment)

## Multi-user capabilities

The official tutorials use Unity 2020, MRTK 2.7, and Photon PUN, all of which will be phased out sooner than later and don’t meet the project spec.

Instead, we’ll use Unity’s official netcode solutions, Netcode for Game Objects (NGO) and Relay. NGO is the framework for syncing objects and Relay is a pay-as-you-go P2P networking solution with a good free tier.

- samyam on YouTube: [Setting up Netcode for Game Objects (NGO)](https://youtu.be/swIM2z6Foxk?si=X5ByPwLTf8kYZWxs)

- Code Monkey on YouTube: [Setting up Relay](https://youtu.be/msPNJ2cxWfw?si=2YS4SuwzlSHgJiG9)