For info about UX in MRTK3, see the [UX Building Blocks documentation](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/#ux-building-blocks)

***

I was able to get my app deployed to the emulator as well as a headset at UBalt, but after following the [official docs](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/getting-started/setting-up/setup-new-scene) on setting up a new Unity scene, I got... a blank screen.

So, I went through the example projects to figure out what's going on.

# What needs to be in the scene?
## Scene Setup
In the scene, you need:
- The **MRTK XR Rig** prefab

**AND**

- The MRTK Input Simulator prefab

**OR**

- Go to Project Settings > XR Plug-in Management > XR Interaction Toolkit
  - Ensure "Use XR Device Simulator in scenes" and "Instantiate in Editor Only" are checked
  - the "XR Device Simulator" prefab should already be populated with a prefab of the same name
  - you can also set your interaction layers here if you've set up custom collision layers

> From what I can tell, the Input Simulator Prefab only simulates Hand input, while the XR Device Simulator can simulate HMD, Controller, and Hand inputs.

## Objects
> Objects need to be ***tiny***. From what I can tell, the user's head is about the size of cube scaled down to 0.1 units on all axes - I think because they're treating 1 unit as 1 meter, or some similar metric. The gizmos are going to look huge but you can scale them down, too.

Manipulable objects in scene should have an empty parent object that adheres to the naming scheme `[Model]BoundsControl` and possesses the following components:
- `ObjectManipulator` (will automatically add a `ConstraintManager` component)
- `BoundsControl`
  - define a `BoundsVisualsPrefab`, for example `Packages/MRTK Spatial Manipulation/BoundsControl/Prefabs/BoundingBoxWithHandles.prefab`
  - ensure that `Constraints Manager` is defined by dragging the parent object into the inspector
- `UGUIInputAdapterDraggable`

If your object needs to occlude with the environment and move around in space, add either any combination of [Solvers](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-spatialmanipulation/packages/spatialmanipulation/solvers/solver) **OR** the [Tap to Place solver](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-spatialmanipulation/packages/spatialmanipulation/solvers/tap-to-place). Note that Tap to Place is a stand-alone Solver and cannot be chained with other Solvers because `SolverHandler.UpdateSolvers` is used to update the object's position while it's being placed.
> Adding any of these solvers with automatically add the requisite `SolverHandler` component. That component will have a link to Documentation - **DO NOT USE IT** - it's the deprecated MRTK2 documentation.