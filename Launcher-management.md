# Create your own Launcher

## Get the Virtual Machine
First, you are highly recommended to download and use the [Bulletproof-Build-Environment](https://github.com/overfl0/Bulletproof-Build-Environment) because it will greatly simplify your work by automating the steps of getting everything in the right versions.

Also, you will have a full control over python and all its dependencies, which may contribute to the size of the generated executable.

## Create a directory for your launcher resources
So, after you have created the virtual machine and pulled the code of Bulletproof-Arma-Launcher by running the script in `C:\`, go to:
`C:\Bulletproof\resources` and create your own directory for your own launcher. It will contain resources like images, fonts, configuration and much more.

You actually have two ways of keeping track of changes:

1. Fork the whole repository, create your own branch, create the directory and update `.gitignore` accordingly. You will have to pull and merge to your branch each time you want to update the launcher's code.
2. Do not modify `.gitignore`, create the directory and make it a separate git repository that only contains what is in `Bulletproof\resources\yournamehere`.

Note: You can copy files from either `tacbf` or `frontline` and modify them to customize your launcher.

## Select your launcher as the current one
Copy `Bulletproof\src\launcher_config\config_select_sample.py` to `config_select.py` and replace the `config_dir` value with the name of the directory you've created above.

## Configure the launcher
Copy `Bulletproof\src\launcher_config\config\launcher_config_sample.py` to `resources\yournamehere\launcher_configuration.py` and fill it accordingly.

## Note on reusing assets from TacBF or Frontline
While it is okay to use the layout and code for your launcher, we would like to ask you to change the graphics of the launcher if you plan to go public. What we mean by that is to change at least the background and the logo. More if possible.

If you use the launcher, give me a shoutout so I know that this software is useful :).
By doing so you will also ensure that I will contact you before making any big code breaking changes, so it's in your own interest!

# Running and making changes to the launcher

## Run the launcher
Run `src\launcher.py` from Eclipse/LiClipse/whatever you want to use.

Use `build.bat` to build your launcher and create a working exe. Use `build_all.bat` to create all the launchers at once.

Note: You will have to have a working `devmode.conf` file for everything to work fine. See below for details.

## devmode.conf
`devmode.conf` is a json document that contains variables that will override the variables inside a working launcher (even when packed to an exe). This allows for customization and debugging of an already created launcher and is even used for creating torrents (enabling developer mode).

For the file to be read and interpreted, `devmode.conf` has to be **located in the same directory as the exe file** if packed **or in the top directory** (above `src`) if used with `launcher.py`. Copy the `devmode_sample.conf` file and modify it accordingly.

Most of the variables in devmode are "commented" in the sense that their name is prepended with a `#` effectively changing the key in the dictionary. To "uncomment" them, just remove the `#` character from the variable name.

## Changes required to run the launcher in the VM

### arma_path (devmode.conf)
Unless you are planning to install Arma in the VM, set a fake path for the arma installation by changing the `arma_path` value. If Arma is not found, the launcher will refuse to run.

### steam_executable (devmode.conf)
Just like with Arma, the launcher will refuse to start if Steam is not installed. This can be a fake path.

### ts_* (devmode.conf)
Same as with Steam and Arma, the launcher will refuse to start if Teamspeak is not installed. You can fake its installation by setting the `ts_*` variables (except ts_run_on_start which serves another purpose).

* Note: The locations for the executable and installer are checked so you have to point to an existing file.
* Note: **Do this only if your mods don't use TFAR!** If you will use TFAR in your mods, the launcher will attempt to install the `.ts3_plugin` file which **will fail if Teamspeak is not installed**.

### Installing real Teamspeak
With Teamspeak 3.1 and above, there is a bug with VirtualBox that crashes the entire VM (sic!) if Teamspeak opens their web window.

To prevent that, you have to go to `TeamSpeak 3 Client\html` and rename `myteamspeak_intro` directory to anything else after installing Teamspeak and **before ever running it!**


After making all those changes, you should be good to go!

## Making changes to the launcher python code
Right now, `master` is the branch that is not used for development, only for merging code for releases.
`next` is used for development and contains "stable" improvements that will be merged to master in the next release.

I'm considering switching to a `release` / `master` branch set (instead of `master` / `next` as it is now).

Note for development: the whole code is Python 2 but I'm considering the possibility to port everything to Python 3. I don't know yet if or when that would happen. Contact me if you are planning on making important changes to the code.

# Mod management
## File structure on the server
Note: All those directories can be changed in `launcher_config.py` for your own launcher.

However, in general, the file structure on the server is as follows:
```
www/                                                # <- http root, served as "/" from the browser
www/metadata.json                                   # <- Main source of information for the launcher
www/torrents/                                       # <- Directory containing all the torrents
www/torrents/@RHSAFRF-2017-01-20_1484870611.torrent # <- Example torrent for the @RHSAFRF mod
www/mods/                                           # <- Directory containing the mod files (for torrent webseeds)
www/mods/@RHSAFRF                                   # <- All files for @RHSAFRF (this path is declared in the torrent)
```

## Launcher modus operandi
The first thing the launcher does after start is to retrieve the `metadata.json` file from the server.
This file contains information about all the available and required mods, all the servers, everything.

After getting that information, the launcher checks for mods on the disk. The first time you will have to get a mod you will always be shown the INSTALL button because the launcher has no metadata about that mod stored on disk so it has no way of knowing if what you have matches the requirements.

On subsequent runs, the mods will be checked against metadata available offline:
* Have any of the torrents' timestamps changed
* Has any file's modification time changed
* Has any file's size changed
* Is there any superfluous file based on the torrent file description

If any of those conditions is met, the launcher will present you with an INSTALL button. When clicking INSTALL, the syncing process will begin:

1. The torrent path is deducted from the metadata.json file:<br/> for example `http://my-awesome-launcher.com/torrents/@RHSAFRF-2017-01-20_1484870611.torrent`.
  * The rule is: `<domain>`/`<torrents-path from config>`/`<full_name>`-`<torrent-timestamp>`.torrent
  * `domain` and `torrents-path from config` are hardcoded in `launcher_config.py`
  * `full_name` and `torrent-timestamp` are taken from the mod entry in `metadata.json`
2. Download that `.torrent` file and store the torrent timestamp for future checks
3. Download all the mods with BitTorrent, using the `.torrent` files
4. Go through all the mods' directories and delete all the files not present in the `.torrent` file
5. Save all the files' sizes and timestamps for future checks

*Note: The timestamp is format is `YYYY-MM-DD-UnixTimestamp`. YYYY-MM-DD is deducted from the unix timestamp. This is done to make the date human-readable while retaining the accuracy of a timestamp.*

After all the synchronization process is done, the user is presented with the PLAY button to start the game.

## metadata.json

Minimal metadata.json:
```
{
    "protocol": "1.0",
    "launcher":
    {
        "full_name": "My Awesome Launcher",
        "foldername": "<yourlaunchername>_autoupdate",
        "torrent-timestamp": "2017-02-05_1486317382",
        "version": "1.8.0"
    },

    "teamspeak": "1.2.3.4:1234",

    "servers":
    [
        {
            "name": "My awesome Server",
            "ip": "1.2.3.4",
            "port": "1234",
            "password": "hackme",
            "teamspeak": "1.2.3.4:1234",
        }
    ],


    "mods":
    [
        {
            "full_name": "RHSAFRF",
            "foldername": "@RHSAFRF",
            "torrent-timestamp": "2017-01-20_1484870611"
        }
    ]
}
```

### Explanation of the values

Most of those values should hopefully be be self-explanatory. Here are the values that need more explanation:

`protocol` - If it ever changes, the users will get a popup saying they have to download the launcher manually. Used as a last chance fallback when something big has been messed up and the autoupdate mechanism does not work. Never used in the last 2 years :).

