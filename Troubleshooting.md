## A server is offline or needs a new sign-in

Open **Servers & settings → Servers**, expand the server and choose **Check connection**. Its **Home** in the sidebar shows the result.

![The Plex connection screen says the sign-in expired and offers Sign in with Plex.](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/plex-sign-in.png)

- **Sign-in expired.** If you see the Plex message above, choose **Sign in with Plex** to open a fresh browser sign-in. For Jellyfin Quick Connect, approve the new code on a device already signed in to that server.
- **Can’t reach the server.** Open the same address in a browser on this PC. Check the hostname, port and network connection, then choose **Try again** in Perfuse.
- **Address rejected.** Enter the HTTP or HTTPS address and port where the service opens at the root. If it normally opens at a path such as `/jellyfin`, ask the server administrator for a root address. [Connection instructions](https://github.com/HammoTime/perfuse-video-player/wiki/Getting-started)

## A title or station is missing

Check the title in the server’s own library using the same account. In Perfuse, check **Servers & settings → Servers → Visible libraries**, then **Refresh** the library. Give **Ctrl+K** search time to finish checking connected libraries. An **Offline** match is a remembered title. Saved files are in **Downloads**.

For an empty guide, check the source material. **TV** needs a film or episode with a running time. **Radio** needs an audiobook with timed chapters. Choose **Refresh guide** once the server is connected. [TV and Radio](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio)

## A download is unavailable or failed

If the library card has no arrow, open the title’s details and choose **Download**. If the button is disabled, check the connection and finish or cancel the current transfer. Plex downloads require the owner’s account. Jellyfin and Audiobookshelf require download permission. [Disk errors and incomplete copies](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads#if-a-download-stops)

## Video buffers or the picture doesn’t display correctly

If **Buffered** keeps dropping towards zero, try a smaller original under **Playback → Version**. If you get a message about a multipart video, select a single-file version.

![Playback settings with selectors for Preferred original file, Hardware decoding and DirectX 11 renderer.](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/playback-settings.png)

**Sound but no picture?** Open **Servers & settings → Playback**. Change **Hardware decoding** to **Off (software decoding)**, then reopen the title. If the picture is still blank or distorted, try **DirectX 11 renderer → Compatibility (gpu)** and reopen it again.

## Playback setup or an update needs attention

- **First launch.** Restore the internet connection and select **Retry playback setup**.
- **Playback libraries.** Under **Servers & settings → Updates & about → 3rd party libraries**, select **Check for Updates**, then review and confirm the download.
- **The app itself.** Under **Updates & about → About**, select **Check for Perfuse updates**. Your installed version is listed here too.

## Report a problem

Include the Perfuse version, server type, what you did and the error text. For playback issues, say whether you opened the title from a library, a station or **Downloads**. Remove account tokens, sign-in codes and private server addresses from anything you share. [Search or open a Perfuse issue](https://github.com/HammoTime/perfuse-video-player/issues)
