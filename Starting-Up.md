It’s tricky out here, the Microsoft docs and Unity docs contradict themselves and each other pretty often, and the YouTube videos are usually equally confused. Here’s a running list of documentation and video tutorials I’ve been following.

I’ve found more descriptive tutorials for previous versions of MRTK, but it’s been overall more useful to rely on the limited tutorials on MRTK3 and just fill in the gaps the best you can from the documentation.

## Base tutorials

- Basic features and deployments: [Unity development for HoloLens - Mixed Reality](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/unity-development-overview?tabs=arr,D365,hl2)

- The mouth of the rabbit hole - fall in with caution: [Mixed Reality Toolkit 3 Developer Documentation - MRTK3](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/)

- Project setup with Dilmer Valecillos: [MRTK 3 Mixed Reality Toolkit Is Here !](https://youtu.be/mkDwCW62vRo?si=nokRuMmaJyKHbPtd)

## Multi-user capabilities

The official tutorials use Unity 2020, MRTK 2.7, and Photon PUN, all of which will be phased out sooner than later and don’t meet the project spec.

Instead, we’ll use Unity’s official netcode solutions, Netcode for Game Objects (NGO) and Relay.

- [Setting up Netcode for Game Objects (NGO)](https://youtu.be/swIM2z6Foxk?si=X5ByPwLTf8kYZWxs)

- [Setting up Relay](https://youtu.be/msPNJ2cxWfw?si=2YS4SuwzlSHgJiG9)