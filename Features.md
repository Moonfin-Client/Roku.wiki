# Features

Moonfin for Roku builds on the foundation of the official Jellyfin Roku client with targeted UI and UX improvements for the living room. Seerr setup has its own page, see [Seerr Setup](Seerr-Setup).

## Setup wizard

- New installs start with a setup wizard, asking where you want the navigation bar, which media bar style you like, whether you prefer classic or modern home rows, and which of the five detail screen styles suits you, in that order. A last step picks a theme and, if you like, your audio language, subtitle mode and subtitle language.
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
- Anything that needs the Moonbase plugin, like Settings Sync, Seerr, custom rows, extra ratings and Reviews, isn't available on Plex. Neither are Live TV, Quick Connect, subtitle search, personal ratings or log uploads.

## Seerr integration

Moonfin is the first Roku client with native Seerr support. Setup goes through the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin), see [Seerr Setup](Seerr-Setup).

- Seerr lives inside the normal detail screen, with its rows and tabs alongside everything else, rather than in a separate screen of its own.
- Browse trending, popular, and recommended movies and shows, filtered by genre, studio, network, or keyword.
- Request content in HD or 4K directly from your Roku, with season chips, the advanced options and your remaining requests on one sheet rather than a chain of screens.
- Season and episode pages carry the Seerr actions, and Report Issue starts on that season and episode.
- Request a whole collection from its Seerr page, ticking the films you want.
- Seerr titles show a Streaming on row with the services Seerr lists for your region.
- A requests and issues screen with status chips, showing what you have asked for and where each request stands. Approve, decline, retry and cancel sit on each poster as round buttons.
- Seerr home rows for trending, popular, upcoming, your recent requests, and the custom Discover sliders a Seerr admin adds.
- Seerr Discover follows your Home row style, and its browse grids have their own Poster Size.
- Optional NSFW content filtering using Seerr and TMDB metadata.
- Authenticate with your Jellyfin or Emby login, which saves a permanent local API key.
- Global search includes Seerr results, with rich backdrop images for a cinematic discovery experience.

## Server plugin sync

Requires the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin), which is also what makes Seerr connectivity possible.

- **Bidirectional settings sync** between the app and the server plugin (`PushToServer` and `PullFromServer`).
- Settings persist across devices, so a new Roku picks up the preferences you already set.
- Settings > Account > Settings Sync shows the plugin connection and picks whether this Roku syncs with the Global, Desktop, Mobile or TV profile, with Load, Save and Reset.
- Sign in PINs live on the server, so a PIN set on one device works on all of them, with the PIN kept on the Roku as a fallback.
- Server-synced ratings and user preferences shared with every other Moonfin client.
- Sync covers the detail and home rows styles, Since You Watched and Rewatch settings, cinema mode, autoplay, the Seerr NSFW block, the next up timeout, and colors.
- Hidden Continue Watching and Next Up items sync from the server and stay hidden on Roku.
- A server-pushed home row order from the plugin is respected on the home screen.

## Theming