`launcher` - Section for describing the latest version of the launcher. `version` is compared with the local launcher version. If it is higher than the local value, an autoupdate is requested (UPGRADE button shown). `foldername` is the same values as with the mods below.

`teamspeak` - *(Optional)* Address to the Teamspeak server to connect when clicking play. If not present, will not connect to TS.

`servers` - List of servers to connect to. The ||| button will show a full list. Clicking PLAY will connect to the first server from the list.

`servers->[]->password` - *(Optional)* The password for the server. Yes. Plaintext :).

`servers->[]->teamspeak` - Address to the Teamspeak server to connect when connecting to this Arma 3 server. Overwrites the global `teamspeak value`.

`mods` - List of mods required to play the game. Can be empty but it makes no sense :).

`mods->[]->foldername` - Name of the top-level directory for the mod. All the mod files will be stored inside.

## Creating and updating mods

Note that if you don't want to impact users using the launcher at the moment you're updating, you can work on a temporary `metadata.json` file by setting a custom value of `metadata_path` the devmode file `devmode.conf` and then renaming the file on the server.

The most common operation - updating of the mods - has been automated. The other ones still have to be performed manually.



### Creating a new metadata.json
Just copy the minimal `metadata.json` from above and modify its values. There is no management interface for that (yet).

### Adding new servers and modifying current servers
As of now, you have to modify the file manually. There is no management interface for that (yet).
Don't forget about commas between server entries but not at the end!

