# Server requirements

You are going to need a server that has the following services running:

* http server
* ssh/sftp server
* torrent client, the best would be one that can start/remove (not only stop!) torrents as `.torrent` files are added and removed from a "watch" directory (tested with rtorrent)
* *(optional)* private torrent tracker (you can use a public tracker but they pick new torrents with a delay, which slows down the mod updating process considerably so it is recommended to have your own)

# File structure on the server
*Note: All those directories can be changed in `launcher_config.py` for your own launcher.*

However, in general, the file structure on the server is as follows:
```
www/                                                # <- http root, served as "/" from the browser
www/metadata.json                                   # <- Main source of information for the launcher
www/torrents/                                       # <- Directory containing all the torrents
www/torrents/@RHSAFRF-2017-01-20_1484870611.torrent # <- Example torrent for the @RHSAFRF mod
www/mods/                                           # <- Directory containing the mod files (for torrent webseeds)
www/mods/@RHSAFRF                                   # <- All files for @RHSAFRF (this path is declared in the torrent)
```

# Torrent client
You are expected to have a torrent client on the server to push your data to the clients.

Rtorrent has been tested and works well. Here is a sample minimal configuration (`.rtorrent.rc`) that is known to be working:
```
max_downloads_global = 2

# Watch a directory for new torrents, and stop those that have been
# deleted.
schedule = watch_directory,5,5,load_start=/<yourhomedirectory>/www/torrents/*.torrent
#schedule = tied_directory,6,5,start_tied=
schedule = untied_directory,7,5,remove_untied=

# Default session directory. Make sure you don't run multiple instance
# of rtorrent using the same session directory. Perhaps using a
# relative path?
session = /<yourhomedirectory>/.rtorrent

# Periodically save session data
schedule = session_save,240,300,session_save=

directory = /<yourhomedirectory>/www/mods
```

_Note: As of now, the torrent client is expected to start downloads when `.torrent` files are added to the watch directory and **delete** those downloads from the session when the `.torrent` files are removed. If it only stops them, it's going to be a mess after a few downloads._

_Note: The torrent client is **not** expected to remove those `.torrent` files itself - just watch them. Deluge seems to be removing them and will prevent the launcher clients to retrieve them, unless you copy them manually; but the whole launcher is about automation..._

# Launcher modus operandi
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

# metadata.json

Minimal metadata.json:
```
{
    "protocol": "1.0",
    "refresh": 600,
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
            "battleye": true,
            "teamspeak": "1.2.3.4:1234"
        }
    ],

    "mods":
    [
        {
            "full_name": "RHSAFRF",
            "foldername": "@RHSAFRF",
            "optional": false,
            "torrent-timestamp": "2017-01-20_1484870611"
        }
    ]
}
```

You can also have per-server mods:

```
    "servers":
    [
        {
            "name": "My awesome Server",
            "ip": "1.2.3.4",
            "port": "1234",
            "password": "hackme",
            "teamspeak": "1.2.3.4:1234",
            "background": "http://optional.background.image.com/path",
            "mods":
            [
                {
                    "full_name": "My Little Pony Mod",
                    "foldername": "@LittlePony",
                    "torrent-timestamp": "2017-01-20_1484870611"
                }
            ]
        }
    ],
```

Using per-server mods allows you to have a lightly modded server with a minimal amount of mods and another, highly modded server, where you can go crazy and add all mods you want. The players will only download the mods required to play **on the server they selected**.

## Explanation of the values

Most of those values should hopefully be be self-explanatory. Here are the values that need more explanation:

`protocol` - If it ever changes, the users will get a popup saying they have to download the launcher manually. Used as a last chance fallback when something big has been messed up and the autoupdate mechanism does not work. Never used in the last 2 years :).

`refresh` - *(Optional)* 10 minutes by default. Time (in seconds) after which the launcher will fetch the `metadata.json` file again and check if it has not changed. If it has changed, the launcher will restart what it was doing, but with new metadata. Useful if you have players that want to seed 24/7 or if you make last minute changes, while players are already downloading data. If you want to effectively disable this feature, set this value to a few hundred thousands :).

`launcher` - Section for describing the latest version of the launcher. `version` is compared with the local launcher version. If it is higher than the local value, an autoupdate is requested (UPGRADE button shown). `foldername` is the same values as with the mods below.

`teamspeak` - *(Optional)* Address to the Teamspeak server to connect when clicking play. If not present, will not connect to TS.

`servers` - List of servers to connect to. The ||| button will show a full list. Clicking PLAY will connect to the first server from the list.

