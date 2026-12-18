# Getting Started

Moonfin is on your Roku. This page gets you from the first screen to watching something, in about five minutes with the remote. If it isn't installed yet, see [Installation and Sideloading](Installation-and-Sideloading).

## Have these ready

1. **A Jellyfin, Emby, Plex or Silo server** that is switched on.
2. **The server's address**, for Jellyfin, Emby and Silo. It's the same thing you type in a web browser to reach it, for example `192.168.1.100:8096` at home or `https://jellyfin.example.com` from anywhere. Plex finds your servers from your Plex account, so you don't need one there.
3. **A username and password** on that server. If someone else runs it, ask them. On Emby, an Emby Connect account linked to the server works too. On Plex, you sign in with your Plex account. On Silo, a code you approve on another device signed in to Silo works too.

Don't know the address? On the computer that runs the server, open its web page and copy what's in the browser's address bar, up to the first single slash. Or ask the person who runs it.

## Step 1: Pick your server

1. Open Moonfin. Servers you've used before are under **Saved Servers**, and servers on the same network as the Roku appear under **Discovered Servers**, Plex ones included. Select yours and skip to Step 2.
2. Otherwise choose **Add Server**. It asks how you want to connect:
   - **Server Address** for Jellyfin, Emby or Silo. Type the address. `http://` is optional and so is the port when it's the standard 8096. Both shapes work: `192.168.1.100:8096` or `https://example.com/jellyfin`. A reverse-proxy path like `/emby` is kept. Moonfin checks the address and shows the server's name, type and version before you continue.
   - **Sign in with Plex** to use your Plex account. See below.
   - **Emby Connect** to sign in with your Emby account. See below.

**Using Plex?** Choose **Sign in with Plex**. On a phone or computer, go to plex.tv/link and enter the code on the screen, or scan the QR code with a phone that's signed in to Plex. You can also choose **Sign in with a password** and use your Plex email or username and password, two-step verification included. Then pick your server under **Select a Server**. With only one server on the account, Moonfin connects to it on its own. Typing a Plex server's address in Server Address, or picking a Plex server under Discovered Servers, also takes you to Plex sign-in.

**Using Emby Connect?** Choose **Emby Connect**, sign in with your Emby username or email and password, and pick one of the servers linked to that account. Moonfin signs you in to that server directly, so you can skip Step 2. Your Emby Connect password is not saved, only the sign-in for that one server.

