# Quickstart

Make sure you've set up TextMeshPro's assets first. You can do this by going to Window → TextMeshPro → Import TMP Essential Resources.

![TMP](https://github.com/user-attachments/assets/4249582f-edb2-48a7-a2a7-f183feec1ca9)

Before doing anything else, right after install, go to Project Settings and look for the Newgrounds.IO settings tab. Input the information for your game project in there. After that, you're ready to use the NGIO Tank Engine script.

![NGIO.NET Settings](https://github.com/user-attachments/assets/6af3ecb5-73d2-49bd-9247-c43c8f6d798b)

Inside the package's folder (found in the Project Window, Packages folder) there's a Prefabs folder.

![T. Engine Prefab](https://github.com/user-attachments/assets/abd0792a-05a9-496b-952a-d4fc1d344b57)

The lone prefab you see outside any of these folders is a prefab that contains the Tank Engine with a preconfigured Canvas, which is optimized for 16:9, and a Flash Forward 2025 inspired Medal notification toast in it. You may unpack the Prefab if you want to tweak with this Canvas. Don't worry, the GameObject attached to the Tank Engine will be set to DontDestroyOnLoad the moment it's ready, so it and its children will remain available forever, unless you, *you know,* destroy it yourself. Drag it on the root level of the hierarchy of a scene you might use for preloading assets, so everything is accessible before your game starts.

![T. Engine Prefab Unpacking](https://github.com/user-attachments/assets/3860a47a-5d4d-4f47-bd9d-b2edbf17eb89)

_Know that this prefab is a Package prefab and editing it in the Prefab view will cause errors as it is an Immutable Prefab._

# Initializing and logging the player in

You can do this one of two ways, manually, or using the Login Modal prefab.

## Using the Login Modal prefab

Inside the Prefabs folder, there is a folder called Login Modals. Inside that folder there's prefabs that are login modals that initialize and help the player log in. Currently there's only one prefab, the NGIO.NET Login Modal.

![NGIO.NET Login Modal prefab](https://github.com/user-attachments/assets/e85335df-a05c-4010-aaab-580db9a0b843)

Drag this to a Canvas in a scene like your title screen or preloading scene. On Start, this modal will automatically initialize NGIO.NET and ask the player if they want to log in, and will start the session heartbeat for you (**The Tank Engine script or prefab must be present in the same scene or already exist!**).

**DO NOT INITIALIZE MANUALLY IF USING THE PREFAB!**

![image](https://github.com/user-attachments/assets/34b48de1-0e51-4979-a1ac-0b13e98bc564)

You can determine what happens when NGIO.NET is ready (used logged in or user skipped login, outside NG) by adding to the On All Ready event in the Inspector for the Login Modal. You can use this event to start the game immediately or make a Play button clickable.

![image](https://github.com/user-attachments/assets/70af9cf6-9311-40a1-a12e-b7b4ab39e701)

## Manual setup
At runtime, once you know everything is set up and the Engine is done setting up, you may initialize the Communicator by calling ``NGIONet.Engine.Comms.Initialize()`` from any script.

Monitor the Communicator's status through ``NGIONet.Engine.Comms.ConnectionStatus``.

You can have the player login by using ``NGIONet.Engine.Comms.LogIn()``. Monitor whether the login page is open using ``NGIONet.Engine.Comms.LoginPageOpen``. Normally within NG you do not have to call this unless the session is gone for any reason, because NG provides you with a fresh, usable session ID.

If you're outside NG, you can make the player skip login and play as a guest by using ``NGIONet.Engine.Comms.SkipLogin()``.

When the Communicator Status is Ready, you can begin your game.

## Making your own Medal toast notification and Login modal

You can unpack the Medal toast/Login Modal prefab in the assets folder or the Tank Engine prefab and tweak it to your own desires.

The Medal script in the root GameObject is the important part for the modal, as it is the target of an event in the Tank Engine (fired when a medal is unlocked).

For the Login modal, it uses different "screens" as GameObjects for each of the stages it can be in. You can see this when opening the Body part of the modal. The icon Sprite is also colorable; it's white but tinted yellow in the Inspector.

## Begin using the library

Start using the library by checking [Basic usage of the Communicator](https://github.com/GlitchyPSIX/NGIO.NET-Unity/wiki/Basic-usage-of-the-Communicator).