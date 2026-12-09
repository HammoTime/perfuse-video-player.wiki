Perfuse suits a Windows x64 PC with access to at least one Plex, Jellyfin or Audiobookshelf server. If your films live on Plex and your books live on Audiobookshelf, you can search both from one window. If you only use Jellyfin, you can still turn that one collection into TV channels.

## What can I play?

| Your server | On demand | In the guide | Before a trip |
| --- | --- | --- | --- |
| Plex | Films and TV episodes, including on servers shared with you | TV channels use films and episodes with known running times | Sign in as the server owner to download an original. |
| Jellyfin | Films and TV episodes | The same TV guide includes eligible titles from visible Jellyfin libraries | Your account needs download permission. |
| Audiobookshelf | Audiobooks, including books split across audio files | Radio uses books with timed chapters | Your local Audiobookshelf account needs download permission. |

For video, Perfuse needs a playable single-file version of the film or episode. For books, it joins the audio files into one timeline. Audiobookshelf podcast and ebook libraries are outside the current player’s scope. [Connect your server](https://github.com/HammoTime/perfuse-video-player/wiki/Getting-started)

## Find a title before you remember which server has it

Press **Ctrl+K** and type part of a title. Each match identifies its server. If both Plex and Jellyfin have the film, you can choose the copy you want and resume the one you started. Remembered libraries can still show cached search results while the server is offline. To play a saved copy, open **Downloads**. [Libraries and search](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search)

## Put your collection on the air

Open **TV** halfway through a comedy and the next programme starts on schedule. **Radio** does the same with timed book chapters. You can listen over lunch, then open the book that evening and resume from your own saved place. [TV and Radio](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio)

What you want to tune into matters. Perfuse schedules titles you already have. For a football match coming in over an aerial, look at a tuner and the live TV features in your server software. [Plex Live TV & DVR](https://support.plex.tv/articles/225877347-live-tv-dvr/) · [Jellyfin Live Broadcast](https://jellyfin.org/docs/general/server/live-tv/)

## Know what happens to the original file

When you stream from a server, Perfuse requests the original you selected. Its embedded libmpv/FFmpeg player decodes the file on your PC. If you keep a 4K copy at home and a smaller copy for travel, select one under **Playback → Version**. The available files and the speed of your connection determine what you can stream. [Video playback](https://github.com/HammoTime/perfuse-video-player/wiki/Video-playback)

## Match the player to your connection

| When you’re watching | What helps |
| --- | --- |
| Wi-Fi drops out briefly | Perfuse reads up to five minutes ahead into a temporary disk cache. **Buffered** shows how much is ready on your PC. |
| A remote connection is consistently slow | Choose a lower-bitrate original if you have one. If you need the server to make a smaller stream on demand, the Plex and Jellyfin clients have transcoding options. [Plex streaming modes](https://support.plex.tv/articles/200430303-streaming-overview/) · [Jellyfin transcoding](https://jellyfin.org/docs/general/post-install/transcoding/) |
| You’ll be without a connection | Finish downloading the title before you go, then play it from **Downloads**. Your offline position stays on that Windows account. [Downloads and offline playback](https://github.com/HammoTime/perfuse-video-player/wiki/Downloads) |

## Keep listening while you browse

Start a book and collapse the player while you look for a film. A bookmark in the third audio file still points to a time in the whole book. When you’re streaming, progress goes back to Audiobookshelf so you can carry on in another client. [Audiobook controls](https://github.com/HammoTime/perfuse-video-player/wiki/Audiobooks)