### Adding new mods
As of now, you have to modify the file semi-manually. There is no management interface for that (yet).
Create a new entry for a mod, based on what is provided in the minimal metadata.json. Set `foldername` to the right directory name and ensure the mod files you want to upload are in the right sub-directory of the directory set in OPTIONS. You can set `torrent-timestamp` to any dummy value.
Don't forget about commas between mods entries but not at the end!

Then proceed as if you were updating the mods, below.

### Preparing for the mod update

* Open `devmode.conf` and set `create_torrents` to `true`.
* Fill all the values in the same section that are not marked as optional
* Remember about adding at least one torrent tracker. The one provided is an open tracker but you'll feel safer if you'll be using your own tracker.
* Setting webseeds is good for people who have torrent connections throttled by their ISP. If present, the launcher will try getting particular files using the http protocol from there.

### Updating mods

Note: As of now, due to a bug, you cannot make an auto-update of a launcher that is a signed executable. This applies to Frontline and TacBF as they are using signed executables. If you don't own any code signing certificate, you can safely ignore this notice.

Hopefully the steps below will eventually be merged to one and only step: "Click CREATE and follow instructions". This is my goal, actually.

1. Ensure all the mods you **DO NOT** want to update are up to date. For this, run the launcher once and and click INSTALL if visible (does not apply if it's your very first time adding mods and no mods are on the server yet). The PLAY button should be visible when running the launcher.
2. Ensure all the mods to be updated are present in the right directories and are all in a subdirectory of the directory set in OPTIONS.
3. Run the launcher and click CREATE. The launcher will then create new torrents of every mod that has changed in relation to cached data. New mods are considered as changed.
4. Check the confirmation box and confirm you want to upload the files. The launcher will then delete the old `.torrent` files of old mods, wait `server_torrent_delay` seconds and upload new `.torrent` files and, finally, update the metadata file with the right timestamps.
5. Restart the launcher, click INSTALL. This will start the syncing process, realize you have all the files and turn you into a torrent seeder that upload data.

Once you're seeding, you can start the download on your server and/or seedboxes. You are recommended to setup an rtorrent installation that will watch for new `.torrent` files and start downloading automatically (and remove [not stop!] torrents that have had `.torrent` files deleted).

Note: Depending on the torrent tracker (that's why you are recommended to have you private tracker set up) the tracker may take some time (up to a minute) to register the new torrent. You should refresh your torrent connection on your seedboxes if the upload is not starting within the first 20 seconds (Ctrl+T in single torrent view in rtorrent).
