# Installing FLOH IPTV on Fire TV and Android TV

*English · [Deutsch](ANLEITUNG-FIRETV.md)*

FLOH IPTV is a player for IPTV playlists (M3U) with a TV guide. It brings no channels: you
enter the playlist link of your own provider.

![Home screen](bilder/firetv-startseite.png)

## Fire TV (Stick, Cube)

1. Install **Downloader**: on the home screen choose **Find** / **Search**, type "Downloader" and
   install the app by *AFTVnews*.
2. Allow it to install apps: **Settings → My Fire TV → Developer Options → Apps from Unknown
   Sources** (or **Install unknown apps**) and switch on **Downloader**.
   No developer options? Open **Settings → My Fire TV → About** and click the device name seven
   times.
3. Open Downloader and enter this link:
   `kingflooow.github.io/floh-iptv/apk`
   (or in full: `https://github.com/kingflooow/floh-iptv/releases/latest/download/FLOH-IPTV.apk`)
4. **Install**, then **Open**. FLOH IPTV is now under *Apps*.

## Android TV / Google TV

The same with the **Downloader** app from the Play Store. Allow Downloader to install unknown
apps when the device asks the first time.

## Entering your playlist

The easy way is your phone:

1. Open FLOH IPTV and press **OK**, then **OK** again on *Enter a playlist on the phone*.
2. Scan the QR code on the TV with your phone (or open the address next to it in a browser). The
   phone has to be in the same Wi-Fi.
3. Paste your provider's playlist link or your Xtream Codes login and send it: the channel list
   loads.

Without a phone: press **OK** on *Playlist link* (or *Xtream Codes login*) in the settings, type on
the on-screen keyboard, confirm with **⏯ (Next)** and press **Back**.

The app takes the TV guide (EPG) from the playlist; otherwise you can enter a guide link in the
settings.

## Fire TV remote

| Key | Does |
|---|---|
| OK (centre) | open the channel list, play a channel |
| Up / Down | next / previous channel |
| ⏩ / ⏪ | next / previous channel, a page in the list |
| ⏯ | info bar, once more: options (audio track, favorite); in the channel list: options (favorite, hide a channel or group) |
| ☰ (menu) | settings |
| Back | hide the info bar, then Home; twice on Home: exit |

In a film: Left / Right jump (hold the key for bigger jumps), ⏩ / ⏪ five minutes, OK or ⏯ pause,
Up options (audio track, from the beginning), Down the list. Next time the film goes on where you
stopped.

Remotes with colour and channel keys (many Android TV devices) work as on a Samsung TV:
YELLOW favorite (in the channel list: options), GREEN favorites, BLUE settings, CH+/CH- channels.

![Full screen with info bar](bilder/firetv-vollbild.png)

## Updates

From version 1.8.0 on, the app looks for a new version by itself, loads it and asks whether to
install it. Choose *Install now*, confirm in Android's own window, then open the app again.
Settings and favorites stay. The first time, the device may want your permission first: switch
on *Install unknown apps* for FLOH IPTV, as you did for Downloader.

*Settings → Look for new versions* turns this off. Installing the new APK with Downloader works
as before; from a version before 1.8.0 it is the only way.
