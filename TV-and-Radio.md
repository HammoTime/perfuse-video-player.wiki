When you’d like something to watch or listen to, **TV** turns your Plex and Jellyfin films and episodes into scheduled channels. **Radio** does the same for chapters from your Audiobookshelf library. Both guides follow the clock. You can join a film halfway through or listen to a single chapter and keep your own resume point and watched status.

## Watch a TV channel

1. Connect a Plex or Jellyfin server and make at least one movie or TV library visible.
2. Select **TV** in the sidebar. Each channel shows what’s **On now**, the minutes remaining and what’s **Up next**.
3. Select the triangular play button beside the channel name. Playback starts at the current point in the schedule and moves to the next programme automatically.
4. To return to the guide, move the pointer over the player to reveal the controls and select **Stop TV** (×).

In the example below, Comedy has 10 minutes of *Big Buck Bunny* left, with *Caminandes: Llamigos* up next. Your own channels reflect the titles and genres in your visible libraries. Each film or series belongs to one channel at a time, and the channel plays through its rotation before repeating a programme.

![TV guide showing Variety TV, Comedy and Science Fiction & Fantasy](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/tv.png)

To start a film from the beginning or pause it for later, open the title in its library. [Play a film or episode on demand](https://github.com/HammoTime/perfuse-video-player/wiki/Video-playback)

## Listen to a radio station

1. Connect an Audiobookshelf server with a visible audiobook library. Radio uses books with timed chapters.
2. Open **Radio** in the sidebar. Read the chapter and book title on each station, then select the station’s play button.
3. Browse while the station plays. The dock at the bottom of the window shows the station and current programme. Use its speaker control to change the volume or **Stop radio** (×) to end playback.

In the guide below, Classics has two minutes of *Down the Rabbit-Hole* left. Tuning in plays those two minutes and carries on to the next scheduled chapter.

![Radio guide showing chapters from A Christmas Carol, The Wonderful Wizard of Oz and Alice’s Adventures in Wonderland](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/radio.png)

To hear the chapter from the beginning or set a sleep timer, open the book in its library. To take it with you, download it while you’re connected. [Audiobook controls](https://github.com/HammoTime/perfuse-video-player/wiki/Audiobooks) · [Downloads](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads)

## If the guide is empty

1. Open **Servers & settings → Servers**, expand the server and check **Visible libraries**.
2. If **TV** is empty, check that a visible library has a film or episode with a known running time. If **Radio** is empty, check that at least one book in a visible library has timed chapters on Audiobookshelf.
3. Return to **TV** or **Radio** and select **Refresh guide** beside the heading. Channels appear when Perfuse finishes loading eligible titles.

If the server is offline or the sign-in has expired, restore the connection and refresh again. [Troubleshooting](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting)

[Screenshot artwork and credits](https://github.com/HammoTime/perfuse-video-player/blob/main/docs/screenshots/CREDITS.md)