**Unable to connect to server** means the Roku couldn't reach that address. Open the same address in a browser on your phone while on the same Wi-Fi. If the browser can't reach it either, the address or the network is the problem, not the Roku. See [Common Problems](Common-Problems#cant-reach-the-server).

To remove a saved server, hold OK on it, then confirm.

## Step 2: Sign in

**Who's watching?** shows the users on the server as a carousel. Press Left and Right to move through them and OK on yours, or choose **Add User** to type a name. Under each face it says **Signed in on this device**, **Password required** or **PIN required**. On a Jellyfin or Silo server the sign-in screen then has **Quick Connect** and **Password**. Quick Connect is the default whenever the server supports it, because it saves typing a password with a remote.

**With Quick Connect:**

1. The screen shows a short code, with a QR code beside it.
2. Scan the QR code with a phone that's already signed in to the same server, and approve with one tap. Or open the Jellyfin web page on a phone or computer where you're signed in, click your user icon at the top right, choose **Quick Connect**, type the code and confirm.
3. The Roku signs in on its own within a few seconds.

If the server has Quick Connect turned off, the screen says **Quick Connect is disabled** and shows the password form. The server admin can turn it on under Dashboard > General in Jellyfin.

**With a password:** choose **Password**, type it and choose **Sign In**. If you picked your name on Who's watching?, Moonfin only asks for the password.

**On an Emby server:** type your username and password for that server and choose **Sign In**. Emby has no Quick Connect.

**On a Silo server:** Quick Connect shows Silo's 8-digit code and a QR code for Silo's approval page. Scan it with a phone signed in to Silo, or open that page on another device, and approve. Or choose **Password** and sign in with your Silo password. A temporary password asks you to choose a new one. A household with more than one profile then opens on Who's watching, and a locked profile asks for its PIN. Leave **Remember PIN on this device** on if you don't want to type it every time.

**On a Plex server:** Plex Home members show up on Who's watching? with their Plex avatars once someone has signed in with Plex on this Roku. Members with a PIN enter it to sign in.

**If your account has a PIN**, Moonfin asks for it after you sign in. See Settings > Account > PIN Code.

Moonfin stays signed in afterwards. Settings > Account has **Auto Login** and **Save Credentials** if you'd rather it asked every time.

## Step 3: Answer the setup wizard

Right after the first sign-in Moonfin asks how you want it to look. Each step lists its choices next to a large live preview built from your own library, so pick what looks nice. Up and Down preview a choice, and OK picks it. Nothing is permanent. Each step shows where the same setting lives in Settings, and Settings > About > **Run setup again** replays the wizard. Choose **Skip setup**, or press Back twice, to accept the defaults.

| Question | What it decides |
|---|---|
| Where should navigation go? | Top Bar or Left Sidebar |
| How should the top bar look? Or the sidebar, if you picked that | Classic, Tabline or Atlas for the top bar, and Classic, Reel or Mosaic for the sidebar |
| How should the top of your Home screen look? | The media bar style: Moonfin, MakD, Bookshelf, Gallery, Banner, Aya, or Off |
| How should your rows look? | Classic (compact), Modern (larger cards with titles underneath) or Carousel (Modern cards over a panel with the title's details) |
| How should a movie or show look when you open it? | The details screen style: Classic, Modern, Spotlight, Nouveau, Minimalist, Stage, Premiere, Quick Look, Frost, or Marquee |
| You're set | A color theme, plus optional playback languages: your audio language, subtitle mode and subtitle language. When the server has no Moonbase, **Add Moonbase to your server** explains what it adds. A Jellyfin admin can install it and restart the server from there, and anyone else gets a QR code for the install guide |

The wizard skips anything you already answered on another device with the Moonbase plugin, so a second Roku on the same account often sees nothing at all.

## Step 4: Find your way around

- **Home** shows the media bar on top, then Continue Watching, Next Up and the latest additions from each library.
- **The navigation bar** holds Home, Search, your libraries, and optional Surprise Me, Genres and Favorites buttons. Your avatar on the bar switches users.
- **Select a poster** to open its page. From there you can Play, Resume, pick audio and subtitle tracks before playing, mark a Favorite, and see the cast, chapters and similar titles.
- **Settings** is in the navigation bar. It's organized like the other Moonfin apps: Account, General, Appearance, Playback, Integrations and About.
- On the remote, **Back** goes back one screen and **Home** leaves the app. Inside the player, Left and Right skip, holding them seeks faster, Up and Down bring up the controls, and Rewind and Fast Forward skip too. The [User Guide](User-Guide#the-player-with-the-remote) has the full list.

## Step 5: Settings worth a look on day one

You don't have to change any of these. They're the ones people most often want.

| If you... | Look at |
|---|---|
| Have the Moonbase plugin on your server | Settings > Account > Settings Sync > **Enable Plugin**. Your theme, rows and settings then follow you between devices, and Seerr, extra ratings and list rows become available |
| Want different rows on Home, or a different order | Settings > Appearance > Home Screen > **Rows** and **Row Options** |
| Want the skip buttons to jump a different amount | Settings > Playback > Player > **Skip Forward Length** and **Skip Back Length** |
| Have a slow connection to the server, or the picture keeps stalling | Settings > Playback > Quality & Decoding > **Bitrate Limit** |
| Watch with subtitles | Settings > Playback > Subtitles > **Subtitle Mode** and **Default Subtitle Language** |
| Have a soundbar or receiver | That's set on the Roku itself: Settings > Audio. Moonfin follows what the Roku reports |
| Have Seerr on your server | Settings > Integrations > Seerr > **Enable Seerr**, then sign in under **Account & Sign In**. See [Seerr Setup](Seerr-Setup) |
| Want a different look later | Settings > Appearance > **App Theme** and **Colors** |
| Prefer another on-screen keyboard | Settings > General > **Keyboard Style** |
| Share the Roku | Settings > Account, and use the avatar on the navigation bar to switch users |
| Have kids using the Roku | Settings > Account > **Kids Mode**, a simpler app locked with a PIN, and **Parental Controls** to block ratings. See [Kids Mode](User-Guide#kids-mode) |

## Things that need the server side

Some features only appear once the server has the pieces they need. Ask whoever runs the server if you want them.

- **The Moonbase server plugin** ([install guide](https://github.com/Moonfin-Client/Plugin/wiki/Installation)) adds settings and home layout sync between devices, Seerr, extra rating sources, Reviews, IMDb and TMDB list rows, Upcoming calendar rows, sign in PINs that work on every device, on-screen messages from your admin, notifications, themes shared by your server, a set of avatars, Watch Parties, Smart Search, poster labels and the Calendar. Watch Parties, the Calendar and the Upcoming rows need version 3.1.0. It comes in a Jellyfin edition and an Emby edition. Browsing and playback work without it on both. Plex servers can't run it, but Moonbase for Plex, a companion service that runs next to Plex Media Server, brings settings sync, extra rating sources, Reviews, messages from your admin, Smart Search, the Calendar and Watch Parties. Seerr isn't available on Plex in the Roku app yet. Silo has Moonbase for Silo, which adds settings sync, messages, themes and extra ratings, and the Roku needs it for Silo's requests too. Silo's own Watch Party works without it.
- **Seerr** is connected inside the Moonbase plugin. On the Roku you only turn it on and sign in. See [Seerr Setup](Seerr-Setup).

## What next

- The [User Guide](User-Guide) covers the remote inside the player, typing on the Roku, and making the app look the way you want.
- If something doesn't work, [Common Problems](Common-Problems) has the usual fixes.
