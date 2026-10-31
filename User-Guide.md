# User Guide

How to use Moonfin on a Roku day to day: the remote inside the player, typing, finding things, and making the app look the way you want. For the first-time setup see [Getting Started](Getting-Started).

## The player with the remote

| Button | What happens |
|---|---|
| Left / Right | Skip back or forward by the **Skip Back Length** and **Skip Forward Length** (10 seconds each by default). Hold to keep seeking: after a few steps it moves 30, 60 and then 180 seconds at a time, and stops when you let go |
| Rewind / Fast Forward | Scrub. Press again to step through 3x, 15x and 50x. Press the opposite direction to slow down, and OK or Play to land where you are |
| Replay (the ↺ button) | Same as Rewind |
| Play/Pause | Play or pause |
| OK | Bring up the controls |
| Up | Bring up the controls with the buttons focused |
| Down | Bring up the controls with the progress bar focused |
| Back | Stop scrubbing or close whatever is open first, then leave the player |

When a **Skip Intro**, **Skip Credits** or **Up Next** prompt is on screen, OK takes it. With the controls up, the skip prompt sits just above the progress bar, and Up from the bar reaches it.

The skip lengths are under Settings > Playback > **Player**. With controls up, the buttons along the bottom cover audio and subtitle tracks, chapters, the episode browser, subtitle timing and the rest. Which buttons show, and their order, is under **Player Buttons** in the same screen.

### Choosing the audio language or subtitles

- Before pressing Play, the movie or episode page lets you pick the audio and subtitle track. Your pick is remembered for that title, and for the rest of a series on an episode.
- Inside the player, use the audio and subtitle buttons in the controls.
- Defaults live under Settings > Playback > **Audio** (default and fallback language, audio description) and **Subtitles** (Subtitle Mode, default and fallback language, prefer SDH).
- **Secondary Subtitles**, under Settings > Playback > Subtitles, shows a second text track above the first. The Subtitles button then asks whether you're picking the primary or the secondary track.
- Subtitles out of step with the picture: open the subtitle menu in the player controls, choose **Offset** and nudge it until it matches.

### Skipping intros, what plays next, and stopping

Under Settings > Playback > **Skipping & Autoplay**:

- **Intro Segments**, **Outro Segments** and the other segment rows decide whether each part is skipped on its own, offered as a button, or left alone. **Auto Hide Skip Button** hides the button after a few seconds.
- **Next Up Display** and **Up Next Card Timeout** control the countdown at the end of an episode, and **Replace Skip Outro with Next Up Display** merges the two prompts.
- **Still Watching Prompt** and **Autoplay Episode Limit** stop a series from running all night.
- **Cinema Mode** plays trailers or pre-rolls before a film when the server provides them, and **Cinema Mode Skip Button** offers a Skip button for each one.

The **Episodes** button in the player controls opens the season that's playing, so you can jump to another episode without leaving the player.

### Live TV

On channels that keep a rewind window, Left and Right skip back and forward inside it, and **Jump to Live** in the controls takes you back to live. The **Record** button in the controls records the program airing now or its series. Up opens the channel changer.

### Picture problems while playing

Under Settings > Playback > Quality & Decoding:

- **Bitrate Limit** caps the stream when your network can't keep up. Lower it if playback keeps stalling.
- **Max Resolution** does the same for a 1080p TV fed 4K files.
- **Compatibility** and **Force Transcoding** make the server convert everything, for the rare Roku that misreports what it can play.
- **Video Codec Support** and **Video Profile Level Support** are the manual overrides behind that.

If you want to know why something is transcoding, open **Playback Information** from the player controls. It says in plain words why, like a codec the Roku can't play or a bitrate over your limit.

## Typing on a Roku

Every text field opens Moonfin's own keyboard rather than the Roku one, unless you pick Native. Settings > General > **Keyboard Style** offers four:

- **Docked**, the default, fills the bottom of the screen and shows what you type above the keys.
- **Glass** is a frosted panel with larger keys.
- **Classic** is the original Moonfin keyboard.
- **Native** is the Roku's own keyboard.

A key on the keyboard itself switches style on the spot. The letter rows follow your language, holding a key offers accented versions, and there are symbol and number pages. Server addresses and usernames you used before are suggested as you type. Passwords never are.

On a Jellyfin server, Quick Connect avoids typing a password at all, see [Getting Started](Getting-Started#step-2-sign-in).

## Finding things

- **Search** on the navigation bar searches every connected server, and Seerr when it's set up. Posters load after the results, so it's fast.
- **In-library search** finds something inside one library without leaving it, and the **Sort & Filter** dialog there matches the other Moonfin apps.
- **Shuffle** shows five random picks from a library, a genre, or everything. **Genres** browses by category. Both buttons can be shown or hidden under Settings > Appearance > Navigation Bar.
- **Display**, in a library's header, picks vertical or horizontal scrolling, Poster, Thumbnail or Banner cards, and the poster size. **Folder View** sits under its Alphabet bar row and lists the library one folder at a time.
- **Group By** splits a movie or TV library by decade, genre, parental rating or studio. **Video Library Style**, **Music Library Style** and **Titles Under Posters** are under Settings > Appearance > Libraries.
- **Live TV** has a full screen guide with channel logos, and recordings play with a single press.

## Requesting movies and shows you don't have (Seerr)

When your server has Seerr connected through the Moonbase plugin, and you've turned it on and signed in under Settings > Integrations > Seerr, titles you don't own open the same page as the ones you do, with a **Request** button, a status chip, and per-season availability. Request opens one sheet with the 4K switch, the seasons and the advanced options. A requests and issues screen lists everything pending, approved and available. Setup steps are on [Seerr Setup](Seerr-Setup).

## Making the app look the way you want

| You want to change | Go to |
|---|---|
| Colors and overall look | Settings > Appearance > **App Theme** (built-in looks, the Theme Store and server-shared themes) and **Colors** |
| Backdrop blur and watched badges | Settings > Appearance: **Browsing Background Blur** and **Watched Indicators** |
| The clock | Settings > General > **Clock Display** |
| Where the navigation bar sits and what's on it | Settings > Appearance > **Navigation Bar**: top bar or sidebar, color and opacity, and which buttons show |
| The big banner at the top of Home | Settings > Appearance > Home Screen > **Media Bar**: six styles or off, sources, and what it shows |
| Which rows are on Home and in what order | Settings > Appearance > Home Screen > **Rows**, where every collection, genre and playlist can be its own row, and **Row Options** for each kind of row |
| Classic or modern rows and detail pages | Settings > Appearance > Home Screen > **Row Type**, and Settings > Appearance > Details Page > **Details Screen Style** |
| Spoilers | Settings > Appearance > Home Screen > **Hide Media Description** and **Prefer Thumbnails**, and the matching toggles under Details Page |
| Theme music on detail pages | Settings > Appearance > Details Page > **Theme Music** |
| Holiday effects on Home | Settings > Appearance > **Seasonal Effects** |

With the Moonbase plugin these choices sync to your other devices.

## More than one server

Sign in to each server from the server screen. With Settings > Appearance > Libraries > **Multi-Server Libraries** on, everything from your Jellyfin and Emby servers shows together and plays from whichever server has it. Your avatar on the navigation bar switches between users and servers.

## When something goes wrong

Settings > About > **Diagnostics & Logging** has **Diagnostic Logging**, a **View Logs** screen, and **Send Crash Reports to Server**, which uploads crash reports to your own server and nowhere else. [Common Problems](Common-Problems) lists the usual fixes.
