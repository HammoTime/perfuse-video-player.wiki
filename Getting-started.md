You’ll need a Windows x64 PC and access to a Plex, Jellyfin or Audiobookshelf server. Start with the server that has the first film, episode or book you’d like to play. You can add the others later.

## Install Perfuse

1. Open the latest release on GitHub. Under **Assets**, download the file ending in `windows-x64-setup.exe`. [Download Perfuse for Windows x64](https://github.com/HammoTime/perfuse-video-player/releases/latest)
2. Run the installer and open Perfuse. On first launch, review **Perfuse and playback licences**.
3. If you agree and Perfuse needs the playback libraries, choose **Accept and download**. Perfuse verifies the download before installing it for your Windows account. If the libraries are already present, choose **Accept and continue**.

## Connect your first server

Choose your service and follow its steps below. Select **Remember me on this computer** if you want Perfuse to reconnect the next time you open it. Perfuse stores remembered sign-in tokens in Windows Credential Manager.

For a **Server address**, enter the full HTTP or HTTPS address, including the port if needed. For example, `https://books.example.org` works when Audiobookshelf is hosted at the root of that address. If you usually visit a path such as `/audiobookshelf`, ask the person who runs the server for an address that opens the service at its root.

### Plex

1. Choose **Sign in with Plex**. Sign in to Plex in the browser window that opens, then return to Perfuse. If you closed the tab, choose **Open the sign-in page again**.
2. Tick the servers you want to add. The list can include servers shared with you. If a server offers several addresses, pick one your PC can reach.
3. Choose **Add 1 server**. The button shows the number of servers you’ve selected.

If you have a Plex server address and access token, you can use **Connect manually with an address and token**. Enter each in its own field and choose **Connect**.

### Jellyfin

Enter your server address, Jellyfin username and password, then choose **Connect**. Leave the password field empty if your account has no password.

If your server has Quick Connect enabled, enter the server address and choose **Use Quick Connect**. On a device already signed in to Jellyfin, open your user settings, choose **Quick Connect** and enter the code shown in Perfuse. Once you approve it, Perfuse connects.

### Audiobookshelf

Enter the server address and sign in with the username and password for your **local Audiobookshelf account**. Choose **Connect** to load the audiobook libraries your account can access.

## Open your libraries

1. Check the list of libraries Perfuse found. If you added one server, you can give it a **Name in Perfuse** that you’ll recognise in the sidebar. Choose **Continue to Perfuse**.
2. In the sidebar, select a library under that server. Open a film or audiobook. For a TV series, open the show, then a season and an episode.
3. Choose **Play** to start a new title or **Resume** to pick up one you’ve already started. On a book, you can also select a chapter.

![A Plex server’s Home screen in Perfuse, with Continue Watching and Recently Added shelves and its libraries in the sidebar](https://raw.githubusercontent.com/HammoTime/perfuse-video-player/main/docs/screenshots/home.png)

To connect another server, open **Servers & settings → Servers → Add server**. During first-time setup, **Add another server** also lets you connect it before you start browsing.

[Find a title across servers](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search) · [Tune in to TV or Radio](https://github.com/HammoTime/perfuse-video-player/wiki/TV-and-Radio) · [Troubleshoot a connection](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting) · [Screenshot credits](https://github.com/HammoTime/perfuse-video-player/blob/main/docs/screenshots/CREDITS.md)
