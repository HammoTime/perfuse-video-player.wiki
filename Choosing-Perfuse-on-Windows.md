If your films live on Plex, your TV series on Jellyfin and your books on Audiobookshelf, Perfuse gives you one place to find and play all three with the accounts you already use. Even a single library can become a set of stations you can tune into when you don’t have a particular title in mind.

## Find a title before you remember which server has it

Press **Ctrl+K** and type part of a title. Perfuse searches your visible libraries across all three services. Matches from its local title index appear as you type. When you pause, it checks connected servers for more. Each result names its source. If two servers have the same film, you can choose the copy you want, and that server keeps the resume position for it. [Libraries and search](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search)

Plex already searches across Plex servers, and Discover can tell you which streaming service carries a film. Perfuse is a better fit when the question is “Which of *my* servers has it?” and the answer might be Jellyfin or Audiobookshelf. [Plex Discover](https://support.plex.tv/articles/discover/)

If you choose **Remember me**, Perfuse keeps the server’s sign-in token in Windows Credential Manager. It saves the title index and artwork separately on your PC, so you can recognise a cached result while a server is offline. If you downloaded the title before disconnecting, open **Downloads** to play the saved copy.

## Put your collection on the air

Perfuse builds genre channels from films and episodes with known running times. Open **TV** halfway through a comedy, watch the last ten minutes and the next programme starts on schedule. **Radio** does the same with timed Audiobookshelf chapters. Tuning in leaves your personal watched status and listening position intact. You can sample a chapter over lunch and resume the book that evening exactly where you left it. [TV and Radio guide](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio)

Perfuse needs only your library to build these stations. For a football match coming over an aerial, Plex Live TV & DVR works with a compatible tuner. Jellyfin Live TV also supports tuner and IPTV sources and can record broadcasts. [Plex Live TV & DVR](https://support.plex.tv/articles/225877347-live-tv-dvr/) · [Jellyfin Live TV](https://jellyfin.org/docs/general/server/live-tv/)

## Know what happens to the original file

Perfuse is a native Windows x64 app. When you play a film, the server sends the selected original file and the embedded libmpv/FFmpeg player decodes it on your PC. This avoids the work of re-encoding video on the server. If you keep both a 4K and a 1080p copy, choose one under **Playback → Version**, or set **Preferred original file** to choose the highest or lowest available resolution by default. [Video playback](https://github.com/HammoTime/perfuse-video-player/wiki/Video-playback)

Plex for Windows has a native player, and Jellyfin’s desktop client also uses libmpv and supports hardware decoding. When either client direct plays the same file, it receives the same encoded video. In a browser, direct play also depends on which container, audio, video and subtitle formats that browser supports. [Plex for Windows](https://support.plex.tv/articles/windows-and-macos-intro-installation/) · [Jellyfin Desktop](https://github.com/jellyfin/jellyfin-desktop) · [Jellyfin codec support](https://jellyfin.org/docs/general/clients/codec-support/)

On Windows, Perfuse uses DirectX 11 for video output and selects hardware decoding when available. If a particular file gives you sound and a blank picture, **Servers & settings → Playback** lets you try software decoding or the compatibility renderer the next time you open it. [Troubleshoot video output](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting)

## Match the player to your connection

| When you’re watching | What helps |
| --- | --- |
| At home, with occasional Wi-Fi dips | Perfuse reads up to five minutes ahead into a temporary disk cache. The **Buffered** counter shows what’s already on your PC. You can seek within that footage or keep watching through a brief interruption. |
| Away from home, on a consistently slow link | Perfuse needs enough bandwidth for the selected original. Choose a lower-bitrate copy if you have one. If you need the server to make a smaller stream on demand, Plex and Jellyfin clients can request a transcode. [Plex streaming modes](https://support.plex.tv/articles/200430303-streaming-overview/) · [Jellyfin transcoding](https://jellyfin.org/docs/general/post-install/transcoding/) |
| On a flight with no connection | Before you leave, download a film, episode or audiobook in Perfuse. Open **Downloads** to play it on the plane, even if you’ve restarted Perfuse. Plex for Windows also offers downloads for eligible Plex Pass users. [Save a title for offline playback](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search#save-a-title-for-offline-playback) · [Plex desktop downloads](https://support.plex.tv/articles/downloads-on-desktop/) |

## Keep listening while you browse

Start an Audiobookshelf book, collapse the player and browse your film libraries while it keeps playing. Even when a book spans several audio files, Perfuse treats it as one timeline. A bookmark in the third file points to a time in the whole book, and your listening position goes back to Audiobookshelf so you can carry on in another client. Expand the player to jump to a saved passage, change speed or stop at the end of a chapter. [Audiobook controls](https://github.com/HammoTime/perfuse-video-player/wiki/Audiobooks)
