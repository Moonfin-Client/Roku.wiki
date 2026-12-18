# Features

Moonfin for Roku builds on the foundation of the official Jellyfin Roku client with targeted UI and UX improvements for the living room. Seerr setup has its own page, see [Seerr Setup](Seerr-Setup).

## Setup wizard

- New installs start with a setup wizard, asking where you want the navigation bar, how that bar should look, which media bar style you like, whether you prefer Classic, Modern or Carousel home rows, and which of the ten detail screen styles suits you, in that order. A last step picks a theme and, if you like, your audio language, subtitle mode and subtitle language. When the server has no Moonbase, that step also explains what it adds. A Jellyfin admin can install it and restart the server right there, and everyone else gets a QR code for the install guide.
- Each question lists its options next to a large live preview drawn from your own library artwork, with a short hint for each option and where to find the setting later.
- It only asks what you have not already answered, so an answer that came down from your server profile or that you chose on this device is skipped, and a second Roku on the same account usually sees nothing.
- A short tour follows the questions, and only appears alongside a real question rather than standing between you and the app.
- Settings > About > Run setup again replays it.

## Cross-server content playback

- **Unified library support** so content from multiple Jellyfin and Emby servers plays seamlessly in one app.
- Switch between servers without losing your place.
- Improved server selection logic when the same title exists on more than one server.

## Emby servers

- Sign in with **Emby Connect** from Add Server, pick a server Moonfin found on your network, or enter its address and use a local server account.
- Emby Connect credentials are never saved, only the sign-in for the server you picked.
- Reverse-proxy base paths like `/emby` work.
- Browsing, artwork, favorites, search, details, and playback need no server plugin, including version selection, resume, and chapter starts.
- The Emby edition of the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin) adds settings sync, ratings, themes, messages, diagnostic uploads, and Seerr.
- Seek previews and intro and credits skipping use the thumbnails and chapter markers Emby provides. Lyrics are Jellyfin only, since Emby has no lyrics API.

## Plex servers

- Choose **Sign in with Plex** in Add Server, then enter the code at plex.tv/link, scan the QR code with a phone signed in to Plex, or use your Plex email or username and password. Two-step verification works.
- Typing a Plex server's address, or picking a Plex server found on your network, also opens Plex sign-in.
- **Select a Server** lists every server on your Plex account, owned and shared. Plex Home members show up on Who's watching? and sign in with their PIN.
- Moonfin tries every address the server lists at once, local first and relays last, falls back to the plain local address when a router blocks plex.direct names, and checks again on later launches.
- Home rows, libraries with filters and sorting, search, people, genres, studios, details with HDR and Dolby Vision badges, versions, extras and theme songs all work. Favorites are saved as a 5 star rating in Plex.
- Files the Roku can play direct play, and the rest go through Plex's transcoder. Resume points and watched state sync, skip intro and credits use Plex's markers, seek previews show when Plex has built them, and multi-part movies play their parts in order.
- Trailers come from Plex's trailer extras or a YouTube search.
- With Moonbase for Plex, the companion service that runs next to Plex Media Server, Settings Sync, extra ratings and Reviews, themes, server messages, Smart Search, poster labels, the seasonal row, the Calendar and Watch Parties work too. Moonfin looks for it on port 32500 at the Plex server's address. Seerr isn't available on Plex in the Roku app yet. Live TV, Quick Connect, subtitle search and personal ratings aren't available on Plex.

## Silo servers

- Add a Silo server by its address under **Add Server** > **Server Address**. It's labeled Silo in the server picker and the user switcher.
- Sign in with your password, or with **Quick Connect**, which shows Silo's 8-digit code and a QR code for Silo's approval page. A temporary password asks you to choose a new one.
- Every profile in the household is saved, and a household with more than one opens on Who's watching after you sign in. Locked profiles ask for their PIN, and turning off **Remember PIN on this device** makes that profile ask every time.
- Libraries come in the profile's own order with Silo's sorts and filters, along with details, seasons, people, search, similar titles, trailers and extras. Continue Watching, Next Up and Latest come from Silo, and Silo's own Home sections can be added in the Rows editor.
- Silo plans each stream. Skip markers, seek previews, theme music, subtitle search and series shuffle work, and favorites, watched state, ratings and personal collections save to Silo.
- The request screens use Silo's own requests rather than Seerr, and the navigation bar button reads Requests. Silo has no 4K requests.
- **Report Issue** on a title's page reports a problem to Silo, and the **Issues** tab on the Requests page lists your reports and their replies. Both show when the server has issues turned on.
- **Sync to audio**, in the subtitle menu, has the server listen to the audio and move the subtitles to match. On a long video it can take a few minutes.
- Moonbase for Silo adds settings sync, server messages, themes, and MDBList and TMDB ratings. The Roku also needs it to offer Silo's requests.
- Sign Out on any Silo profile signs the whole Silo account out.
- Live TV, music, playlists and SyncPlay aren't available on Silo. Silo's own Watch Party is covered under [Watch Parties](#watch-parties).

## Seerr integration

Moonfin is the first Roku client with native Seerr support. Setup goes through the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin), see [Seerr Setup](Seerr-Setup).

