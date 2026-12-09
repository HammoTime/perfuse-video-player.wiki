You’ll need a Windows x64 PC and access to at least one Plex, Jellyfin or Audiobookshelf server.

## Install Perfuse

Download the file ending in `windows-x64-setup.exe` under **Assets**, run it and open Perfuse. [Latest Windows release](https://github.com/HammoTime/perfuse-video-player/releases/latest)

On first launch, review **Perfuse and playback licences**. Choose **Accept and download** to let Perfuse fetch and verify the playback libraries, or **Accept and continue** if they’re already installed.

## Connect your first server

![Perfuse’s welcome screen with Plex, Jellyfin and Audiobookshelf side by side](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/connect.png)

Choose the service that holds the first film, episode or book you’d like to play. **Remember me on this computer** saves its sign-in token in Windows Credential Manager.

### Plex

Choose **Sign in with Plex** and complete sign-in in the browser. Back in Perfuse, tick the servers you want, including any shared with you, and choose **Add 1 server**. The button counts your selections. If you have a server address and token, you can use **Connect manually with an address and token**.

### Jellyfin

Enter your server address and account details, then choose **Connect**. If Quick Connect is enabled, enter the server address, select **Use Quick Connect** and enter the displayed code in the **Quick Connect** settings on a device already signed in to Jellyfin.

### Audiobookshelf

Enter your server address and the username and password for your **local Audiobookshelf account**, then choose **Connect**.

For a manual connection, enter the HTTP or HTTPS address and port that opens the service at its root, such as `https://books.example.org`. If you normally use a path such as `/audiobookshelf`, ask the server administrator for a root address.

## Open your libraries

Choose **Continue to Perfuse**. Your server and its libraries appear in the sidebar. On a server’s Home screen, **Continue Watching** takes you back to a film already in progress.

![The Screening Room server’s Home in Perfuse, with Big Buck Bunny in Continue Watching and Movies in the sidebar](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/home.png)

Open a film or book and choose **Play** or **Resume**. For an episode, choose the show and season first. To add the next connection, open **Servers & settings → Servers → Add server**.

[Find a title across servers](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search) · [Troubleshoot a connection](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting) · [Screenshot credits](https://github.com/HammoTime/perfuse-video-player/blob/main/docs/screenshots/CREDITS.md)
