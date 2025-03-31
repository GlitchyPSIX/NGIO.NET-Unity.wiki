Issue relevant to: Unity 2021.3 up to Unity 2022.1

----------------------------------

Unity 2021.3 up to 2022.1 has a quirk when generating WebGL/IL2CPP builds: List Generic types tend to get stripped, and as such their constructor fails. This in the library is presented as a failure to work when trying to preload Medals or Scoreboards. Below is what you'd see in Devtools when this happens.

![image](https://github.com/user-attachments/assets/e98598e2-9b43-42c0-8a81-74684b22dc3d)

This also stops NGIO.NET from further working; it's an uncaught exception in the very core.

You have two options to fix this issue:

1. Upgrade to Unity 2022.1 or greater. This version and future versions by default generate constructor code for any List generic and thus this never happens.

2. Change the IL2CPP Code Generation mode from Faster Runtime to Faster (smaller) builds in your Build Settings for WebGL:
![image](https://github.com/user-attachments/assets/27ffad2e-9b71-4a73-ab93-559fa3e7e86c)
