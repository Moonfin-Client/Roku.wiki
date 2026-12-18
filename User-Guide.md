# User Guide

How to use Moonfin on a Roku day to day: the remote inside the player, typing, finding things, and making the app look the way you want. For the first-time setup see [Getting Started](Getting-Started).

## The player with the remote

| Button | What happens |
|---|---|
| Left / Right | Skip back or forward by the **Skip Back Length** and **Skip Forward Length** (10 seconds each by default), and bring up the controls on the progress bar. Hold to keep seeking: after a few steps it moves 30, 60 and then 180 seconds at a time, and stops when you let go |
| Left / Right on the progress bar | Move through the video by the **Seek Step**, with a preview, and OK lands there. **Pause While Scrubbing** holds the picture still meanwhile |
| Rewind / Fast Forward | Skip back or forward like Left and Right. With **Cinema Mode Skip Button** on, Fast Forward skips a pre-roll |
| Instant Replay | Same as Rewind |
| Play/Pause | Play or pause |
| OK | Play or pause, and bring up the controls |
| Up / Down | Bring up the controls with the progress bar focused, or the skip prompt when one is showing. With **Quick Subtitle Toggle** on, Up switches subtitles on and off instead while the controls are hidden, except on Live TV |
| Back | Close whatever is open first, then hide the controls, then leave the player |

When a **Skip Intro**, **Skip Credits** or **Up Next** prompt is on screen, OK takes it. With the controls up, the skip prompt sits just above the progress bar, and Up from the bar reaches it. Down from the bar moves to the buttons.

The skip lengths, **Seek Step** and **Pause While Scrubbing** are under Settings > Playback > **Player**. With the controls up, the row of round buttons along the bottom covers audio and subtitle tracks, chapters, the episode browser, Cast & Crew, favorites, a bitrate cap, Playback Information and the rest. Which buttons show, and their order, is under **Player Buttons** in the same screen.

### Choosing the audio language or subtitles

- Before pressing Play, the movie or episode page lets you pick the audio and subtitle track. Your pick is remembered for that title, and for the rest of a series on an episode.
- Inside the player, use the audio and subtitle buttons in the controls.
- Defaults live under Settings > Playback > **Audio** (default and fallback language, **Original Language** to hear each title as it was made, audio description) and **Subtitles** (Subtitle Mode, default and fallback language, prefer SDH).
- **Secondary Subtitles**, under Settings > Playback > Subtitles, shows a second text track above the first. The Subtitles button then asks whether you're picking the primary or the secondary track.
- Subtitles out of step with the picture: open the subtitle menu in the player controls, choose **Offset** and nudge it until it matches. On Silo, **Sync to audio** in the same menu has the server line them up for you.
- Missed a line? Turn on **Subtitles on Short Rewind** under Settings > Playback > Subtitles. With subtitles off, going back 30 seconds or less shows them until playback catches up.

### Skipping intros, what plays next, and stopping

Under Settings > Playback > **Skipping & Autoplay**:

- **Intro Segments**, **Outro Segments** and the other segment rows decide whether each part is skipped on its own, offered as a button, or left alone. **Auto Hide Skip Button** hides the button after a few seconds.
- **Next Up Display** and **Up Next Card Timeout** control the countdown at the end of an episode, and **Replace Skip Outro with Next Up Display** merges the two prompts.
- **Still Watching Prompt** and **Autoplay Episode Limit** stop a series from running all night.
- **Cinema Mode** plays trailers or pre-rolls before a film when the server provides them, and **Cinema Mode Skip Button** offers a Skip button for each one. **Cinema Mode for episodes** plays them before TV episodes too.

The **Episodes** button in the player controls opens the season that's playing, so you can jump to another episode without leaving the player. While a playlist plays, **Playback queue** shows the rest of it, and picking a title jumps there.

### Live TV

On channels that keep a rewind window, Left and Right skip back and forward inside it, and **Jump to Live** in the controls takes you back to live. The **Record** button in the controls records the program airing now or its series. Up opens the channel changer.

If the program on a channel is being recorded, opening the channel from the guide asks whether to **Watch from the start** or **Watch channel live**. In the guide, hold Up or Down to move a page at a time. With Moonbase, the recordings screen has **Mine** and **Everyone** tabs, so yours don't get lost among everyone else's.

### Picture problems while playing

Under Settings > Playback > Quality & Decoding:

- **Bitrate Limit** caps the stream when your network can't keep up. Lower it if playback keeps stalling.
- **Max Resolution** does the same for a 1080p TV fed 4K files.
- **Compatibility** and **Force Transcoding** make the server convert everything, for the rare Roku that misreports what it can play.
- **Video Codec Support** and **Video Profile Level Support** are the manual overrides behind that.

If you want to know why something is transcoding, open **Playback Information** from the player controls. It says in plain words why, like a codec the Roku can't play or a bitrate over your limit. **Show Playback Stats** in there keeps live network and buffer numbers on screen while you watch.

## Typing on a Roku

Every text field opens Moonfin's own keyboard rather than the Roku one, unless you pick Native. Settings > General > **Keyboard Style** offers four:

- **Docked**, the default, fills the bottom of the screen and shows what you type above the keys.
- **Glass** is a frosted panel with larger keys.
- **Classic** is the original Moonfin keyboard.
- **Native** is the Roku's own keyboard.

A key on the keyboard itself switches style on the spot. The letter rows follow your language, holding a key offers accented versions, and there are symbol and number pages. Server addresses and usernames you used before are suggested as you type. Passwords never are.

On a Jellyfin server, Quick Connect avoids typing a password at all, see [Getting Started](Getting-Started#step-2-sign-in).

## Finding things

- **Search** on the navigation bar searches every connected server, and Seerr when it's set up. Posters load after the results, so it's fast. When a server admin has turned on Smart Search in Moonbase, a few words describing what you want bring up a **Smart Search** row first, and **Smart Search on Seerr** for titles you don't have.
- **In-library search** finds something inside one library without leaving it, and the **Sort & Filter** dialog there matches the other Moonfin apps.
- **Surprise Me** helps when you can't decide. Answer a few quick questions, like a movie or a show and how much time you have, and it picks something that fits. **Random** skips the questions, and **Not this one** picks again. **Genres** browses by category. Both buttons can be shown or hidden under Settings > Appearance > Navigation Bar.
- **Display**, in a library's header, picks vertical or horizontal scrolling, Poster, Thumbnail or Banner cards, and the poster size. **Folder View** sits under its Alphabet bar row and lists the library one folder at a time.
- **Group By** splits a movie or TV library by decade, genre, parental rating or studio. **Video Library Style**, **Music Library Style** and **Titles Under Posters** are under Settings > Appearance > Libraries.
- **Live TV** has a full screen guide with channel logos, and recordings play with a single press.

## Requesting movies and shows you don't have (Seerr)

When your server has Seerr connected through the Moonbase plugin, and you've turned it on and signed in under Settings > Integrations > Seerr, titles you don't own open the same page as the ones you do, with a **Request** button, a status chip, and per-season availability. Request opens one sheet with the 4K switch, the seasons and the advanced options. A requests and issues screen lists everything pending, approved and available. A download that's stuck says why on its download bar, like **Stalled** or **Queued**, and **Favorites** has a **Watchlist** tab of your Seerr watchlist. On a Silo server the same screens use Silo's own requests, and the button reads **Requests**. Setup steps are on [Seerr Setup](Seerr-Setup).

## The calendar

When Moonbase 3.1.0 on your server can read Sonarr and Radarr, set up as on [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the plugin wiki, a **Calendar** button joins the navigation bar. It opens in the style picked under Settings > Integrations > **Calendar** > **Calendar style**. The **See All** card at the end of the Upcoming rows on Home opens its month grid.

In **Agenda**, the tabs at the top switch between **Upcoming** and **Recently aired**, and the right half of the screen previews whatever you're on, with **Play** when it's on the server, **Go to Series** or **Movie details**, and **Request** for titles you don't have. Press Right to reach those buttons and Left to go back to the list. OK on a row opens it, or plays it if **Selecting an item** is set to **Play when in library**. **Full calendar**, at the right end of the tabs, shows the whole month. Move to a day to see what's on it, and press OK on a day with entries to move into them. Moving onto one of the grayed days from the month before or after switches to that month.

Everything else, like which entries show, **Spoiler safe**, **My shows** and the first day of the week, is under Settings > Integrations > **Calendar**, and it syncs to your other TVs. **Show Calendar Button** is under Settings > Appearance > Navigation Bar. The **See All card** is under Settings > Appearance > Home Screen > Upcoming Calendars, and **Next air date at the end** is under Settings > Playback > Skipping & Autoplay.

## Watching together (Watch Parties)

A watch party plays the same movie or episode for everyone in it, each on their own device, and keeps you all in step. Your server needs Moonbase 3.1.0, or Moonbase for Plex. Silo has a Watch Party of its own, and Jellyfin's SyncPlay groups work too, both covered further down.

Settings > Playback > **Watch Parties** has the **Watch Parties** switch, on by default, and **Open Watch Parties**, which opens the Watch Parties screen. Back from there returns to the settings page. That page only shows when the server has parties turned on. While parties are running, a **Watch Parties** row also leads Home. On Jellyfin the navigation bar's button is **SyncPlay**, which is a separate thing, see [SyncPlay on Jellyfin](#syncplay-on-jellyfin).

### Starting a party

**Watch with group** on a movie, episode, series or season's page is the quick way. It opens a party with that title picked, or picks it for the party you're hosting. Otherwise:

1. Open Watch Parties and pick **Start a watch party**.
2. In the lobby, pick **Search movies** and look for a movie or an episode. Press OK on one to pick it for everyone.
3. Invite people. Under **Send the invite** is the room code, like `K7Q 29M`, which friends type into **Join with a code** on their Watch Parties screen. The invite link is under it too, to send from your phone.
4. When everyone shows **Ready**, pick **Start for everyone**. Playback waits for everyone's player, 10 seconds at most, then counts down 3, 2, 1.

To let the room choose, turn on **Let everyone vote on movies** in the lobby. Movies you pick from the search then go to the vote, everyone presses OK on the one they want, you included, and **Select** under a movie picks it for everyone and ends the vote. Episodes are always the host's pick.

### Joining a party

- **From the list.** Watch Parties has a card for each party on your server that you can watch. Pick one to join, and enter the room PIN if it asks.
- **From Home.** Pick a party in the Watch Parties row.
- **With a code.** Pick **Join with a code** and type the code. A whole invite link works too.

If the party is already watching, **Watch with the party** in the lobby takes you into the playback. You only see, and can only join, parties for something you're allowed to play.

### During the party

- A note at the top names whoever paused, resumed, skipped, joined or left.
- The last three chat messages show over the video and fade after about 6 seconds. **Show chat over the video**, under Settings > Playback > Watch Parties, turns that off.
- With the controls up, everyone in the party shows at the top right with their status: **In sync**, **Catching up**, **Buffering** or **Not watching**.
- The Roku keeps the * button for itself during video, so chat lives in the controls. **Chat and reactions**, among the round buttons, has six reactions, the quick replies **Haha**, **No way**, **Pause please**, **Brb** and **Again!**, and **Type** for your own message.
- **Watch party**, just before it, lists everyone in the party and has **Leave**.
- Only the host can play, pause and skip, unless the host lets everyone. A guest who tries sees "Only the host can control playback."

### Host controls

Under **Watch party** in the player controls, the host can:

- use **Make host** or **Remove** on a person's row
- turn on **Everyone can control playback**
- set a **Room PIN** of 4 to 8 digits. Pressing OK on it again turns it off
- **Leave**, which hands the room to the person who joined earliest, or **End for everyone**

**Leave** and **End for everyone** are in the lobby too.

### Party alerts

Turn on **Party alerts** under Settings > Playback > Watch Parties to see a banner when someone on your server starts a party you can watch. It shows on Home for 8 seconds without taking focus, and the party moves to the front of the Watch Parties row.

### SyncPlay on Jellyfin

SyncPlay is Jellyfin's own way of watching together, and its groups are listed apart from watch parties. Pick **SyncPlay** on the navigation bar, or in the player controls, to see the server's groups, join one, or pick **New group** to start your own. While you're in a group the same button lists who's in it and has **Leave group**, and the group shares play, pause, seeking and the queue.

**Sync Correction**, **Sync Correction Threshold** and **Playback Time Offset** are under Settings > Playback > Watch Parties > SyncPlay. On an http server address SyncPlay talks to Jellyfin directly. On an https address it goes through Moonbase's relay, so the server needs Moonbase 3.1.0. **Watch Parties Button** under Settings > Appearance > Navigation Bar hides the SyncPlay button, and turning off the **Watch Parties** switch turns SyncPlay off too.

### Watch parties on Silo

On a Silo server, the navigation bar's **Watch Parties** button opens Silo's own rooms, with no Moonbase needed. Start a party or join one with its code, vote on movies, and the host can start from the beginning or where the room got to. With Moonbase for Silo, members show their profile pictures and the host can pick **Subtitles for everyone**. Silo's rooms have no room list, PIN, chat or reactions. They need Roku OS 16 or later. Update the Roku under its own Settings > System > System update.

## Making the app look the way you want

| You want to change | Go to |
|---|---|
| Colors and overall look | Settings > Appearance > **App Theme** (built-in looks, community themes and themes shared by your server) and **Colors**. **Preview**, under App Theme, tries one first |
| Let a theme lay out the details page and the media bar | **Use the Theme's Layout** in the Details and Media Bar Style settings, shown while your theme has a layout for that screen. **Restore my previous layout** under App Theme puts your own layout back. See [Themes](https://github.com/Moonfin-Client/Plugin/wiki/Themes) in the Plugin wiki |
| Backdrop blur and watched badges | Settings > Appearance: **Browsing Background Blur** and **Watched Indicators** |
| The clock and how dates read | Settings > General > **Clock Display** and **Date Format** |
| Where the navigation bar sits and what's on it | Settings > Appearance > **Navigation Bar**: top bar or sidebar, the bar's style (Tabline and Atlas for the top bar, Reel and Mosaic for the sidebar), color and opacity, and which buttons show |
| The big banner at the top of Home | Settings > Appearance > Home Screen > **Media Bar**: six styles or off, sources, sort order, and what it shows. Turn off **Auto Advance** there to stop it moving from title to title |
| Which rows are on Home and in what order | Settings > Appearance > Home Screen > **Rows**, where every collection, genre and playlist can be its own row, and **Row Options** for each kind of row |
| Classic, Modern or Carousel rows, and the details page style | Settings > Appearance > Home Screen > **Row Type**, for all rows or one at a time, and Settings > Appearance > Details Page > **Details Screen Style**, where Frost is the default |
| How big Home's cards are, and posters, thumbnails or banners per row | Settings > Appearance > Home Screen > **Card Size**, and **Image Type** on the **Row Type** screen for Classic rows |
| Labels like 4K and HDR on posters | Settings > Appearance > Display > **Poster Labels** |
| Spoilers | Settings > Appearance > Home Screen > **Hide Media Description** and **Prefer Thumbnails**, and the matching toggles under Details Page, where descriptions can be hidden for movies, shows, seasons, episodes or collections |
| Full dates, original titles and how you rate things | Settings > Appearance > Details Page: **Show Full Date**, **Show Original Title** and **Personal Rating Style** |
| Theme music on detail pages and Home | Settings > Appearance > Details Page > **Theme Music**, with **Theme Music on Home Rows** beside it |
| Holiday effects on Home | Settings > Appearance > **Seasonal Effects** |

As you change a setting, the live preview beside the list redraws the screen it affects, and Right from the list switches scenes. With the Moonbase plugin these choices sync to your other devices.

## Kids Mode

Open Settings > Account > **Kids Mode** and choose a 4-digit PIN. You pick a new PIN every time you turn it on. While it's on:

- Home shows Keep watching, new movies, and big **My Shows** and **My Movies** buttons. Search opens My Shows, where **Spell it** has an A to Z letter pad.
- Shows and movies open on simple pages with a big Play button, and the player has big buttons, a star on the progress bar and an Up next card.
- Live TV, Seerr, the Calendar, Watch Parties and the Libraries button leave the navigation bar.
- Settings shrinks to **Exit Kids Mode**, where the PIN brings the full app back. Wrong PINs make you wait before you can try again.

With Moonbase, an admin can pick which shows and movies a child sees, and which grown-ups they can ask. Settings then also has an **Ask** button with their names, which sends them a message, and Kids Mode turns off if one of them says yes from their own device.

Kids Mode stays on the Roku you turned it on for, even if someone switches users, and your own layout comes back when you leave it. Keep watching comes from the account's own history, so anything a grown-up started on that account can show up there. Use **Parental Controls**, also under Settings > Account, to block ratings.

## More than one server

Sign in to each server from the server screen. With Settings > Appearance > Libraries > **Multi-Server Libraries** on, everything from your Jellyfin and Emby servers shows together and plays from whichever server has it. Your avatar on the navigation bar switches between users and servers, and **Sign Out** there also takes that account off the list. **Choose an avatar** there sets your profile picture, when Moonbase is on a Jellyfin, Emby or Silo server and your account can change its own picture.

## When something goes wrong

Settings > About > **Diagnostics & Logging** has **Diagnostic Logging**, a **View Logs** screen, and **Send Crash Reports to Server**, which uploads crash reports to Moonbase on your own server, whatever the server type, and nowhere else. [Common Problems](Common-Problems) lists the usual fixes.
