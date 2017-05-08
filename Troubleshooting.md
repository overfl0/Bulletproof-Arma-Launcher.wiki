# General notes
In case of ANY problems:

* Turn off all other programs that are not needed and could interfere with both the launcher or Arma (some programs mess with the memory of other processes)
* Restart your PC (yes, this DOES fix some problems for people!)
* Restart the launcher and check if the problem occurs every time or just once

The **ONLY** program needed should be the launcher. It will launch everything else that is needed (Steam, Teamspeak, Arma).

Still not working? Read on below...

# Questions
## Where is the launcher installed?
The launcher is not *installed* :).
It is just an executable that doesn't need installation. If you're wondering where it went, it's probably in your browser's `Downloads` folder.

Open your browser and press `Ctrl+j` to open the downloads window and then copy/move the executable to your preferred location.

If it's not in the list, download the launcher again and select "Save As" instead of "Run", this time.

## What is the teamspeak channel password?
You don't need to know any password for that channel.

Just start the game and connect to the server. You will be moved to the correct channel automatically, once you are in-game.

# Issues
## The launcher doesn't work and shows me a message. I need help!
Do what it says on the message.

## The launcher crashes
Update your GPU drivers. There have been known cases when doing this fixed the problem.

Restart your PC. Turn off ALL other programs that are not needed and could interfere with both the launcher or Arma.

The **ONLY** program needed should be the launcher. It will launch everything else that is needed (Steam, Teamspeak, Arma).

## Teamspeak put me in a channel where everyone is muted. I can't talk
That's how TFR works. Just start the game and connect to the server. You will be moved to the correct channel automatically, once you are in-game.

## It says it cannot find my Teamspeak installation
Long story short, reinstalling Teamspeak fixes the issue in 100% of the cases.

The reason for this error is that you're missing some entries in Windows registry that are created when Teamspeak is installed (that point to TS installation location or to the TS plugin installer executable location) or you have moved your installation manually after installing it somewhere.

Note: We're using the same way of locating TS as the official TS ClientQuery plugin. So even TS developers expect you to have those registry entries present.

## I am already connected to a TS server but it connects me a second time when I click PLAY
Your ClientQuery TS plugin is disabled or you're not connecting to the official address of the teamspeak server. The server can have several urls and only one, the official one, is supported and detected by the launcher. Check what address you're using and if it's the right one.

To fix the ClientQuery plugin issue do the following:

Open Teamspeak and go to `Tools->Options->Addons` (->Plugins) and ensure the button next to `ClientQuery` says `Enabled`.

Normally, this plugin should be enabled by default, but sometimes people misclick it and accidentally disable it. When the  ClientQuery plugin is disabled, the launcher cannot verify if you are connected to the right TS server so it assumes that you're not and opens a new connection.

## I click play and it loads up Teamspeak but does not run Arma
### Restart Steam and try again.
If that doesn't help, keep reading below.

### Turn off Steam and try again
**DO NOT** run Steam yourself. Let the launcher do it.

If that doesn't help, keep reading below.
### Ensure your Task Force Arma 3 Radio plugin for TeamSpeak is enabled and try again

Open Teamspeak and do:
`Tools -> Options -> Addons -> Plugins`

Ensure it says `Enabled` next to the Task Force Arma 3 Radio entry.
Reload your plugin by clicking `Reload` and try again.

### Uninstall the TFR plugin

If that still doesn't help, uninstall the TFR plugin and let the launcher reinstall it.

* Open the `C:\Users\<username>\AppData\Roaming\TS3Client\plugins` directory. Replace `<username>` with your username.
* Physically delete `task_force_radio_win*.dll` files.
* Restart the launcher and click INSTALL.

## I click play and it does not run Arma
### Restart Steam and try again.
If that doesn't help, keep reading below.

### Turn off Steam and try again
**DO NOT** run Steam yourself. Let the launcher do it.

### Check if Arma is not running in the background
Do ctrl+alt+del and open the task manager. Then, see if you can see `Arma3.exe` or `Arma3_x64.exe` in the processes list.

If it is there it means that the launcher launched Arma successfully but Arma itself seems to have a bug. You can try killing the process in the task manager and retrying.

## GL: Minimum required OpenGL version (2.0) NOT found!

[Due to the way RDP handles OpenGL applications](https://www.opengl.org/discussion_boards/showthread.php/198132-OpenGL-and-Microsoft-Remote-Desktop) (tries to tunnel the OpenGL commands to your local computer), you can't run the launcher through Remote Desktop. Try running it with VNC, instead. An already running executable is fine. You just can't start it while using RDP.

## I have another problem not mentioned here
**If it's related to the launcher**, [report it on github!](https://github.com/overfl0/Bulletproof-Arma-Launcher/issues)

No, seriously! If it's not mentioned above, we probably don't know about it. If we don't know about it, we won't fix it. If we won't fix it... you will still have that problem.

It's your call!