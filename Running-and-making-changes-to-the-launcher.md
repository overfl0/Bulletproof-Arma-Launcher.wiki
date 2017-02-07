# Run the launcher
Run `src\launcher.py` from Eclipse/LiClipse/whatever you want to use.

Use `build.bat` to build your launcher and create a working exe. Use `build_all.bat` to create all the launchers at once.

*Note: You will have to have a working `devmode.conf` file for everything to work fine. See below for details.*

# devmode.conf
`devmode.conf` is a json document that contains variables that will override the variables inside a working launcher (even when packed to an exe). This allows for customization and debugging of an already created launcher and is even used for creating torrents (enabling developer mode).

For the file to be read and interpreted, `devmode.conf` has to be **located in the same directory as the exe file** if packed **or in the top directory** (above `src`) if used with `launcher.py`. Copy the `devmode_sample.conf` file and modify it accordingly.

Most of the variables in devmode are "commented" in the sense that their name is prepended with a `#` effectively changing the key in the dictionary. To "uncomment" them, just remove the `#` character from the variable name.

# Changes required to run the launcher in the VM

### arma_path (devmode.conf)
Unless you are planning to install Arma in the VM, set a fake path for the arma installation by changing the `arma_path` value. If Arma is not found, the launcher will refuse to run.

### steam_executable (devmode.conf)
Just like with Arma, the launcher will refuse to start if Steam is not installed. This can be a fake path.

### ts_* (devmode.conf)
Same as with Steam and Arma, the launcher will refuse to start if Teamspeak is not installed. You can fake its installation by setting the `ts_*` variables (except ts_run_on_start which serves another purpose).

*Note: The locations for the executable and installer are checked so you have to point to an existing file.*

_Note: **Do this only if your mods don't use TFAR!** If you will use TFAR in your mods, the launcher will attempt to install the `.ts3_plugin` file which **will fail if Teamspeak is not installed**._

## Installing real Teamspeak
With Teamspeak 3.1 and above, there is a bug with VirtualBox that crashes the entire VM (sic!) if Teamspeak opens their web window.

To prevent that, you have to go to `TeamSpeak 3 Client\html` and rename `myteamspeak_intro` directory to anything else after installing Teamspeak and **before ever running it!**


After making all those changes, you should be good to go!

# Making changes to the launcher python code
Right now, `master` is the branch that is not used for development, only for merging code for releases.
`next` is used for development and contains "stable" improvements that will be merged to master in the next release.

I'm considering switching to a `release` / `master` branch set (instead of `master` / `next` as it is now).

*Note for development: the whole code is Python 2 but I'm considering the possibility to port everything to Python 3. I don't know yet if or when that would happen. Contact me if you are planning on making important changes to the code.*

# Changing the UI
The launcher is using Kivy as its graphical frontend.

In order to change the UI, modify files at `resources\<yourlauncher>\kv\*`.
You can learn more about the Kivy language [on this page](https://kivy.org/docs/api-kivy.lang.html) and [this page as well](https://kivy.org/docs/guide/lang.html).

If you're making more intrusive changes, please make them so they can be pushed to upstream and incorporated in the main launcher.