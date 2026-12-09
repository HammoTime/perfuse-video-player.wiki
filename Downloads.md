Download a title while you can reach your server. When **Play** appears beside it in **Downloads**, the copy is ready to take offline.

## Save your first title

Open a film, episode or audiobook and select **Download** beside the playback controls. Here, Perfuse will save the 1080p copy of *Big Buck Bunny*. If a video has several versions, choose one under **Playback → Version** first. This route works from 0.10.0 onwards.

![Big Buck Bunny’s detail page with Download beside Resume and Play from beginning](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/film.png)

Open **Downloads** in the sidebar. Wait for the title to appear with its own **Play** button. A multi-file audiobook keeps its chapter timeline.

![Downloads showing Big Buck Bunny from Screening Room, with a Play button beside Remove](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/downloads.png)

### Download straight from the library

From 0.10.1 you can also use the download arrow on a film or book card, beside an episode or next to a search result. For video, the arrow uses your **Preferred original file** setting.

To take a series or season, select its arrow and confirm **Download show** or **Download season**. Check available disk space first. If a transfer stops, start the same download again. Perfuse skips the episode versions you’ve already saved.

## Play after restarting Perfuse

Choose **Downloads** in the sidebar, or **Open downloads** on the sign-in screen. Select **Play**. The saved copy keeps its own position on this Windows account, including after you sign out of the server. Streaming from the server’s library updates your server progress.

## Check what your server allows

| Server | Download requirement |
| --- | --- |
| Plex | The server owner’s account and a single-file film or episode. |
| Jellyfin | An account with download permission and a single-file film or episode. |
| Audiobookshelf | A local account with download permission. Books can span several audio files. |

## If a download stops

- **Download is disabled.** Reconnect to the server and finish or cancel the current transfer. For a permission error, check the account requirements above.
- **The file couldn’t be written.** Check free disk space, then start the download again.
- **The saved copy is incomplete.** Remove it, reconnect and download the title again.

To free space, stop playing the copy and choose **Remove → Remove download**. This also deletes its local resume position. [Troubleshooting](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting) · [Screenshot credits](https://github.com/HammoTime/perfuse-video-player/blob/main/docs/screenshots/CREDITS.md)