- Built-in Moonfin, Neon Pulse, and 8-Bit Hero themes with bundled fonts.
- A community Theme Store, fetched from the [Moonfin-Client/Themes](https://github.com/Moonfin-Client/Themes) GitHub repo.
- Server-shared themes through the Moonbase plugin, so a whole server can use the same look.
- Your theme choice syncs across devices.

## Home screen rows

- A modern rows style, now the default, where the focused item grows into a landscape card with the title, metadata, ratings, and overview. The classic style is still selectable.
- Seerr rows for trending, popular, upcoming, and recent requests.
- 6 IMDb chart rows and 13 TMDB chart rows.
- Radarr and Sonarr upcoming calendar rows.
- Favorites, Collections, Genres, Playlists, and Audio rows.
- Since You Watched rows, 1 to 5 of them, using a local recommender or online suggestions through Seerr or TMDB.
- Rewatch and per-library Recently Released rows.
- Rows for one specific collection, genre, or playlist, rather than only a generic row covering all of them.
- A Rows editor for choosing which rows appear and in what order, with no cap on how many you can have. Rows you have on sit at the top, and the rest wait under headers you open and close. Every collection, genre and playlist on your server can be its own row.
- The whole layout syncs with the plugin rather than just a flat list of row names.
- Media Preview plays a short clip or the whole trailer on the focused card of a Modern row.
- Home Screen Backdrop comes in Off, Full Screen, Corner and Top.
- Home rows have their own ratings settings, apart from the details page.
- IMDb, TMDB and Seerr rows can be sorted, and custom rows show titles in your Roku's language.
- Default Action can make Continue Watching and Next Up cards play straight away.
- Cards fade their artwork in, show placeholder text while an image loads, and use the same progress bar as the other Moonfin clients.

## Customizable navigation bar

- Show or hide the Shuffle, Genres, and Favorites buttons.
- Show or hide the entire library button row for a cleaner home screen, or show every library as its own button with Show Libraries Individually.
- Choose whether Shuffle pulls from movies only, TV shows only, or both.
- Pill-shaped design with a subtle rounded background and better contrast.
- Dynamic library buttons that scroll horizontally once you have five or more libraries.
- Smooth animations and dynamic scaling across Roku TV and Roku Stick devices.

## Enhanced navigation

- A left sidebar with expandable icons and text.
- Quick-access Home and Search buttons.
- A shuffle dialog with library, genre, and full-random shuffle that shows five random picks.
- A genres menu for browsing by category.
- Dynamic library buttons that populate automatically from your Jellyfin libraries.
- One-click navigation to any library or collection directly from the sidebar.
- Cleaner icon-based design for the actions you use most.
- An account switcher on the navigation bar avatar.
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
- Sized for comfortable on-TV readability.

## Playback and media control

- **Trickplay previews while scrubbing**, so you can see where you are landing.
- **Pre-playback track selection** so you can pick audio and subtitle tracks before playback starts.
- Player OSD buttons are ordered like the other Moonfin clients and can be rearranged.
- **Default audio and subtitle languages**, with about 188 languages to choose from, synced both ways with your Jellyfin server.
- **Multi-speed scrubbing** where fast forward and rewind cycle through 3x, 15x, and 50x in both directions with a scrub overlay.
- **HDR10+ support** for HEVC and VP9 video.
- **Dolby Vision** with SDR and HDR fallback range types.
- **Manual subtitle synchronization** to adjust subtitle timing offset during playback.
- **Dual subtitles**, with a second text track stacked above the first.
- **An episode browser** inside the player.
- **Held Left and Right seek faster**, moving 30, 60 and then 180 seconds at a time.
- **Audio and subtitle picks are remembered** for each title and series.
- **Subtitle downloads** search up to five languages at once.
- **Transcode Audio Codecs** has the server convert only the audio codecs you pick.
- **Playback Information** explains in plain words how a file is playing and why it's transcoding.
- **A skip prompt over the player controls**, with Auto Hide Skip Button, and a Cinema Mode Skip Button for pre-rolls.
- **Automatic playback retry** on buffering or playback failure.
- **Live TV retry with remux** when direct play fails.
- **Theme music playback** in the background for shows and movies.
- **Updates through the Roku Channel Store**, so a store install stays current on its own.
- An updated OSD and player styling: a modernized icon set, improved spacing and alignment, and clearer layering and opacity for readability.

## Live TV

- A full screen guide with filter chips, a date picker, and episode lines that scroll when a cell is focused.
- Rewind inside what the stream keeps, with a seek bar and Jump to Live.
- Record from the guide or the player, and choose whether a series records all episodes, only new ones, or only episodes you don't have yet.
- Recordings that missed part of their program get an Incomplete badge, and a program that already started can be recorded now, later or both, through the plugin.
- Live TV Direct Play plays tuner channels as the transport stream they come in.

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

- **A modern detail screen, now the default**, with a tabbed layout: Episodes, Suggested, Studios with TMDB logos through the plugin, Chapters, Details, and Albums and Tracks for music.
- An Up Next card and pill-style buttons on the modern layout.
- The classic layout is still selectable, and a Details Background Opacity setting controls the backdrop.
- A cleaner metadata layout covering genres, directors, writers, studios, and runtime.
- Circular cast photos for improved readability.
- More information on screen without the clutter.
- **Redesigned TV season details** with expanded episode views, series name subtitles, and play, shuffle, and resume buttons.
- **A refreshed TV series screen** with a grid-based season layout and dynamic resume buttons.
- **Unified detail screens** so movies, series, seasons, and playlists share one architecture.
- A read more toggle, so a long synopsis can be opened rather than being cut off.
- The action row can be rearranged, so the buttons you use most sit where you want them.
- Ratings are filtered and ordered by the sources you picked, with redesigned badges.
- A person opens in your detail style, with Display options that sort their credits and group repeated roles.
- A Reviews section with TMDB reviews through the plugin.
- A trailer picker for titles with more than one trailer.
- Collections play as a playlist, in server, release, alphabetical or a custom order saved through the plugin.
- Playlists can be sorted and filtered without changing them on the server.
- Spotlight has a File Details card and a version badge.
- A TV guide that shows channel logos alongside titles.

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
- A Time's up screen when a Jellyfin access schedule ends, and a plain message when the server refuses a sign-in.
- Ratings that follow the sources chosen in the plugin, including TMDB episode ratings and extra sources like Letterboxd and MDBList on detail screens.
- Much faster search, since posters load after the results render.
- A settings tree matching Moonfin-Core, with Account, General, Appearance, Playback, Integrations and About, so a setting sits where you would look for it if you use another Moonfin client, with icons, toggles, sliders and nested submenus.
- In-app diagnostic logging with a log viewer, and an option to send crash reports to your own server.
- Jellyfin 12 compatibility.
