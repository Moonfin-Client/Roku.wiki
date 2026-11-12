# Installation and Sideloading

The **Roku Channel Store** is the way to install Moonfin. It takes a minute, needs no computer, and updates itself from then on. Sideloading is only for people who want a build before it reaches the store.

Once installed, [Getting Started](Getting-Started) walks you through connecting to your server.

## The easy way: the Channel Store

**On the Roku:** press Home on the remote, go to **Streaming Channels** (or **Search** on newer Roku OS versions), search for **Moonfin**, open it and choose **Add channel**. It appears at the end of your home screen row.

**From a browser or phone:** open the [Moonfin store page](https://channelstore.roku.com/details/92a83c9f4112b76a7bcee3dc076254ca:3251a91bf7af7339652d5409ccfdcb39/moonfin), sign in with the Roku account your device uses, and click **Add channel**. The Roku installs it the next time it checks in, usually within a minute. If it doesn't show up, restart the Roku from Settings > System > Power > System restart.

Updates arrive on their own through the store. There is nothing to do.

## Does my Roku work?

Moonfin needs **Roku OS 9.1 or newer**, which covers most devices sold from 2018 onwards. Check yours under Settings > System > About.

| Device | Supported models |
|---|---|
| Roku TV (TCL, Hisense, Sharp, Philips, Onn and others) | 2018 and newer |
| Roku Streaming Stick and Streaming Stick 4K | 2018 and newer |
| Roku Ultra | All models |
| Roku Express and Express 4K | 2019 and newer |
| Roku Streambar and Streambar Pro | All models |

Moonfin for Roku connects to **Jellyfin** servers (10.9 or newer, and it is ready for Jellyfin 12), to **Emby** servers, to **Plex** servers and to **Silo** servers. Watch Parties on a Silo server need Roku OS 16 or newer.

## Sideloading a build from GitHub

Sideloading puts a release file onto the Roku by hand, using the Developer Mode that is built into every Roku. You need a computer or phone on the same Wi-Fi as the Roku and nothing else. Do this only if you want a newer build than the store has.

### Step 1: Turn on Developer Mode

1. On the Roku home screen, with nothing selected, press this sequence on the remote: **Home, Home, Home, Up, Up, Right, Left, Right, Left, Right**.
2. A Developer Settings screen appears. Choose **Enable installer and restart**.
3. Read the developer agreement and choose **I Agree**.
4. Make up a **webserver password** when asked, and write it down. You will type it into a browser in a moment.
5. The Roku restarts. Developer Mode stays on until you turn it off, it doesn't expire.

If the sequence doesn't take, make sure you are on the Roku home screen with no menu open, and press the buttons at a steady pace.

### Step 2: Find the Roku's address

On the Roku go to Settings > Network > **About**. Note the **IP address**, something like `192.168.1.50`. The Developer Settings screen from Step 1 also shows it.

### Step 3: Install the file

1. Download the newest `Moonfin_Roku_v<version>.zip` from the [Releases page](https://github.com/Moonfin-Client/Roku/releases/latest). Releases up to 2.1.0 call it `moonfin-roku-v<version>.zip`. Don't unzip it.
2. On a computer or phone on the same Wi-Fi, open a browser and go to `http://<the Roku's IP address>`, for example `http://192.168.1.50`.
3. Sign in. The username is `rokudev` and the password is the one you made in Step 1.
4. On the **Installer** page, click **Upload**, choose the zip, then click **Install**.
5. Moonfin opens on the TV by itself. From now on it is also on the home screen.

### Things worth knowing about sideloads

- A Roku holds **one sideloaded channel at a time**. Installing another sideloaded channel replaces Moonfin. The store version can sit next to it, they don't conflict.
- To **update** a sideload, repeat Step 3 with the newer file. Your servers, sign-ins and settings are kept.
- Sideloaded builds don't update themselves and don't tell you about new versions. Check the Releases page, or switch back to the store version.
- To **remove** a sideload, open `http://<Roku IP>` again and click **Delete** on the Installer page, or turn Developer Mode off with the same remote sequence.

## Which should I use?

Use the store. Sideload only when a fix you need is on GitHub and not yet in the store, then go back to the store version when it catches up. Both keep your settings, because settings live on the device and, with the Moonbase server plugin, on your server.
