# Common Problems

Plain fixes for the things people ask about most on Roku. Try the steps in order. The last section says what to send if none of them help.

## Can't reach the server

1. **Open the address in a web browser on your phone, on the same Wi-Fi as the Roku.** If the browser can't reach it either, the address or the network is the problem, not the Roku.
2. **Check the port.** The standard is 8096. If your server uses another, type it after the address, like `mynas:8000`.
3. **Same network?** A Roku on a guest network can't see the rest of the house. Addresses like `192.168.x.x` only work at home. Away from home you need an address the server owner set up for outside access.
4. **https with a home-made certificate** is refused by the Roku. Use the plain `http://` address at home, or ask the server owner for a proper certificate.
5. **The Roku's DNS:** if the server has a name rather than an IP and the Roku can't resolve it, try the IP address instead.
6. **Is the server actually running?** Restart it, and check its firewall allows the port.

## Sign-in trouble

- Passwords are case sensitive, and the on-screen keyboard makes it easy to hit the wrong page of symbols. Use **Quick Connect** instead, it needs no typing.
- **Quick Connect is disabled** on the sign-in screen: an admin has to turn it on under the Jellyfin Dashboard > General. Codes expire after a few minutes, back out and in for a new one. Emby and Plex have no Quick Connect.
- **Emby Connect doesn't list your server:** the server has to be linked to that Emby account in the Emby dashboard. Or skip Emby Connect, choose **Add Server** > **Server Address**, and sign in with a local account on the server.
- **This account can't sign in right now:** Jellyfin refused the account because it's outside its allowed hours, locked or disabled. The password was fine. Try again later or ask an administrator. A **Time's up** screen during use means the account's access schedule just ended, and it clears on its own when the hours open again.
- **Plex code never goes through:** approve it at plex.tv/link while signed in to the Plex account that has the server. An expired code is replaced on its own. **Sign in with a password** works too.
- **A Plex Home user isn't listed:** Home users only show once someone has signed in with Plex on this Roku.
- After several wrong attempts the server locks the account for a while. An admin can unlock it.
- Signed in but everything is empty: the account has no library access. That's set per user in the server dashboard.

## The channel won't install or won't open

- **Channel Store:** the Roku must be on Roku OS 9.1 or newer (Settings > System > About). Older devices don't see Moonfin in the store.
- **Added from the website but not on the Roku:** restart it from Settings > System > Power > System restart, or check the Roku is signed in to the same Roku account.
- **Sideload upload fails:** the Developer Mode page needs the username `rokudev` and the password you made when enabling it. Upload the `.zip` as is, don't unzip it. If the page says another dev channel is installed, click **Delete** first.
- **Sideloaded Moonfin vanished:** another sideloaded channel replaced it. Only one fits at a time. Install Moonfin again.

## Video stalls, looks blurry, or the server gets loud

When the Roku can't play a file as it is, the server converts it on the fly. That's called **transcoding**. It makes the server work hard, can look softer, and stalls if the server can't keep up.

| Reason | Fix |
|---|---|
| Wi-Fi to the Roku is too slow | Use a network cable (Roku Ultra and Roku TVs have a port), or move the router. A 4K file needs a steady, fast connection |
| A bitrate limit is set too low | Settings > Playback > Quality & Decoding > **Bitrate Limit** |
| The TV is 1080p but the file is 4K | Set **Max Resolution** to match the TV so the server sends a smaller stream |
| **Force Transcoding** or a **Compatibility** mode is on | Turn them off in the same screen unless you set them on purpose |
| The audio track is one the Roku can't decode | Pick another audio track before playing, or check the Roku's own Settings > Audio (next section) |
| Picture subtitles (PGS) | Try **Burn in subtitle when transcoding** or **Text Subtitles Only** under Settings > Playback > Subtitles, or pick a text subtitle track |
| Dolby Vision profile the Roku doesn't support | Moonfin falls back to HDR or SDR on its own. If colors look wrong, that's the fallback and the file needs a transcode |

To see what happened: open **Playback Information** from the player controls, which says in plain words why a file is transcoding. For more, turn on Settings > About > Diagnostics & Logging > **Diagnostic Logging**, play the item again, then read **View Logs**.

## No sound, or no surround sound

Roku decides what audio formats leave the HDMI port, not Moonfin.

- On the Roku go to Settings > **Audio** and set the HDMI (or S/PDIF) mode. **Auto detect** is right for most setups. Pick **Dolby D** or **DTS** by hand only when a receiver isn't detected properly.
- Playing through the TV's own speakers: the Roku converts surround tracks to stereo. If a film is silent, try Settings > Playback > Audio > **Max Audio Channels** set to 2.
- A receiver that supports more than Auto detect finds: set the Roku's audio mode by hand, then in Moonfin check **Preferred Audio Codec** under Settings > Playback > Audio.
- Sound out of sync: usually the TV's picture processing. Try the TV's game or PC picture mode.