- Seerr lives inside the normal detail screen, with its rows and tabs alongside everything else, rather than in a separate screen of its own.
- Browse trending, popular, and recommended movies and shows, filtered by genre, studio, network, or keyword.
- Request content in HD or 4K directly from your Roku, with season chips, the advanced options and your remaining requests on one sheet rather than a chain of screens.
- Season and episode pages carry the Seerr actions, and Report Issue starts on that season and episode.
- Request a whole collection from its Seerr page, ticking the films you want.
- Seerr titles show a Streaming on row with the services Seerr lists for your region.
- A requests and issues screen with status chips, showing what you have asked for and where each request stands. Approve, decline, retry and cancel sit on each poster as round buttons.
- The download bar says why a download is stuck, like Stalled, Download failed, Paused or Queued, with the time left. With Moonbase it reads the Radarr or Sonarr queue and shows its reason, and admins get **Get a different release**.
- A **Watchlist** tab in Favorites lists your Seerr watchlist and opens each title's request page.
- Seerr home rows for trending, popular, upcoming, your recent requests, and the custom Discover sliders a Seerr admin adds.
- Seerr Discover follows your Home row style. Browse has All, Available and Requested chips, an A to Z bar, its own Poster Size and Sort & Filter.
- **Badge Style**, under Settings > Integrations > Seerr, shows availability as the corner dot or as a banner across the top of the poster.
- Optional NSFW content filtering using Seerr and TMDB metadata.
- Authenticate with your Jellyfin or Emby login, which saves a permanent local API key.
- Global search includes Seerr results, with rich backdrop images for a cinematic discovery experience.

## Calendar

