The Communicator is the way you interface with Newgrounds when using NGIO.NET.
the Tank Engine object exposes itself as a singleton and creates a Unity Coroutine based Communicator on ``Awake()``.

As per Quickstart, remember to place the Tank Engine script somewhere so it actually loads in the singleton.

# Initializing

Before doing anything with the Communicator, you must initialize it:

```cs
NGIONet.Engine.Comms.Initialize()
```

Initialization takes a moment. It is not instant, so you need to monitor when the Communicator is ready.

You will not be able to properly use the library if it's not ready (except for when Login is required, seen below).

You may monitor the status of the Communicator. Access the status of the Communicator at anytime by doing:

```cs
NGIONet.Engine.Comms.ConnectionStatus
```

or subscribe to this event:

```cs
NGIONet.Engine.Comms.ConnectionStatusChange
```

ConnectionStatus is an ``enum``. Possible values for the Connection Status:

| Value | Description |
|-----|-----|
| Uninitialized | The Communicator hasn't been initialized.|
| ServerUnreachable | Newgrounds can't be reached, possibly because the servers are gone (_**oh nyo!**_) or the game has no Internet connectivity (most likely) |
| Initialized | Communicator just initialized and is asking NG for info about the game and its environment. |
| LocalVersionChecked | Communicator just finished checking the version of the game and is now about to preload data. |
| LoginRequired | Login is required by the player. Use ``NGIONet.Engine.Comms.LogIn()`` to open a Browser window with the NG Passport URL, or ``NGIONet.Engine.Comms.SkipLogin()`` to play without login. |
| LoginFailed | Login failed for any reason. |
| LoginCancelled | Login was cancelled by the player. |
| LoginSuccessful | Login was successful and the Communicator will now proceed to preload items. |
| PreloadingItems | Items have been preloaded successfully and the Communicator is almost ready. |
| Ready | The Communicator is ready to rock. |
| ServerUnavailable | Newgrounds reported being unavailable. This usually means maintenance on their part. |
| UserLoggedOut | The user session ended willingfully or because the session expired. |

You can also subscribe to the following event:

```cs
NGIONet.Engine.Comms.Ready
```

to have special handling only for when NGIO.NET is fully ready.

To keep telling Newgrounds that the game is alive (prevents the session from expiring), start the heartbeat:

```cs
NGIONet.Engine.Comms.StartHeartbeat();
```

This method by default pings Newgrounds every 10 real-time seconds. It has an optional parameter which is the amount of seconds to wait until the next ping.

The Heartbeat **MUST** be running if you want NGIO to properly notice when login outside of Newgrounds happens. You can put this call right after Initialize.

# Logging in

If the game is hosted in Newgrounds, the library will get the Session ID automatically from the data Newgrounds gives it, so logging in manually is not required and all the user-centric features can be used right away. Outside of Newgrounds however (another site, standalone Desktop/Mobile build), you will need to log in manually. You can tell whether you need to login by checking the Connection Status.

When status is ``LoginRequired``, prompt the user to log in with Newgrounds Passport by opening the link in a browser window, using:

```cs
NGIONet.Engine.Comms.LogIn();
```

When this is done, consider showing a "Logging in..." screen to the user. You can track whether this method was called by checking

```cs
NGIONet.Engine.Comms.LoginPageOpen;
```

When the Login page is open, the Heartbeat does not send Gateway Pings, but sends Session Checks instead. Because of this, you should accelerate the heartbeat to make the session checking more responsive, using:

```cs
NGIONet.Engine.Comms.SetHeartbeatSpeed(3);
```

which will make the heartbeats happen every 3 seconds.

**Don't forget to change the Heartbeat back to a longer time like 10 seconds when the Connection Status is Ready to prevent sending too many requests to Newgrounds!**

You should also provide the player the option to cancel their login, so the button to cancel the login should call:

```cs
NGIONet.Engine.Comms.CancelLogin();
```

Or, if the player does not wish to use Newgrounds at all, use:

```cs
NGIONet.Engine.Comms.SkipLogin();
```

You can always check if there's a user logged in by checking 
```cs
NGIONet.Engine.Comms.HasUser;
```
in case you don't want to execute some actions if there's no user logged in. Only recommended to do this once the Connection Status is Ready.

# Medals

"Preload Medals" must be enabled in the NGIO.NET settings if you wish to use anything related to Medals.

