## A server is offline or needs a new sign-in

Open **Servers & settings → Servers**, expand the affected server and select **Check connection**. Then open its **Home** in the sidebar to see what needs attention.

- **Can’t reach the server.** Open the same server address in a browser on this PC. Check the hostname, port and network connection, then choose **Try again** in Perfuse.
- **Sign-in expired.** Choose **Sign in again**. For Jellyfin Quick Connect, approve the new code on a device already signed in to that server. If the server has disabled Quick Connect, use your Jellyfin username and password.
- **Perfuse rejects the address.** Enter the HTTP or HTTPS address and port, such as `http://192.168.1.30:8096`. Perfuse needs the service at the root of the address. If your usual address ends in a path such as `/jellyfin`, ask the server administrator for a root address. [Connection steps for each service](https://github.com/HammoTime/perfuse-video-player/wiki/Getting-started)

## A title or station is missing

1. Check the title appears when you sign in to the server’s own library with the same account. In Perfuse, expand that server under **Servers & settings → Servers** and check **Visible libraries**.
2. Open the library and choose **Refresh**. Press **Ctrl+K** to search again and let **Checking libraries…** finish. An **Offline** result is a title Perfuse remembers from that server. A copy you’ve saved for offline playback is available in **Downloads**.
3. For an empty **TV** guide, check that a visible Plex or Jellyfin film or episode has a running time. **Radio** needs a visible Audiobookshelf book with timed chapters. Open the guide and choose **Refresh guide**. [How the TV and Radio guides choose programmes](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio)

## A download is unavailable or failed

If there’s no arrow on the library card, open the title and look for **Download** on its details screen. This is how downloads work in 0.10.0. If the button is disabled, finish or cancel the current transfer and check the server connection.

For a permission error, check which account you used. Plex requires the server owner, and Jellyfin and Audiobookshelf require download permission. For a disk error or incomplete copy, follow the recovery steps in the downloads guide. [Fix a failed download](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads#if-a-download-stops)

## Video buffers or the picture doesn’t display correctly

Perfuse streams the original video file. If you see a message about multiple parts, open **Playback → Version** on the title’s details screen and choose a single-file original if one is available. If playback stalls and **Buffered** keeps dropping towards zero, try a lower-resolution original.

If you can hear the audio but the picture is blank or distorted, open **Servers & settings → Playback**. Set **Hardware decoding** to **Off (software decoding)** and reopen the title. If that doesn’t help, try **DirectX 11 renderer → Compatibility (gpu)** and reopen it again. Reopening the title applies the change.

## Playback setup or an update needs attention

If the initial playback library download failed, restore the internet connection and select **Retry playback setup**. To update an existing installation, open **Servers & settings → Updates & about**.

| To update | What to select |
| --- | --- |
| Playback libraries | Under **3rd party libraries**, select **Check for Updates**. If an update is available, select **Update**, review the licences and confirm the download. |
| The Perfuse app | Under **About**, select **Check for Perfuse updates** and follow the available update action. Your installed version appears here too. |

## Report a problem

Check the GitHub issues for the same error. If you open a new issue, include the Perfuse version from **Updates & about**, your server type, the steps that triggered the problem and the exact error text. For a playback issue, say whether you opened the title from its library, a station or **Downloads**. Remove tokens, sign-in codes and private server addresses from any text or screenshots you share. [Search or open a Perfuse issue](https://github.com/HammoTime/perfuse-video-player/issues)
