# What I made
You can see a short video demo on [YouTube](https://youtu.be/DGZ3a97hezM).

The app has two cubes that the user can manipulate in space; they can grab, move, expand, and shrink the cubes.

# How I got here

## The Setup

The first thing I did was [set up](https://github.com/notaboxofjuice/G499/wiki/Starting-Up) my dev environment, which wound up being inordinately difficult and a foreshadowing of what was to come. The Unity docs, the Microsoft docs, and the MRTK docs all contradicted each other all over the place and were full of outdated or just incorrect information. Eventually, though, I was able to cobble together an accurate list of the boxes to check to get my dev environment up and running.

## The Emulator

After that, I set about getting the [HoloLens emulator](https://github.com/notaboxofjuice/G499/wiki/Set-up-the-HoloLens-2-Emulator) working, since I don't have a HoloLens at home. This process was less complicated than setting up the dev environment because the documentation didn't contradict itself - it just didn't exist. I ran into issues finding the emulator's correct version because of Microsoft's file distribution and naming scheme. Deploying the app also took a while because some of the things the documentation said didn't matter but did matter a _lot_.

Either way, I eventually managed to deploy a dummy app to the emulator and one of the HMDs on campus, so I went about creating...

## The Scene

I couldn't find good information on how to make a playable 3D scene in Unity, so I cloned the MRTK3 repository and poked around the template projects to reverse-engineer the things I needed. [My info](https://github.com/notaboxofjuice/G499/wiki/Create-a-playable-Unity-scene) should be accurate, but it's tough to be sure because I started to get...

## The Error

My progress was halted by a memory error that would get thrown whenever I deployed the app. For weeks, I could only figure out that many people had the issue, and nobody knew how to solve it. Occasionally, I'd see a suggestion that it was tied to a specific version of Unity, but never the version I was using, the officially recommended 2021.3.21f1. But then I noticed some of the screenshots of Unity in the [official learning course](https://github.com/notaboxofjuice/G499/issues/6) showed version 2022.3, which Microsoft officially lists as a version with known issues.

Maybe there are issues, but the memory error is not one of them because my project immediately started working when I rebuilt it in 2022.3.

## The Twist

The horrible twist is that to have synthetic content occlude with the real world, Microsoft's Mixed Reality Toolkit leverages Azure Spatial Anchors, which is being sunset this year and isn't allowing the onboarding of any new projects. My theory is that disagreements between Microsoft and Unity led to a rift that would have scrapped MRTK3 altogether, but too much of the roadmap had already been completed. So they just finished the work, open-sourced the code to avoid wasting it, and abandoned it, hoping developers would catch on and switch over to Unity's [ARFoundation](https://unity.com/unity/features/arfoundation) abstraction layer for XR development and use Unity [MARS](https://blog.unity.com/news/how-ar-foundation-and-mars-work-together-to-enable-interactive-multiplatform-ar-experiences) for occlusive functions.

In any case, I'll spend the next few months learning about ARFoundation and MARS. Hopefully, the documentation is a little better this time :)