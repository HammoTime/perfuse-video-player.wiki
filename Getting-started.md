Perfuse plays films and TV from Plex and Jellyfin, and audiobooks from Audiobookshelf, on a Windows x64 PC. To get started, you’ll need access to at least one of those servers.

## Install Perfuse

1. Open the latest release on GitHub and download the installer ending in `windows-x64-setup.exe` from **Assets**. [Download Perfuse](https://github.com/HammoTime/perfuse-video-player/releases/latest)
2. Run the installer and open Perfuse. On first launch, review **Perfuse and playback licences**.
3. Choose **Accept and download** if Perfuse needs the playback libraries. It checks the downloaded files before installing them for your Windows account. If the libraries are already available, choose **Accept and continue**.

## Connect your first server

Choose your service. Leave **Remember me on this computer** selected if you want Perfuse to reconnect next time. Perfuse saves the sign-in token in Windows Credential Manager.

When the form asks for a **Server address**, enter the full `https://` or `http://` address, including the port if your server uses one. Perfuse expects the server at the root of that address. For example, a dedicated hostname such as `https://books.example.org` works for a server configured there. A setup that requires a path such as `/audiobookshelf` needs its own root address.

### Plex

1. Choose **Sign in with Plex** and sign in through your browser. Perfuse continues automatically when you’ve finished. If you closed the browser tab, choose **Open the sign-in page again**.
2. Tick the servers you want to add. The list can include servers shared with you. If a server lists several addresses, choose one your PC can reach.
3. Select **Add 1 server**. If you ticked several, the button shows the number you chose.

If you have a server address and Plex access token, expand **Connect manually with an address and token**, enter them in their respective fields and choose **Connect**.

### Jellyfin

Enter your server address and Jellyfin username and password, then select **Connect**. You can leave the password field empty if your account has no password.

If your server has Quick Connect enabled, enter the server address and choose **Use Quick Connect**. On a device already signed in to Jellyfin, open your user settings, choose **Quick Connect** and enter the code shown in Perfuse. Perfuse connects when it receives approval.

### Audiobookshelf

Enter your server address and the username and password for your **local Audiobookshelf account**, then choose **Connect**. Perfuse lists the audiobook libraries that account can access.

## Open your libraries

After connecting one server, you can give it a **Name in Perfuse**. Choose **Continue to Perfuse** to start browsing, or **Add another server** to connect your next one. You can also add one later under **Servers & settings → Servers → Add server**.

From **Home**, choose a library and open a title. For a film or episode, choose **Play** or **Resume**. For an audiobook, open the book to start listening or pick a chapter. You can also open **TV** or **Radio** in the sidebar to tune into a scheduled selection.

[Browse libraries and search](https://github.com/HammoTime/perfuse-video-player/wiki/Libraries-and-search) · [Troubleshoot a connection](https://github.com/HammoTime/perfuse-video-player/wiki/Troubleshooting) · [User guide](https://github.com/HammoTime/perfuse-video-player/wiki/Home)
