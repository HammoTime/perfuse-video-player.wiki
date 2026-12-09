If you keep films on Plex, shows on Jellyfin or books on Audiobookshelf, Perfuse gives them a home on your Windows x64 PC. One server is enough.

## What can I play?

| Your server | What you can play | Who can download |
| --- | --- | --- |
| Plex | Films and TV, including shared libraries | The server owner |
| Jellyfin | Films and TV | Accounts with download permission |
| Audiobookshelf | Audiobooks, including multi-file books | Local accounts with download permission |

Video needs a playable single-file original. Audiobookshelf podcasts and ebooks are outside the current player’s scope. [Connect your server](https://github.com/HammoTime/perfuse-video-player/wiki/Getting-started)

## Find a title before you remember which server has it

![A Ctrl+K search finds Big Buck Bunny on both Screening Room and Living Room.](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/search.png)

Two servers have *Big Buck Bunny*. Press **Ctrl+K**, type `bunny`, then choose the server whose copy you want. That server keeps its own resume point. [Search your libraries](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search)

## Put your collection on the air

A film with a running time can join a TV channel. A book with timed chapters can join a Radio station. Both follow the clock and keep your personal place intact. To receive a broadcast such as a football match, look at your server’s tuner features. [See Perfuse’s guides](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio) · [Plex Live TV & DVR](https://support.plex.tv/articles/225877347-live-tv-dvr/) · [Jellyfin Live Broadcast](https://jellyfin.org/docs/general/server/live-tv/)

## Know what happens to the original file

Perfuse plays the selected original on your PC using libmpv and FFmpeg. If you keep both a 4K copy and a smaller version, choose between them under **Playback → Version**. [Video controls](https://github.com/HammoTime/perfuse-video-player/wiki/Video-playback)

## Match the player to your connection

- **Wi-Fi drops briefly.** The temporary disk cache can hold up to five minutes ahead. **Buffered** shows how much is ready.
- **A remote link is consistently slow.** Choose a lower-bitrate original if you have one. If you need a smaller stream made on demand, the Plex and Jellyfin clients have transcoding options. [Plex streaming modes](https://support.plex.tv/articles/200430303-streaming-overview/) · [Jellyfin transcoding](https://jellyfin.org/docs/general/post-install/transcoding/)
- **You’ll be offline.** Download the original while connected, then open it from **Downloads**. Its position stays on that PC. [Downloads and offline playback](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads)

## Keep listening while you browse

A book split across several files still has a single timeline. Collapse the player while you look for a film, then select the book’s cover to return to the same passage. Streaming progress goes back to Audiobookshelf. [See the dock and full player](https://github.com/HammoTime/perfuse-video-player/wiki/Audiobooks)