`servers->[]->battleye - *(Optional)* connecting to the server will first run battleye on the user's machine. Turned on by default.

`servers->[]->password` - *(Optional)* The password for the server. Yes. Plaintext :).

`servers->[]->teamspeak` - Address to the Teamspeak server to connect when connecting to this Arma 3 server. Overwrites the global `teamspeak value`.

`servers->[]->background` - *(Optional)* The background image of the launcher while a particular server is selected. Remember that those images are cached!!! If you want to submit another image, you *have* to use another url, otherwise some players will have the newest image while other will have the old version. If no background are present (or the image is invalid) the default background will be shown. If the image is invalid, the launcher will try to download that image each time the server is selected (in the hopes, the image has been fixed).

`servers->[]->mods` - Per server mods that will be *added* to the global mods list if the player has selected this server. The syntax is the same as with `mods` below.

`mods` - List of mods required to play the game. Can be empty but it makes no sense :) (unless you have per-server mods set up).

`mods->[]->foldername` - Name of the top-level directory for the mod. All the mod files will be stored inside.

`mods->[]->optional` - *(Optional)* The mod will be marked as optional and users will have possibility to enable it in the OPTIONS screen. Optional mods are turned off by default and are *not* downloaded unless the user says so.

# Creating and updating mods

*Note that if you don't want to impact users using the launcher at the moment you're updating, you can work on a temporary `metadata.json` file by setting a custom value of `metadata_path` in [[the devmode file|Running-and-making-changes-to-the-launcher#devmodeconf]] `devmode.conf` and then renaming the file on the server.*

The most common operation - updating of the mods - has been automated. The other ones still have to be performed manually.

## Creating a new metadata.json
Just copy the minimal `metadata.json` from above and modify its values. There is no management interface for that (yet).

### Creating the launcher autoupdate entry
This is somewhat trickier because that directory is normally hidden to prevent regular users from messing its contents.
In the future, this should be automated. Creting that entry is only a one-time task.

1. Go to: C:\\Users\\`yourusername`\\AppData\\Local\\`settings_directory`
2. Create the directory that you specified in metadata.json in `launcher->foldername`
3. Put your launcher executable in there.

Your path should look like this:
C:\\Users\\`yourusername`\\AppData\\Local\\`settings_directory`\\`foldername`\\`launcher_executable`.exe

For example: 
`C:\Users\Peter\AppData\Local\MyAwesomeLauncher\awesomelauncher_autoupdate\AwesomeLauncher.exe`

*Legend:*
* `yourusername` - Your windows username.
* `settings_directory` - set in launcher_config.py
* `foldername` - set in metadata.json
* `launcher_executable` - set in launcher_config.py

## Adding new servers and modifying current servers
As of now, you have to modify the file manually. There is no management interface for that (yet).
Don't forget about commas between server entries but not at the end!

## Adding new mods
As of now, you have to modify the file semi-manually. There is no management interface for that (yet).

Create a new entry for a mod, based on what is provided in the minimal metadata.json. Set `foldername` to the right directory name and ensure the mod files you want to upload are in the right sub-directory of the directory set in OPTIONS. You can set `torrent-timestamp` to any dummy value.

Don't forget about commas between mods entries but not at the end!

Then proceed as if you were updating the mods, below.

## Updating mods

### Preparing for the mod update

* Open [[devmode.conf|Running-and-making-changes-to-the-launcher#devmodeconf]] and set `create_torrents` to `true`.
* Fill all the values in the same section that are not marked as optional
* Remember about adding at least one torrent tracker. The one provided is an open tracker but you'll feel safer if you'll be using your own tracker.
* Setting webseeds is good for people who have torrent connections throttled by their ISP. If present, the launcher will try getting particular files using the http protocol from there.

### The update

Hopefully the steps below will eventually be merged to one and only step: "Click CREATE and follow instructions". This is my goal, actually.

0&#46; Ensure all the mods you **DO NOT** want to update are up to date. For this, run the launcher once and and click INSTALL if visible (does not apply if it's your very first time adding mods and no mods are on the server yet). The PLAY button should be visible when running the launcher. Close the launcher.

1. Ensure all the mods to be updated are present in the right directories and are all in a subdirectory of the directory set in OPTIONS.
2. Run the launcher and click CREATE. The launcher will then create new torrents of every mod that has changed in relation to cached data. New mods are considered as changed.
3. Check the confirmation box and confirm you want to upload the files. The launcher will then delete the old `.torrent` files of old mods, wait `server_torrent_delay` seconds and upload new `.torrent` files and, finally, update the metadata file with the right timestamps.
4. Restart the launcher, click INSTALL. This will start the syncing process, realize you have all the files and turn you into a torrent seeder that upload data.

Once you're seeding, you can start the download on your server and/or seedboxes. It is recommended to setup an rtorrent installation that will watch for new `.torrent` files and start downloading automatically (and remove [not stop!] torrents that have had `.torrent` files deleted).

*Note: Depending on the torrent tracker (that's why it is recommended to have your private tracker set up) the tracker may take some time (up to a minute) to register the new torrent. You should refresh your torrent connection on your seedboxes if the upload is not starting within the first 20 seconds (Ctrl+T in single torrent view in rtorrent).*

### Uploading the launcher self-update
As mentioned earlier, the launcher is located in a separate directory, to prevent regular users from messing things up (this is only a download location, it does not impact anything else).

0&#46; **Disable seeding** in the launcher, otherwise your new launcher will get overwritten by the old one before you are able to create the torrent (while seeding).

1. Go to: C:\\Users\\`yourusername`\\AppData\\Local\\`settings_directory`\\`foldername`
2. Put your updated launcher executable in there.
3. Do the update, the usual way

Example path: 
`C:\Users\Peter\AppData\Local\MyAwesomeLauncher\awesomelauncher_autoupdate\AwesomeLauncher.exe`

*Legend:*
* `yourusername` - Your windows username.
* `settings_directory` - set in launcher_config.py
* `foldername` - set in metadata.json
* `launcher_executable` - set in launcher_config.py

### TFAR special note
There is a special hook for installing TFAR and TFAR-like mods.

If **any** mod contains a file with the `.ts3_plugin` extension, that mod will be marked as TFAR-like and the launcher will install that plugin after each install and update (if the file has changed).

If you want your mod to have TFAR features, put a (valid) `.ts3_plugin` inside. Either copy that file from TFAR release page, or see Teamspeak documentation for how to package your own plugin.

## Updating checklist (TL;DR)

*Note: if you skipped the paragraph above about updating to save yourself 3 minutes of your life and then you mess this up, that's your problem and you're on your own!*

1. Disable seeding in the launcher.
2. Put the updated versions of the mods (and/or the new launcher) in the right directories.
3. Run the launcher, click CREATE (the INSTALL button should be visible but don't click it!).
4. Look at the popup and **verify** that you only want to update the mods listed. Click OK.
5. Restart the launcher and enable seeding to upload the bulk of the data to the server.