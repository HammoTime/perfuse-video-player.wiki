## A server is offline or needs a new sign-in

Open **Servers & settings → Servers** and expand the affected server. Select **Check connection** to get its current status.

- **Can’t reach the server.** On the same PC, check that you can open the server address in a browser. Check the hostname, port and network connection, then choose **Try again** in Perfuse.
- **Sign-in expired.** Choose **Sign in again** and complete that service’s sign-in. For Jellyfin Quick Connect, approve the new code on a device already signed in to the same server.
- **A manual address fails.** Use the server’s HTTP or HTTPS origin, including its port if needed. A server that requires a path prefix such as `/jellyfin` needs an address where the service is available at the root. [Connection steps for each service](https://github.com/HammoTime/perfuse-video-player/wiki/Getting-started)

## A title or station is missing

1. Under **Servers & settings → Servers**, expand the server and check **Visible libraries**. Verify that your account can see the title in the server’s own library.
2. Open the library in Perfuse and choose **Refresh**. If you’re searching with **Ctrl+K**, allow the server results to arrive after the cached matches.
3. For an empty **TV** guide, check that a visible Plex or Jellyfin film or episode has a running time. For **Radio**, check that an audiobook has timed chapters. Return to the guide and choose **Refresh guide**. [TV and Radio](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio)

## Video buffers or the picture doesn’t display correctly

Perfuse streams the original file. If playback keeps catching up with the **Buffered** indicator, try a lower-resolution original under **Playback → Version** on the title’s detail page, if your server has one.

If audio plays but the picture is blank or distorted, open **Servers & settings → Playback**. Try **Hardware decoding → Off (software decoding)**, then reopen the title. If the problem persists, try **DirectX 11 renderer → Compatibility (gpu)** and reopen it again. Change one setting at a time so you can see which one helps.

## Playback setup or an update needs attention

If the initial playback download failed, restore the connection and select **Retry playback setup**. To check an existing installation, open **Servers & settings → Updates & about**.

| To update | What to select |
| --- | --- |
| Playback libraries | Under **3rd party libraries**, select **Check for Updates**. If an update is available, select **Update**, review the licences and confirm the download. |
| The Perfuse app | Under **About**, select **Check for Perfuse updates** and follow the available update action. Your installed version appears here too. |

If you report a problem, include the Perfuse version, the server type, the steps that triggered it and the error text. Remove account tokens and sign-in codes from any screenshot you share. [Perfuse issues](https://github.com/HammoTime/perfuse-video-player/issues)
