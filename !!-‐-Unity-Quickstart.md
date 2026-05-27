# Quickstart

# Introduction
Welcome to **Newgrounds.IO .NET:Unity**! This is the Unity implementation of the Newgrounds.IO .NET C# library (which is in turn a library to access [Newgrounds.IO](https://newgrounds.io) in .NET environments) that allows you to use the full power of the Newgrounds.IO API within your Unity game.

You can use this library to get information from the player, unlock medals, get and post from Newgrounds scoreboards for your game, cloud saves, you know, all of NG's fun game features!

After completing this quickstart guide, you will have set up this library in a way that you can use it in your project with no major hikes, including an optional login modal and a fun Medal toast that will appear every time a player unlocks a Medal in your game, complete with its sprites.

# Configuration
Right after installing, go to Project Settings and look for the Newgrounds.IO settings tab. Input the information for your game project in there. Fill this information with the data from your Newgrounds Game Project settings (tab: API Tools).

![NGIO.NET Settings](https://github.com/user-attachments/assets/c20acaef-aa24-4ec9-8d1b-a061ee9b99b3)

If you haven't done so already, set up TMP so you can use the NGIO.NET prefabs. You can do this by going to Window → TextMeshPro → Import TMP Essential Resources. It will also prompt you to do this if you use any prefab that has a text element

![TMP](https://github.com/user-attachments/assets/4249582f-edb2-48a7-a2a7-f183feec1ca9)

After configuring this part, you'll now be ready to use the NGIO Tank Engine script.

# Placing the Tank Engine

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
At runtime, once you know everything is set up and the Engine is done setting up (after Awake), you may initialize the Communicator by calling ``NGIONet.Engine.Comms.Initialize()`` from any script, as well as starting the Heartbeat that will keep your session alive and update the session. So you'd do something like...

```cs
    private void Start() {
        NGIONet.Engine.Comms.Initialize();
        NGIONet.Engine.Comms.StartHeartbeat(); // This will make a heartbeat every 10 seconds by default.
    }
```

After this, you may monitor the Communicator's status through ``NGIONet.Engine.Comms.ConnectionStatus`` to show the player what is happening. You will need to do this to know when NGIO.NET is ``Ready``. You can do so in an update loop, something like...


```cs
    private void Update() {
        
        // Check if the game is running in a place you have allowed
        if (!NGIONet.Engine.Comms.LegalHost) {
            /* Looks like the game is not running legally! You may tell the player this in here, and have a button that calls
               NGIONet.Engine.Comms.LoadURL(StandardLoaderType.OfficialUrl, true);
            */
           return;
        }

        // Check if the game is outdated
        if (!NGIONet.Engine.Comms.IsLatestVersion) {
            /* Looks like the game is not up to date! You may tell the player this in here, and have a button that calls
               NGIONet.Engine.Comms.LoadURL(StandardLoaderType.OfficialUrl, true);
            */
           return;
        }

        // Check for when the login page is open
        if (NGIONet.Engine.Comms.LoginPageOpen) {
            /* The login page is open, which means that the user has opened the Passport link in another tab by clicking on a
               Log In button. You should show some sort of "Logging in..." window.

               You should accelerate the Heartbeat here using something like:
               NGIONet.Engine.Comms.SetHeartbeatSpeed(2);
               which will make the game check for the session every 2 seconds.

               You should also provide a button to cancel login which calls NGIONet.Engine.Comms.CancelLogin() to close this window.
               (CancelLogin sets LoginPageOpen to false.)
            */
        }
        else {
        switch (NGIONet.Engine.Comms.ConnectionStatus) {
                case ConnectionStatus.CheckingLocalVersion:
                    // The game is checking its version and host license. Show the player some sort of "please wait" message.
                    break;
                case ConnectionStatus.PreloadingItems:
                    // The game is preloading medals, scoreboards, save slots, etc. Show the player some sort of "please wait" message.
                    break;
                case ConnectionStatus.LoginRequired:
                    /* 
                    This means NGIO.NET looked for a user session, but the player has not logged in (Usually outside of NG, or
                    not logged in within NG.) or a saved Session ID had expired. 
                    Put in here any code to be shown when the user is required to log in. 

                    To log in the user when in this state, you must have a button that calls NGIONet.Engine.Comms.LogIn(); .
                    Normally within NG you do not have to call this unless the session is gone for any reason, because NG provides you
                    with a fresh, usable session ID.

                    It's also a good idea to be courteous to the player, so you may have a sort of "No thanks" button that calls
                    NGIONet.Engine.Comms.SkipLogin();
                    */
                    break;
                case ConnectionStatus.LoginCancelled:
                    // Put in here any code to be shown when the user cancels login. You could re-enable the Login buttons using this.
                    break;
                case ConnectionStatus.Ready:
                    /* NGIO.NET has finished preloading, the user has logged in or has skipped login and is ready to go. */
                    if (NGIONet.Engine.Comms.HasUser) { 
                        /* User has logged in! Yes!
                           You can now access all the user info through NGIONet.Engine.Comms.CurrentUser . */
                    } 
                    else { 
                        // User did not log in, skipped. This means they don't want medals or something. Bummer.
                        // NGIONet.Engine.Comms.CurrentUser will be null.
                    } 
                    // We're done, you can remove any "please wait" messages and start the game now!
                    // Oh, do not forget to change the heartbeat speed using something like NGIONet.Engine.Comms.SetHeartbeatSpeed(10)
                    // so you do not accidentally make more requests than you should.
                    break;
            }
        }
    }
```
You can also opt not to use the update loop and listen to the Connection Status Change event by subscribing to this Event:

```cs
NGIONet.Engine.Comms.ConnectionStatusChange
```

Or, if you only want to listen uniquely to the Ready Event:
```cs
NGIONet.Engine.Comms.Ready
```

Check out all possible values for ConnectionStatus in here: [ConnectionStatus Enum](https://github.com/GlitchyPSIX/NGIO.NET/wiki/newgroundsiodotnet.enums.connectionstatus)

When the Communicator Status is Ready, you can begin your game.

## Making your own Medal toast notification and Login modal

You can unpack the Medal toast/Login Modal prefab in the assets folder or the Tank Engine prefab and tweak it to your own desires.

The Medal script in the root GameObject is the important part for the modal, as it is the target of an event in the Tank Engine (fired when a medal is unlocked).

For the Login modal, it uses different "screens" as GameObjects for each of the stages it can be in. You can see this when opening the Body part of the modal. The icon Sprite is also colorable; it's white but tinted yellow in the Inspector.

## Adding Medal icons

Medal Icons are controlled through what's called a Medal Sprite Collection. You create one the same way you'd create another asset, it's located under the Newgrounds tab.

<img width="777" height="504" alt="image" src="https://github.com/user-attachments/assets/85ccc47e-64dd-44fd-b674-edcf2d833db8" />

Create one and give it a name.

Inside its properties, you will find options for it. The important ones are:

- Fallback Sprite, for when a medal has no sprite assigned,
- Medal Sprite Definitions, which is a list of Medal ID - Sprite pairs

<img width="427" height="133" alt="image" src="https://github.com/user-attachments/assets/60eac7df-061f-4d0f-8b46-e93f5ed976ae" />

By default, the Fallback Sprite is prefilled with an icon that comes from the package.

To add a medal sprite, click the [ + ] button in the Medal Sprite Definition list to add a new Element.
This Element will have inside two fields, one for the Medal ID (obtained from the Newgrounds API Tools Medals tab) and another for the associated sprite.

<img width="425" height="114" alt="image" src="https://github.com/user-attachments/assets/dbd2171f-5252-4da1-b3a9-721b65684e32" />

Add all your medals here, then go back to Settings and set the newly created Medal Sprite Collection in its respective field.

<img width="590" height="273" alt="image" src="https://github.com/user-attachments/assets/65baac39-fc1a-48d3-b078-1295dd0c777d" />

Once you do that, go check on the Medal Toast that comes with the Tank Engine (or any custom one you've created) and make sure that the Medal Collection that shows up is the one that you put in Settings. If not, click the button to manually synchronize it.

<img width="1399" height="366" alt="image" src="https://github.com/user-attachments/assets/83f76a33-b78a-49f0-a495-b53b7b4e1588" />


## Begin using the library

Start using the library by checking [Basic usage of the Communicator](https://github.com/GlitchyPSIX/NGIO.NET-Unity/wiki/Basic-usage-of-the-Communicator).