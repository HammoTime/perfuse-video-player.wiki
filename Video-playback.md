Play a film or episode in its original quality from Plex or Jellyfin. Perfuse opens the file in its built-in player and saves your progress to the server that holds it.

## Start a film or episode

1. Open a film in a Plex or Jellyfin library. For a series, choose the season and episode. You can also press **Ctrl+K** to find a title across your visible libraries.
2. If you keep several copies of the same title, look under **Playback → Version** on its detail page and choose the original file you want.
3. Choose **Play**. If you’ve already started the title, choose **Resume** to carry on or **Play from beginning** to start over.
4. When you’re done, use **Close player and save progress** at the top left. **Resume** takes you back to that point when you next open the title.

To watch offline, select a version on the detail page and choose **Download**. When it’s ready, open **Downloads** and choose **Play**. The saved copy keeps its own resume point on this PC. [Save a film, episode or season for offline playback](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads)

## Use the player

Move the pointer over the picture to reveal the controls.

| To do this | Use |
| --- | --- |
| Pause or resume | **Space** or the on-screen play/pause button |
| Replay the last line or skip ahead | **Left** or **Right** arrow to move 10 seconds |
| Jump to a specific point | Click or drag the playback bar |
| Change the spoken language or commentary | Select **Audio track** repeatedly to cycle through the file’s embedded tracks |
| Turn captions on or off | Select **Subtitles** to cycle through embedded tracks and the off setting |
| Change playback speed | Select the speed button, usually **1×**, and choose a speed from **0.5×** to **2×** |
| Change the volume | Drag the speaker slider in the full set of controls |
| Go fullscreen or return to the window | Press **F11** to toggle fullscreen, or **Esc** to leave it |

### Continue a series

When playing a series from a server, let an episode finish and Perfuse starts the next one when available, including across seasons. Use **Next episode** or **Previous episode** to move through the series yourself. For downloaded episodes, choose the next one from **Downloads**.

## Keep video above another window

Choose the **Always on top** pin in the title bar, then resize the playback window. At a small size, Perfuse switches to compact controls. Widen the window again for the full set.

## Choose a playback default

Open **Servers & settings → Playback → Preferred original file** if you regularly choose the same type of copy. Select **Server order**, **Highest resolution** or **Lowest resolution**. You can still choose a different version on an individual title.

The **Buffered** indicator shows how much video Perfuse has read ahead, up to five minutes in its temporary disk cache. The amount available depends on how quickly your connection can deliver the original file.

If the original file keeps buffering or the picture looks wrong, follow the playback checks in [Troubleshooting](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting).

To let a scheduled channel choose what plays next, open **TV** in the sidebar. [Watch a TV channel](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio#watch-a-tv-channel)
