# Quickstart

Make sure you've set up TextMeshPro's assets first. You can do this by going to Window → TextMeshPro → Import TMP Essential Resources.

![TMP](https://github.com/user-attachments/assets/4249582f-edb2-48a7-a2a7-f183feec1ca9)

Before doing anything else, right after install, go to Project Settings and look for the Newgrounds.IO settings tab. Input the information for your game project in there. After that, you're ready to use the NGIO Tank Engine script.

![NGIO.NET Settings](https://github.com/user-attachments/assets/6af3ecb5-73d2-49bd-9247-c43c8f6d798b)

Inside the package's folder (found in the Project Window, Packages folder) there's a Prefabs folder.

![T. Engine Prefab](https://github.com/user-attachments/assets/abd0792a-05a9-496b-952a-d4fc1d344b57)

The lone prefab you see outside any of these folders is a prefab that contains the Tank Engine with a preconfigured Canvas, which is optimized for 16:9, and a Flash Forward 2025 inspired Medal notification toast in it. You may unpack the Prefab if you want to tweak with this Canvas. Don't worry, the GameObject attached to the Tank Engine will be set to DontDestroyOnLoad the moment it's ready, so it and its children will remain available forever, unless you, *you know,* destroy it yourself. Drag it on the root level of the hierarchy of a scene you might use for preloading assets, so everything is accessible before your game starts.

![T. Engine Prefab Unpacking](https://github.com/user-attachments/assets/3860a47a-5d4d-4f47-bd9d-b2edbf17eb89)

Know that this prefab is a Package prefab and editing it in the Prefab view will cause errors as it is an Immutable Prefab.

At runtime, once you know everything is ready, you may initialize the Communicator by calling ``NGIONet.Engine.Comms.Initialize()`` from any script.

Monitor the Communicator's status through ``NGIONet.Engine.Comms.ConnectionStatus``.

## Making your own Medal toast notification

You can unpack the Medal toast prefab in the assets folder or the Tank Engine prefab and tweak it to your own desires. The Medal script in the root GameObject is the important part, as it is the target of an event in the Tank Engine (fired when a medal is unlocked).

## Begin using the library

Start using the library by checking [Basic usage of the Communicator](https://github.com/GlitchyPSIX/NGIO.NET-Unity/wiki/Basic-usage-of-the-Communicator).