![image](https://github.com/user-attachments/assets/cfc4e7a6-d153-45d9-b666-ec1555de28c1)


To unlock medals, you first get them:

```cs
Medal? medalToGet = NGIONet.Engine.Comms.GetMedal(medalID);
```

where ``medalID`` is your Medal ID as shown in your Newgrounds Project settings (API Tools → Medals).
This will return a nullable Medal, because it is possible for a medal to no longer exist. Check if it's null by comparing it to `null` first.

After you get it, tell the Communicator to unlock it, doing something like:

```cs
if (medalToGet != null) {
    NGIONet.Engine.Comms.UnlockMedal(medalToGet.Value, onMedalUnlocked)
}

void onMedalUnlocked(Medal medal) {
    // Do anything you want with the Medal here that you haven't told the Tank Engine to do when a medal is collected
    // It's very likely you won't be using this often.
}

```
``onMedalUnlocked`` is an optional callback function you can provide to execute something when getting the medal is successful. The function must accept a Medal as first argument.

## Medal Sprites

The Medal Toasts support using a Medal Sprite Collection to show Medal sprites. You'll have to fill those in manually because the sprites Newgrounds serves are in WebP format and as such they need to be converted before being used. Introducing a separate image conversion library so they can be used is a bit out of scope for this project. :P

Create a Medal Sprite Collection from the Asset creation menu, under the Newgrounds submenu. After creation, add in the list the Medal ID - Sprite pairs, using the Medal IDs that come from the API Tools.

<img width="425" height="114" alt="image" src="https://github.com/user-attachments/assets/5f7c5cb8-b510-4544-be77-71af65a5719c" />


When the Medal Sprite Collection is finished, go to the NGIO.NET Settings and set the Medal Sprite Collection in its respective field. After this, go check on the Medal Toast components (either made by you or the premade prefabs) to make sure that the Medal Sprite Collection is synchronized.

<img width="1399" height="366" alt="image" src="https://github.com/user-attachments/assets/81b3ce4b-283f-4d4c-afd5-4c0c2409309a" />

If it isn't, you can click the button to manually sync.

# Scoreboards

"Preload Scoreboards" must be enabled in the NGIO.NET settings if you wish to use anything related to Scoreboards.

![image](https://github.com/user-attachments/assets/417abd9c-0fea-4c8c-9d2d-39131ca3857a)


Much like Medals, you first get it:

```cs
ScoreBoard scoreboardToGet = NGIONet.Engine.Comms.GetScoreboard(scoreboardID);
```

where ``scoreboardID`` is your Scoreboard ID as shown in your Newgrounds Project settings (API Tools → Scoreboards).

After that you can post a score to it:

```cs
NGIONet.Engine.Comms.PostScore(scoreboardToGet, amount, tag, onScorePosted);

void onScorePosted(Score? score) {
    // Do anything you want with the Score here.
    // NOTE: Score.User will be null here.
}
```

where ``amount`` is the score amount as an **integer** (see Scoreboards in Project Settings for more info) and ``tag`` is an optional string tag you can use to filter scores later.

or you can also get scores for this scoreboard:

```cs
NGIONet.Engine.Comms.GetScoreboardScores(scoreboardToGet, responseCallback: onScoreboardScoresReceived);

void onScoreboardScoresReceived(ScoreBoardGetScoresResponse response) {
    // You will be receiving a Response that contains all the relevant information about the requested scores.
    // use response.Scores here to access an array of Score.
    // By default, it will return the latest 10 scores from the day.
}
```

The ``GetScoreboardScores`` method accepts several arguments that are optional:

- ``period`` (`ScoreBoardPeriod`) - the time period of which to get scores for (default: Day)
- ``limit`` (`int`) - how many scores to fetch, used for pagination (default: 10)
- ``skip`` (`int`) - how many scores to skip before fetching, used for pagination (default: 0)
- ``social`` (`bool`) - whether to show scores only for the logged-in user and their friends (default: ``false``)
- ``filterTag`` (`string`) - string tag to filter scores by (default: ``null``)

``responseCallback`` is the last argument, and it's the callback used to do things with the received scoreboard data.

# Cloud Saves

Cloud Saves are always preloaded when using NGIO.NET, so you can access them right away.

Much like Medals and Scoreboards, you must first get them:

```cs
SaveSlot saveSlotToGet = NGIONet.Engine.Comms.GetSaveSlot(saveSlotID);
```

where ``saveSlotID`` is the ID of your Cloud Save slot. Usually, they're numbered incrementally.

You can already access the surface info of the Save Slot by checking the properties within the [SaveSlot struct](https://github.com/GlitchyPSIX/NGIO.NET/wiki/newgroundsiodotnet.datamodels.saveslot).

One of the properties in the struct is an URL parameter. You can use this URL to get the data from the save slot, or use the helper method:
```cs
NGIONet.Engine.Comms.GetSaveSlotData(saveSlotToGet, onSaveDataReceived);

void onSaveDataReceived(string data) {
    // You will be receiving a string which is the full contents of your save data slot.
}
```

To save to a data slot, you can use:
```cs
NGIONet.Engine.Comms.SetSaveSlot(saveSlotToGet, data, onSaveDataSaved)

void onSaveDataSaved(SaveSlot? slot) {
    // You will be hopefully receiving a SaveSlot which is the Save Slot you just saved to.
}
```

where ``data`` is a string containing the data you want to save.

Keep in mind all data saved to a Cloud Save is a string, so if you have anything binary consider turning it into something like Base-64.

# Events

Logging an event is simple. Just use:

```cs
NGIONet.Engine.Comms.LogEvent(eventId);
```

where ``eventId`` is the name of the event you want to log.

NGIO.NET allows you to log a View event when it is initialized (Newgrounds.IO .NET Settings → Log view on NGIO.NET Init).

# Referrals

This is also simple:

```cs
NGIONet.Engine.Comms.LoadReferral(referralId, logStat);
```

where ``referralId`` is the ID of your referral as defined in your Events & Referrals settings in your API Tools, and ``logStat`` is a boolean dictating whether to log an event for this referral load.

----------------------

Want to go even lower-level? Check out [Advanced use of the Communicator](https://github.com/GlitchyPSIX/NGIO.NET-Unity/wiki/Advanced-use-of-the-Communicator).