## Subtitles missing, wrong, or out of step

- Pick the track on the movie page before playing, or from the player controls. Off means none is selected.
- When subtitles load on their own: Settings > Playback > Subtitles > **Subtitle Mode**, together with **Default Subtitle Language**. A track you pick on a title is remembered for that title, and for the whole series on an episode, ahead of these settings.
- Out of step: open the subtitle menu in the player controls, choose **Offset** and nudge it.
- Styled subtitles (ASS) play directly when **ASS/SSA Direct Play** is on under Settings > Playback > Subtitles. If they look wrong, turn it off and the server takes over. Picture subtitles (PGS) are always burned in by the server, since the Roku can't draw them.

## The home screen is empty or rows are missing

- Rows can be switched off. Settings > Appearance > Home Screen > **Rows** and **Row Options**.
- Rows from Seerr, IMDb, TMDB and calendars need the Moonbase plugin, enabled under Settings > Account > Settings Sync. IMDb, TMDB, Watching on MDBList, seasonal and Upcoming rows have no switches of their own anymore. They're listed under **Rows** whenever the server can fill them.
- **Upcoming rows or the Calendar are gone:** both need Moonbase 3.1.0. On Jellyfin and Emby that means Seerr linked to Sonarr or Radarr and one Seerr admin signed in through a Moonfin app. On Plex, Sonarr and Radarr are set on Moonbase for Plex's admin page. The Calendar screen says which part is missing. See [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the plugin wiki.
- A library hidden on the server for your user won't show anywhere.
- If a whole server's rows are gone, check it's still reachable from the server screen.

## Settings don't follow me to another device

- Both devices need Settings > Account > Settings Sync > **Enable Plugin** on, the plugin installed on the server, and the same Jellyfin or Emby user signed in. Plex servers can't run the plugin, so settings sync there through Moonbase for Plex, and on Silo through Moonbase for Silo.
- Some settings are meant to differ per device type. The [Moonbase Settings Sync](https://github.com/Moonfin-Client/Plugin/wiki/Settings-Sync) page explains the layering.
- **Server Plugin Sync** under Settings > Account > Settings Sync picks which profile this Roku syncs with, and its **Load** and **Save** pull the server's settings down or push this Roku's up by hand.

## Seerr doesn't show up, or requests fail

- Settings > Account > Settings Sync > **Enable Plugin** must be on and the plugin must report as found.
- Then Settings > Integrations > Seerr > **Enable Seerr** and sign in under **Account & Sign In**. Seerr isn't available on Plex servers in the Roku app yet. On Silo the requests are Silo's own and need Moonbase for Silo.
- Sign-in fails: the Seerr URL on the server is wrong, or your Jellyfin or Emby user hasn't been imported into Seerr yet. Both are fixed on the server side.
- Requests submit but never appear: your Seerr user lacks request permission. That's granted inside Seerr.

## Watch Parties or SyncPlay don't work

- **No Watch Parties under Settings > Playback:** the page only shows when the server has parties turned on. **Watch Parties need Moonbase on this server** means the server's Moonbase is missing or older than 3.1.0, or on Plex the Roku can't reach Moonbase for Plex on port 32500.
- **No SyncPlay button:** SyncPlay is Jellyfin only, and turning off the **Watch Parties** switch turns it off too. Emby and Plex use Watch Parties instead.
- **SyncPlay needs an http server address, or the Moonfin server plugin on an https server:** on an https address SyncPlay goes through Moonbase's relay, which needs Moonbase 3.1.0 on the Jellyfin server.
- **Watch Parties need Roku OS 16 or later** on a Silo server: Silo's rooms only work on Roku OS 16. Update the Roku under its own Settings > System > System update.

## The remote does something odd

- The app closes when you press Back on the home screen: that's how Back works at the top level. Use the navigation bar to move around instead.
- Left and Right move between the buttons in the player instead of skipping: the controls are up with a button focused. Press Up to reach the progress bar, or Back to hide the controls, then Left and Right skip again.
- The picture pauses while you press Left or Right on the progress bar: that's **Pause While Scrubbing** under Settings > Playback > Player. Press OK to play from where you landed.

## Still stuck

1. Turn on Settings > About > Diagnostics & Logging > **Diagnostic Logging**, make the problem happen again, and open **View Logs**. Take a photo of the screen or note the lines around the failure.
2. Open a [GitHub issue](https://github.com/Moonfin-Client/Roku/issues/new/choose) with your Roku model and OS version (Settings > System > About), the Moonfin version (Settings > About), your server and its version, and what you expected to happen.
3. For quick questions, the [Discord](https://discord.gg/moonfin) is friendly.
