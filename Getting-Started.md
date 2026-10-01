# Table of Contents
- [Getting Started](#getting-started)
- [Disclaimer](#disclaimer)
- [Safety Measures](#safety-measures)
- [Running the game without EAAC](#running-the-game-without-eaac)
- [Launching FC 27 Live Editor with FIFA Mod Manager Mods](#launching-FC-27-live-editor-with-fifa-mod-manager-mods)

# Getting Started
This is a brief walk-through tutorial that illustrates how to run and use FC 27 Live Editor. 

1. Create new folder on your dekstop and name it `FC 27 Live Editor`

![](https://i.imgur.com/r0HikUL.png)

2. Add this created folder to exclusions in your antivirus. Google how to do it with the antivirus you use. 
For example to do it for Windows Defender (that everyone has enabled by default) go to `Windows Security` -> `Virus & threat protection` -> `Manage Settings` -> `Exclusions` -> `Add or remove exclusions`- > `Add an Exclusion` -> `Folder` -> Head to Desktop and Select `FC 27 Live Editor`

![](hhttps://i.imgur.com/gVaNfgK.png)

3. Download latest version of the live editor into the `FC 27 Live Editor` folder from [Patreon page](https://www.patreon.com/collection/2389014). This is the only place where I upload live editor. Don't download it from any other sites.

![](https://i.imgur.com/M6dl9IE.png)

4. Extract the archive. Right click on `FC 27 LE v27.X.X.zip` -> 7zip (or any other alternative software) -> `Extract To "\FC 27 LE v27.X.X"`

__IF YOU RUN IT WITHOUT UNZIPPING IT WILL NOT WORK__


![](https://i.imgur.com/oBKm77Z.png)

5. Run `Launcher` 

![](https://i.imgur.com/Ypir4nu.png)

6. Press `Login` button to login via Patreon. It's required to validate that you have access to the live editor during early access. If live editor is free then you don't have to login

![](https://i.imgur.com/5OHMVhL.png)

7. Press `Run Game` Button to start the game

![](https://i.imgur.com/3z3VkHC.png)

7. Live Editor status should change to `Injecting`, after a moment EA App should start `preparing the game` which should start `Fake EA Anticheat Lanucher`, which will finally run the EA FC 27...

![](https://i.imgur.com/s0xj53h.png)

8. Before reaching main menu you should see a notification in bottom left corner that LE has loaded and it's ready to work

![](https://i.imgur.com/I2zPuy6.jpeg)

9. Now, when you press F9 you can display live editor UI

![](https://i.imgur.com/tcaiEYQ.jpeg)


# Disclaimer

The game is protected by EA Anticheat. Using the tool may flag your account and EA may ban it later on.
You may wonder, `How many people already got banned for live editor?`.
Well, since they added the anticheat seems like no one got banned, but it may change at anytime. I can't guarantee anything.
You are using the tool at your own risk.

# Safety Measures

- Turn off game updates, so if EA will update the game you still will be able to use the tool.

# Running the game without EAAC

Live Editor is using fake `EAAntiCheat.GameServiceLauncher.exe` to run the game without starting the real anticheat. The fake `EAAntiCheat.GameServiceLauncher.exe` will be automatically copied to your game installation dir by the live editor launcher. When you will close Live Editor launcher then it will automatically restore original `EAAntiCheat.GameServiceLauncher.exe`.