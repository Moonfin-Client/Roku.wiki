# Seerr Setup

Seerr integration is optional. It lets you discover and request media without leaving your Roku, and it runs through the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin) rather than talking to Seerr directly.

## Requirements

- The Moonfin server plugin installed on your Jellyfin or Emby server. Moonbase for Plex can connect Seerr, but the Roku app can't sign in to it there yet, so Seerr isn't available on Plex on the Roku.
- A Seerr instance on your network, see [seerr.dev](https://seerr.dev).

On a Silo server you don't need Seerr at all. The request screens use Silo's own requests, and the navigation bar button reads **Requests**. Silo needs requests turned on and Moonbase for Silo installed, and there's no 4K request.

## Setup

1. Install the [Moonfin server plugin](https://github.com/Moonfin-Client/Plugin) on your Jellyfin or Emby server and configure your Seerr URL in the plugin settings. The URL lives on the server, so there's nothing to type on the Roku.
2. On your Roku, open **Settings** > **Account** > **Settings Sync**, and make sure **Enable Plugin** is on and reports the plugin as found. Then open **Settings** > **Integrations** > **Seerr** and turn on **Enable Seerr**.
3. Sign in under **Account & Sign In**. Choose **Sign in with Jellyfin** and use the same username and password as your media server, or **Sign in with Local Account** for a Seerr account with an email and password.
4. Start browsing and requesting.

Authentication saves a permanent local API key, so your session persists and reconnects automatically the next time you open the app.

## What you get

Once connected, Seerr shows up throughout the app:

- Browse trending, popular, and recommended movies and shows, with filters for genre, studio, network, and keyword.
- Request in HD or 4K from one sheet, with season chips, the advanced options and how many requests you have left. Season and episode pages get the Seerr actions too, and a collection's Seerr page can request every film you pick.
- A requests and issues screen showing everything pending, approved, and available, with a status chip on each.
- A download bar that says why a download is stuck: Stalled, Download failed, Paused, Queued or Downloaded, waiting for import, with the time left. With Moonbase it reads the Radarr or Sonarr queue and shows its reason, like Import blocked or Not found yet, and admins get **Get a different release**.
- A **Watchlist** tab in Favorites with your Seerr watchlist, each title opening its request page.
- Home screen rows for trending, popular, upcoming, your recent requests, and the custom Discover sliders a Seerr admin adds. Pick them under Settings > Appearance > Home Screen > Seerr Rows, which can also sort them.
- Seerr results folded into global search.
- Rich backdrop images across the discovery screens.
- Seerr sits inside the normal detail screen, with its rows and tabs alongside everything else, so a title your server does not have opens the same screen as one it does.

## Optional NSFW filtering

Moonfin can filter adult content out of Seerr browse and search results using the metadata Seerr and TMDB provide. The **NSFW Filter** toggle lives alongside the rest of the Seerr settings under Settings > Integrations > Seerr, and it syncs with the server.

## Troubleshooting

If authentication fails, confirm that the plugin is installed and that Seerr is configured in the plugin settings on the server. Everything goes through the plugin, so the Roku only needs to reach your Jellyfin or Emby server.

If requests submit but never appear, check that the Jellyfin or Emby user you signed in with is linked to a Seerr user with request permissions.

If a download shows **Stalled** or **Not found yet** for a long time, the problem is in Radarr or Sonarr, not the Roku. An admin can pick **Get a different release** among the title's buttons, where Manage Requests usually sits.