A calendar of what's coming up in Sonarr and Radarr and what aired recently, with what's already in your library marked. It needs Moonbase 3.1.0, which reads Sonarr and Radarr through Seerr on Jellyfin and Emby, or straight from them with Moonbase for Plex. The server side is on [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the plugin wiki.

- A **Calendar** button on the navigation bar, in the top bar or the sidebar, with its settings under Settings > Integrations > Calendar.
- Two styles. **Agenda** splits the screen in half, with the list of days on the left and a preview of the focused entry on the right. **Countdown** leads with a timer to the next thing to air, over rows of what's coming up this week and what's ready to watch.
- **Full calendar** opens a month grid with the picked day's entries beside it.
- Tags for series premieres, new seasons and finales, plus **In library**, and **Missing** for anything that aired but isn't on the server.
- Play what's on the server, open the series or movie, or open the Seerr page of anything you don't have, with an optional **Request** button.
- Filters for episodes, movies, specials, cinema, digital and physical releases, libraries and unmonitored titles, and **My shows** for the series you favorited or started. **Spoiler safe** hides episode titles and stills for shows you're behind on.
- The Upcoming rows on the home screen can end with a **See All** card that opens the month, and the end of an episode can say when the next one airs.

## Watch Parties

Watch a movie or episode with other people on your server, each on their own device, with everyone kept in step. The rooms are hosted by Moonbase 3.1.0, the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin), on Jellyfin and Emby, and by Moonbase for Plex. The server side is on [Watch Parties](https://github.com/Moonfin-Client/Plugin/wiki/Watch-Parties) on the plugin wiki.

- **A Watch Parties screen**, from Settings > Playback > Watch Parties > **Open Watch Parties**, with **Start a watch party**, **Join with a code** (it takes an invite link too), and a card for each party you can watch.
- **A Watch Parties row** leads Home while parties are running, ending with a **Start a watch party** card.
- **Watch with group** on a movie, episode, series or season page picks it for the party, and opens one first when you're in none. It can be moved or hidden under Settings > Appearance > Details Page > **Action Buttons**.
- **A lobby** with the room code and the invite link to share, everyone shown as Ready or Joining, and a vote on what to watch. The host picks a movie or an episode with **Search movies**.
- **A shared start** that waits for everyone's player, 10 seconds at most, then counts down 3, 2, 1.
- **In the player**, notes name whoever paused, resumed or skipped, the last three chat messages show over the video for a few seconds, and reactions float up with the sender's name. With the controls up, everyone in the party shows at the top right with their status.
- **Chat and reactions**, a button in the player controls, has six reactions, quick replies and **Type**. **Watch party**, next to it, lists everyone and has the host's controls: **Make host**, **Remove**, **Everyone can control playback**, **Room PIN** and **End for everyone**.
- **Party alerts**, off by default, show a banner when someone on your server starts a party you can watch. It never takes focus.
- You only see, and can only join, parties for something you're allowed to play.
- The lobby shows the invite link as text rather than a QR code.
- **SyncPlay** on Jellyfin. The **SyncPlay** button on the navigation bar or in the player controls lists the server's groups, starts a new one, or leaves the one you're in, and the group controls play, pause, seeking and the queue. SyncPlay groups have their own list rather than sharing the Watch Parties screen. **Sync Correction**, **Sync Correction Threshold** and **Playback Time Offset** are under Settings > Playback > Watch Parties > SyncPlay. On an http server SyncPlay talks to Jellyfin directly, and on an https server it goes through Moonbase's relay.
- **Silo's own Watch Party** on Silo, from the navigation bar's **Watch Parties** button, with no Moonbase needed. Join with a code, vote on movies, and the host can start from the beginning or where the room got to. With Moonbase for Silo, members show their profile pictures and the host can pick subtitles for everyone. Silo has no room list, PIN, chat or reactions, and its Watch Parties need Roku OS 16 or later.
- **Watch Parties Button**, under Settings > Appearance > Navigation Bar, hides that navigation bar button, which reads SyncPlay on Jellyfin and Watch Parties on Silo. Emby and Plex have no button, so parties there start from Settings, the Home row or Watch with group.

## Server plugin sync

Requires the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin), or Moonbase for Plex or Moonbase for Silo on those servers. The plugin is also what makes Seerr connectivity possible.

- **Bidirectional settings sync** between the app and the server plugin (`PushToServer` and `PullFromServer`).
- Settings persist across devices, so a new Roku picks up the preferences you already set.
- Settings > Account > Settings Sync shows the plugin connection and picks whether this Roku syncs with the Global, Desktop, Mobile or TV profile, with Load, Save and Reset.
- Sign in PINs live on the server, so a PIN set on one device works on all of them, with the PIN kept on the Roku as a fallback.
- Server-synced ratings and user preferences shared with every other Moonfin client.
- Sync covers the detail and home rows styles, Since You Watched and Rewatch settings, cinema mode, autoplay, the Seerr NSFW block, the next up timeout, and colors.
- Hidden Continue Watching and Next Up items sync from the server and stay hidden on Roku.
- A server-pushed home row order from the plugin is respected on the home screen.
- **Notifications**, under Settings > Integrations, picks what the server tells you about: new media, with options for only the shows you watch and for which libraries count, recordings on Jellyfin and Emby, and your Seerr requests and issues. Each change saves just that choice on the server, so the others keep following your admin's defaults. **Notification History** lists what the server sent, newest first, and opens what each one is about. New ones show in a banner while the app is open, but not during a video or in Kids Mode. **Send Test Notification** checks that your phones get them.

## Theming

