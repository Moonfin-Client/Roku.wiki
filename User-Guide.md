# User Guide

How to use Moonfin on a Roku day to day: the remote inside the player, typing, finding things, and making the app look the way you want. For the first-time setup see [Getting Started](Getting-Started).

## The player with the remote

| Button | What happens |
|---|---|
| Left / Right | Skip back or forward by the **Skip Back Length** and **Skip Forward Length** (10 seconds each by default) |
| Rewind / Fast Forward | Scrub. Press again to step through 3x, 15x and 50x. Press the opposite direction to slow down, and OK or Play to land where you are |
| Replay (the ↺ button) | Same as Rewind |
| Play/Pause | Play or pause |
| OK | Bring up the controls |
| Up | Bring up the controls with the buttons focused |
| Down | Bring up the controls with the progress bar focused |
| Back | Stop scrubbing or close whatever is open first, then leave the player |

When a **Skip Intro**, **Skip Credits** or **Up Next** prompt is on screen, OK takes it.

The skip lengths are under Settings > Playback > **Video Playback Preferences**. With controls up, the buttons along the bottom cover audio and subtitle tracks, chapters, subtitle timing and the rest. Which buttons show, and their order, is under **Player Buttons** in the same screen.

### Choosing the audio language or subtitles

- Before pressing Play, the movie or episode page lets you pick the audio and subtitle track. Your pick is remembered for the rest of a series.
- Inside the player, use the audio and subtitle buttons in the controls.
- Defaults live under Settings > Playback > **Audio Preferences** (preferred and fallback language, audio description) and **Subtitle Preferences** (Subtitle Mode, default and fallback language, prefer SDH).
- Subtitles out of step with the picture: open **Adjust Subtitle Timing** from the player controls and nudge the offset until it matches.

### Skipping intros, what plays next, and stopping

Under Settings > Playback > **Automation & Queue**:

- **Media Segment Actions** decide whether intros and credits are skipped on their own, offered as a button, or left alone.
- **Up Next Card** and its timeout control the countdown at the end of an episode, and **Replace Skip Outro With Up Next** merges the two prompts.
- **Are You Still Watching Popup** and **Autoplay Episode Limit** stop a series from running all night.

**Cinema Mode** under Settings > Playback plays trailers or pre-rolls before a film when the server provides them.

### Picture problems while playing

Under Settings > Playback > Video Playback Preferences:

- **Bitrate Limit** caps the stream when your network can't keep up. Lower it if playback keeps stalling.
- **Maximum Resolution** does the same for a 1080p TV fed 4K files.
- **Compatibility** and **Force Transcoding** make the server convert everything, for the rare Roku that misreports what it can play.
- **Video Codec Support** and **Video Profile Level Support** are the manual overrides behind that.

## Typing on a Roku

Every text field opens Moonfin's own keyboard rather than the Roku one. The letter rows follow your language, holding a key offers accented versions, and there are symbol and number pages. Server addresses and usernames you used before are suggested as you type. Passwords never are.

On a Jellyfin server, Quick Connect avoids typing a password at all, see [Getting Started](Getting-Started#step-2-sign-in).

## Finding things

- **Search** on the navigation bar searches every connected server, and Seerr when it's set up. Posters load after the results, so it's fast.
- **In-library search** finds something inside one library without leaving it, and the **sort and filter** dialog there matches the other Moonfin apps.
- **Shuffle** shows five random picks from a library, a genre, or everything. **Genres** browses by category. Both buttons can be shown or hidden under Settings > Moonfin Settings > Navigation.
- **Display**, in a library's header, picks vertical or horizontal scrolling, Poster, Thumbnail or Banner cards, and the poster size. **Folder View** sits under its Alphabet bar row and lists the library one folder at a time.
- **Group By** splits a movie or TV library by decade, genre, parental rating or studio. **Titles Under Posters** is under Settings > User Interface > Libraries.
- **Live TV** has a guide with channel logos, and recordings play with a single press.

## Requesting movies and shows you don't have (Seerr)

When your server has Seerr connected through the Moonbase plugin, and you've turned it on and signed in under Settings > Moonfin Plugin > Seerr, titles you don't own open the same page as the ones you do, with a **Request** button (and 4K when offered), a status chip, and per-season availability. A requests and issues screen lists everything pending, approved and available. Setup steps are on [Seerr Setup](Seerr-Setup).

## Making the app look the way you want

| You want to change | Go to |
|---|---|
| Colours and overall look | Settings > User Interface > General Style > **Theme** (built-in looks, the Theme Store and server-shared themes) and **Colors** |
| Backdrop blur, watched badges, the clock | Same screen: **Browsing Backdrop Blur**, **Watched Indicators**, **Clock** |
| Where the navigation bar sits and what's on it | Settings > Moonfin Settings > **Navigation**: sidebar or top bar, colour and opacity, and which buttons show |
| The big banner at the top of Home | Settings > Moonfin Settings > **Media Bar**: six styles or off, sources, and what it shows |
| Which rows are on Home and in what order | Settings > Moonfin Settings > Home Screen > **Home Row Sections**, **Home Row Toggles**, and the pickers for one specific collection, genre or playlist |
| Classic or modern rows and detail pages | Home Screen > **Home Rows Style**, and Settings > User Interface > Details Screen > **Detail Screen Style** |
| Spoilers | Home Screen > **Hide Overview Description** and **Prefer Thumbnails**, and the matching toggles under Details Screen |
| Theme music on detail pages | Settings > Moonfin Settings > **Theme Music** |

With the Moonbase plugin these choices sync to your other devices.

## More than one server

Sign in to each server from the server screen. With Settings > User Interface > Libraries > **Multi-Server Libraries** on, everything shows together and plays from whichever server has it. Your avatar on the navigation bar switches between accounts and servers.

## When something goes wrong

Settings > Moonfin Settings > **Diagnostics** has **Diagnostic Logging**, a **View Logs** screen, and **Send Crash Reports**, which uploads crash reports to your own server and nowhere else. [Common Problems](Common-Problems) lists the usual fixes.