- Built-in Moonfin, Neon Pulse, Glass, and 8-Bit Hero themes with bundled fonts. Glass draws as a sheen, with a tint, a hairline and a top highlight but no blur. Picking a built-in also sets the focus color to that theme's own, and picking any other theme makes the focus color follow it.
- Community themes from the [Moonfin-Client/Themes](https://github.com/Moonfin-Client/Themes) GitHub repo and themes shared by your server through the Moonbase plugin sit in the same **App Theme** list under Settings > Appearance, marked Community or Server, each with its accent color beside it.
- **Preview**, under App Theme, tries a theme's colors and fonts without saving it. **Keep** picks it, and **Revert** or Back puts yours back.
- Themes with their own layout ask before they change yours, and list the settings they'd change. **Use its layout** changes them, and **Restore my previous layout** under App Theme puts back what they replaced. Back works like **Keep mine**, and only a theme you pick yourself ever asks.
- From a version 2 theme, Roku draws accent titles on the Settings title bar and Home row headings, with the secondary accent on the line under the Watching on MDBList and calendar row headings, edge glow on Settings cards, the classic sidebar and the Atlas bar, text glow on the Settings title bar and details page titles, outlined panels on details pages, nav surfaces and their border line, card focus size and glow, and the theme's scrim color on every details style but Premiere and Quick Look. Pixel themes get square Settings shapes and square cards, and cards also turn square when a theme's card corners are 2 or less. The wide card that opens on focus in Modern and Carousel rows stays rounded. Roku skips the bottom navbar style and the book library style, and Rajdhani body text uses the theme's main font. The full list is under [What each app draws](https://github.com/Moonfin-Client/Plugin/wiki/Themes#what-each-app-draws) in the Plugin wiki.
- **Screen layouts**: a theme can lay out the details page, a person's page and Home's media bar piece by piece, including in the style of the Moonfin, MakD, Aya or Banner bar. **Use the Theme's Layout**, under the Details and Media Bar Style settings while the theme has a layout for that screen, turns them on, and saying yes to the theme's layout turns it on for you. It turns off again when a sync brings a theme that lays the screen out differently, until you turn it back on or pick the theme here. Kids Mode keeps its own screens.
- Your theme choice syncs across devices, and a theme the Roku can't find never clears it. To build and share your own, see [Themes](https://github.com/Moonfin-Client/Plugin/wiki/Themes) and [Theme Authoring](https://github.com/Moonfin-Client/Plugin/wiki/Theme-Authoring) in the Plugin wiki.

## Home screen rows

- Three row types. **Carousel**, the default, and **Modern** open the focused item into a landscape card, and Carousel adds a panel with the title's details. **Classic** keeps compact rows with more of them on screen.
- **A type for each row.** Settings > Appearance > Home Screen > **Row Type** sets one look for all rows, and any row can pick its own there, with its own details. My Media and music rows only come in Modern and Classic.
- Seerr rows for trending, popular, upcoming, and recent requests.
- 5 IMDb chart rows and 13 TMDB chart rows.
- A Watching on MDBList row of what MDBList users are watching right now, with live viewer counts. It needs an MDBList key.
- Radarr and Sonarr upcoming calendar rows, which leave out what's already on the server and say when each title lands as Today, Tomorrow or In 3 days. They need Moonbase 3.1.0.
- Favorites, Collections, Genres, Playlists, and Audio rows.
- Since You Watched rows, 1 to 5 of them, using a local recommender or online suggestions through Seerr or TMDB.
- Rewatch and per-library Recently Released rows.
- Rows for one specific collection, genre, or playlist, rather than only a generic row covering all of them.
- A Rows editor for choosing which rows appear and in what order, with no cap on how many you can have. Rows you have on sit at the top, and the rest wait under headers you open and close. Every collection, genre and playlist on your server can be its own row. IMDb, TMDB, Watching on MDBList, seasonal and Upcoming rows have no switches of their own, and are listed whenever your server can fill them.
- The whole layout syncs with the plugin rather than just a flat list of row names.
- **Card Size**, from Small to Grandparents, sizes Classic, Modern and Seerr cards, and **Image Type**, on the Row Type screen, picks Poster, Thumbnail or Banner for a Classic row.
- **Hide Watched**, under Row Options > Recently Added and Released, takes watched titles out of those rows, following your Jellyfin account's Hide played in latest setting.
- Poster labels a Moonbase admin sets up, like 4K, HDR or Atmos, show on movie and episode posters. Settings > Appearance > Display > **Poster Labels** turns them off.
- Media Preview plays a short clip or the whole trailer on the focused card of a Modern row.
- Home Screen Backdrop comes in Off, Full Screen, Corner and Top.
- Home rows have their own ratings settings, apart from the details page.
- IMDb, TMDB and Seerr rows can be sorted, and custom rows show titles in your Roku's language.
- Default Action can make Continue Watching and Next Up cards play straight away.
- Cards fade their artwork in, show placeholder text while an image loads, and use the same progress bar as the other Moonfin clients.

## Customizable navigation bar

- **Top Bar Style** has Classic, **Tabline**, with text tabs and an underline, and **Atlas**, where tabs open a panel with shortcuts and artwork. **Sidebar Style** has Classic, **Reel**, a wheel that turns through the destinations, and **Mosaic**, a panel of tiles with library artwork. Both are under Settings > Appearance > Navigation Bar.
- Show or hide the Surprise Me, Genres, and Favorites buttons.
- Show or hide the entire library button row for a cleaner home screen, or show every library as its own button with Show Libraries Individually.
- Choose whether Surprise Me picks from movies only, TV shows only, or both.
- Pill-shaped design with a subtle rounded background and better contrast.
- Dynamic library buttons that scroll horizontally once you have five or more libraries.
- Smooth animations and dynamic scaling across Roku TV and Roku Stick devices.

## Enhanced navigation

- A left sidebar with expandable icons and text.
- Quick-access Home and Search buttons.
- **Surprise Me** asks a few quick questions, like a movie or a show, which genre and how much time you have, then picks something that fits. **Random** skips the questions, and **Not this one** picks again.
- A genres menu for browsing by category.
- Dynamic library buttons that populate automatically from your Jellyfin libraries.
- One-click navigation to any library or collection directly from the sidebar.
- Cleaner icon-based design for the actions you use most.
- An account switcher on the navigation bar avatar, a carousel like Who's watching. Signing out removes that account from it.
- Four keyboard styles for every text field: Docked, the default, Glass, Classic, and the Roku's own Native keyboard. The letter rows follow your language and accented characters are on a held key.
- A music pill under the top bar, or a music card on the sidebar, controls what's playing from any screen.

## Featured media bar

- A rotating showcase of featured movies and shows right on your home screen.
- Six styles, Moonfin (the default), MakD, Banner, Gallery, Bookshelf, and Aya, plus Off, and switching between them applies instantly through the Media Bar Mode picker.
- Aya is a rounded hero that floats in the page rather than filling it, with the title's logo in the corner.
- Mixed libraries are offered as a source alongside the rest, and External Lists can mix the IMDb and TMDB charts and your custom lists into the bar.
- Peek Home Rows shows the top of your first row along the bottom of the bar.
- The Banner style shows a title's banner art when it has one.
- Pressing Home on the navigation bar while you're on Home draws a fresh set.
- **Profile-aware refresh** that reloads content when you switch profiles, so nothing inappropriate lingers on a child profile.
- Ratings, genres, runtime, and a quick overview without extra clicks.
- Smooth crossfade transitions as items change, with matching backdrop images.
- Filter featured content to movies only, TV shows only, or both.
- **Auto Advance** moves to the next title every 10 seconds by default. You can change the time or turn it off.
- **Sort Order** sorts by date added or release date, or shuffles. **Followed Series First** puts shows you've started or favorited at the front.
- **New Release Banner** labels new series, seasons, episodes and movies, and you pick which of them get a label.
- Hold OK on a title to play it right away, or press OK to open its page.
- Sized for comfortable on-TV readability.

## Playback and media control

- **Trickplay previews while scrubbing**, so you can see where you are landing.
- **Pre-playback track selection** so you can pick audio and subtitle tracks before playback starts.
- Player OSD buttons are ordered like the other Moonfin clients and can be rearranged.
- **Default audio and subtitle languages**, with about 188 languages to choose from, synced both ways with your Jellyfin server. **Original Language** plays each title in the language it was made in.
- **Quick Subtitle Toggle**, off by default, switches subtitles on and off when you press Up with the controls hidden.
- **Subtitles on Short Rewind**, off by default, shows subtitles after you go back 30 seconds or less, until playback catches up.
- **HDR10+ support** for HEVC and VP9 video.
- **Dolby Vision** with SDR and HDR fallback range types.
- **Manual subtitle synchronization** to adjust subtitle timing offset during playback.
- **Dual subtitles**, with a second text track stacked above the first.
- **An episode browser** inside the player.
- **Held Left and Right seek faster**, moving 30, 60 and then 180 seconds at a time.
- **Audio and subtitle picks are remembered** for each title and series.
- **Subtitle downloads** search up to five languages at once.
- **Transcode Audio Codecs** has the server convert only the audio codecs you pick.
- **Playback Information** explains in plain words how a file is playing and why it's transcoding, including when the server's streaming limit is the reason. **Show Playback Stats** in there keeps live network activity, buffer health, bitrate and rebuffers on screen while you watch.
- **Playback queue**, a button in the player controls while a playlist plays, shows what's coming and jumps to any of it.
- **A skip prompt over the player controls**, with Auto Hide Skip Button, and a Cinema Mode Skip Button for pre-rolls. **Cinema Mode for episodes** plays them before TV episodes too.
- **Automatic playback retry** on buffering or playback failure.
- **Live TV retry with remux** when direct play fails.
- **Theme music playback** in the background for shows and movies, and while you browse Home rows with **Theme Music on Home Rows** on.
- **Restart**, in the long press menu, starts something you're partway through from the beginning.
- **Updates through the Roku Channel Store**, so a store install stays current on its own.
- **Player controls rebuilt** to match Moonfin-Core's TV layout, with one row of round buttons, a thinner seek bar and a label for the focused button. Buttons add to favorites, open Cast & Crew and pick a bitrate cap, and chapters open as a row of chapter cards.

## Live TV

- A full screen guide with filter chips, a date picker, and episode lines that scroll when a cell is focused.
- Rewind inside what the stream keeps, with a seek bar and Jump to Live.
- Record from the guide or the player, and choose whether a series records all episodes, only new ones, or only episodes you don't have yet.
- Recordings that missed part of their program get an Incomplete badge, and a program that already started can be recorded now, later or both, through the plugin.
- Live TV Direct Play plays tuner channels as the transport stream they come in.
- Opening a channel from the guide while its current program is being recorded asks whether to **Watch from the start** or watch live.
- **My Recordings** has **Mine** and **Everyone** tabs, shows who else is recording the same thing, and warns you before you cancel or delete something other people are keeping. It needs Moonbase.
- Holding Up or Down in the guide moves a page at a time.

## Music

- A rebuilt music player with the cover, a quality badge, lyrics that follow the song, and an Up Next queue.
- Classic, Quick Access and Immersive music library styles, with a full screen for each music category.

## Library customization

- A Display dialog for vertical or horizontal scrolling, Poster, Thumbnail, or Banner cards, and a poster size that syncs through Moonbase. Settings > Appearance > Libraries > Library Image Orientation picks the shape a library starts with.
- Group By for movie and TV libraries, by decade, genre, parental rating, or studio, with a chip for each category over the grid or a row for each when the library scrolls sideways.
- Folder View per library, under the Alphabet bar row in Display. Home Videos and libraries with no type start in it.
- Titles Under Posters, synced through Moonbase, to show or hide the names under library cards.
- Classic, Modern and Docked library styles, under Settings > Appearance > Libraries > Video Library Style.
- In-library search for finding something inside a big library without leaving it.
- A sort and filter dialog matching the one on the other Moonfin clients.
- Posters carry the same caption and header the other clients use.

## Improved details screen

- **Ten detail styles** under Settings > Appearance > Details Page > Details Screen Style. **Frost**, the default, puts the title in a glass window over its blurred art, with a toolbar of buttons and tabs under it, and follows your theme's colors. **Stage** puts the poster on the left with Play under it, **Premiere** centers the title over a full screen backdrop, **Quick Look** opens a drawer over the screen you were on, and **Marquee** puts tabs over the title, with each part of the page behind its own tab. In Stage, Premiere, Frost and Quick Look, people, albums and playlists open in Modern. Marquee has its own pages for them, and for books and audiobooks. A collection opens in the style you picked, with its titles split into Movies, Series and Other. Stage and Premiere give each its own row, Quick Look puts the rows in its drawer, Frost adds a tab for them, and Minimalist puts them behind a button. Stage, Premiere and Frost gather the directors, writers and cast from the titles, and Quick Look names a director and a writer from them. The Options button on a title in Stage, Premiere or Quick Look can take it out of the collection. A big collection loads 50 titles at a time as you move through it, and Play and Shuffle still cover all of it.
- **A modern detail screen** with a tabbed layout: Episodes, Cast, More Like This, Studios with TMDB logos through the plugin, Chapters, Details, and Albums and Tracks for music.
- An Up Next card and pill-style buttons on the modern layout.
- The classic layout is still selectable, and **Details Screen Backdrop** and **Background Blur** control the backdrop. Frost and Quick Look don't use Background Blur.
- A cleaner metadata layout covering genres, directors, writers, studios, and runtime.
- Circular cast photos for improved readability.
- More information on screen without the clutter.
- **Redesigned TV season details** with expanded episode views, series name subtitles, and play, shuffle, and resume buttons.
- **A refreshed TV series screen** with a grid-based season layout and dynamic resume buttons.
- **Unified detail screens** so movies, series, seasons, and playlists share one architecture.
- A read more toggle, so a long synopsis can be opened rather than being cut off.
- The action row can be rearranged, so the buttons you use most sit where you want them.
- Ratings are filtered and ordered by the sources you picked. They show as plain text, or as badges with **Rating Badges** under Details Page > Ratings, and Dolby Vision badges name the profile, like DV P8.
- A person opens in your detail style where it has a person page, and otherwise in Modern or Spotlight, with Display options that sort their credits and group repeated roles.
- **Shuffle Backdrops** and **Backdrop Duration** set how a page's backdrops change while you're on it.
- **Personal Rating Style** picks how the Rate button works: like or dislike, 5 stars, or a score out of 10, with half and quarter steps.
- **Show Full Date** shows the whole release date instead of the year, and **Show Original Title** shows the name a title was first released under.
- Descriptions can be hidden separately on movie, show, season, episode and collection pages.
- A Reviews section with TMDB reviews through the plugin.
- A trailer picker for titles with more than one trailer.
- Collections play as a playlist, in server, release, alphabetical or a custom order saved through the plugin.
- Playlists can be sorted and filtered without changing them on the server.
- Spotlight has a File Details card and a version badge.
- A TV guide that shows channel logos alongside titles.

## Kids Mode

Kids Mode turns Moonfin into a simpler app for a child and locks the way out with a PIN. Turn it on under Settings > Account > **Kids Mode**. The how-to is in the [User Guide](User-Guide#kids-mode).

- **Its own Home**, with Keep watching, new movies, and big **My Shows** and **My Movies** buttons.
- **Spell it**, an A to Z letter pad on My Shows and My Movies for finding something by its name.
- **Simple show and movie pages** with a big Play or Keep watching button, round season pictures and numbered episodes.
- **Its own player**, with big buttons, a star that travels along the progress bar, a **Words on screen** switch for subtitles, and an Up next card.
- A Moonbase admin can pick which shows and movies a child sees, and which grown-ups they can ask to turn Kids Mode off.

## UI polish

- **Overlay opacity control** for the media bar, navigation bar, and sidebar.
- **Overlay color** customization for the overlay background.
- Item details appear inline within rows.
- Focused and unfocused buttons blend better with the surrounding UI.
- Higher contrast for improved visibility.
- Responsive transitions and animations.
- Consistent icons and visual styling across the app.

## Other improvements

- A sign-in screen with Quick Connect and Password, where Quick Connect is the default when the server supports it and shows a QR code a signed-in phone can scan.
- Who's watching is a carousel, as in Moonfin-Core and Smart-TV, and says under each face whether it's signed in on this device or needs a password or PIN.
- **Choose an avatar**, in the account switcher, sets your profile picture from a set of people and animals. It needs Moonbase on Jellyfin, Emby or Silo, and an account that's allowed to change its own picture.
- **Switch User** on the PIN screen, for when someone else picked up the remote.
- A Time's up screen when a Jellyfin access schedule ends, which counts down the last hour until you can watch again, and a plain message when the server refuses a sign-in.
- Ratings that follow the sources chosen in the plugin, including TMDB episode ratings and extra sources like Letterboxd and MDBList on detail screens.
- Much faster search, since posters load after the results render.
- **Smart Search**: type a few words describing what you want, and a Smart Search row leads the results, plus a Smart Search on Seerr row for titles you don't have. A server admin turns it on in Moonbase, and it works on Plex through Moonbase for Plex.
- A settings tree matching Moonfin-Core, with Account, General, Appearance, Playback, Integrations and About, so a setting sits where you would look for it if you use another Moonfin client, with icons, toggles, sliders and nested submenus.
- **A live preview beside Settings** redraws the screen a setting changes as you change it. Right from the list reaches the Home, Details Page, Player, Search, Calendar and Library scenes.
- **After Hours**, a hidden arcade of five small games. Press Version under Settings > About seven times to unlock it.
- In-app diagnostic logging with a log viewer, and an option to send crash reports to Moonbase on your own server, on every server type.
- Jellyfin 12 compatibility.
