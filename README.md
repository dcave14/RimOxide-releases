<h1 align="center"><img src="docs/media/wordmark.png" alt="RimOxide" width="480"></h1>

RimOxide is a free, fast mod manager for RimWorld on Windows and macOS, made by the community. It is not official.
It finds your mods, sorts them, keeps named lists, checks them for problems, downloads and updates
Workshop mods, keeps checkpoints of your setup, and starts the game.
You can bring your mod lists, rules and colours over from the mod manager you used before.

<p align="center">
  <img src="docs/media/hero.gif" width="100%"
    alt="RimOxide finds a mod as you type and shows its details, sorts the list with a reason for each move, then saves">
</p>

This is a beta. Back up your saves and mod lists before you use it.

The Windows build is code-signed and has been tried on two PCs only.
The [Mac version](#macos) is an early beta. We tested mod management and game launch in an Intel Mac virtual machine.
Our [Apple silicon checks](https://github.com/dcave14/RimOxide-releases/actions/workflows/apple-silicon.yml)
verify the signed download, launch the app in the background, and check the updater settings and Steam helper.
They don't test the graphical interface, a live Steam session or a RimWorld launch.

To get it, see [Download](#download) below.

## See it in action

The pictures and the video on this page show an invented modlist.

Search as you type, then drag a mod where it belongs.

![A few letters narrow the list, and a found mod is dragged from the inactive list into the active one](docs/media/find.gif)

Every problem says what is wrong, and its line offers the fix. Sort then clears the load-order lines.

![Problems: a line and its fixes, the line gone after one, then Sort list and Apply order take 32 problems down to 1](docs/media/fix.gif)

Switch between seven themes, dark or light.

![The same workspace in each of the seven themes, one after another](docs/media/themes.gif)

A short tour as a video (MP4, 7 MB). The picture opens the file's page; "View raw" there downloads it:

<a href="docs/media/rimoxide-tour.mp4">
  <img src="docs/media/tour-poster.png" width="100%"
    alt="Watch the tour: a short video of under a minute">
</a>

## Looks

<table>
  <tr>
    <td>
      <a href="docs/media/workspace-dark.png"><img src="docs/media/workspace-dark.png" alt="The workspace in the Dark theme"></a>
    </td>
    <td>
      <a href="docs/media/workspace-light.png"><img src="docs/media/workspace-light.png" alt="The workspace in the Light theme"></a>
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/media/theme-midnight.png"><img src="docs/media/theme-midnight.png" alt="The workspace in the Midnight theme"></a>
    </td>
    <td>
      <a href="docs/media/theme-moss.png"><img src="docs/media/theme-moss.png" alt="The workspace in the Moss theme"></a>
    </td>
  </tr>
</table>

The seven themes are Dark, Light, Ashfall, Glacier, Moss, Midnight and Sandstone.
More pictures: [the sort proposal](docs/media/sort-review.png), [the Problems panel](docs/media/problems.png),
[the command palette](docs/media/palette.png) and [the Glacier theme](docs/media/theme-glacier.png).

## Download

Get it from the [Releases page](https://github.com/dcave14/RimOxide-releases/releases), the newest entry at the top.

### macOS

For macOS 12 Monterey or later, download the newest ZIP whose name starts with
`RimOxide-macOS-Universal-` from [Releases](https://github.com/dcave14/RimOxide-releases/releases).
It includes Intel and Apple silicon builds. The XML file is for the updater.

#### Do I need Rosetta?

RimOxide runs natively on Apple silicon. If you use the Steam client for Workshop downloads,
you can skip SteamCMD.

**The optional SteamCMD installer requires [Rosetta](https://support.apple.com/en-us/102527) on Apple silicon.**
Valve supplies an Intel-only installer. If macOS prompts you to install Rosetta when setting up SteamCMD,
choose **Install** and follow the prompts.

#### Install and open RimOxide

1. To check the download, open Terminal and type `shasum -a 256` followed by a space.
   Drag the ZIP from Finder into Terminal and press Return.
   Compare the result with the SHA-256 shown beside the ZIP on GitHub. Stop if they differ.
2. Double-click the ZIP, drag **RimOxide** into **Applications**, then open it from there.
3. This beta has no Apple Developer ID signature or Apple notarization. If macOS says it
   cannot verify the developer, dismiss the alert. Only if you trust this download, go to
   **System Settings > Privacy & Security**, scroll to **Security**, and click **Open Anyway**
   beside RimOxide. On Monterey, use **System Preferences > Security & Privacy > General**.
4. Confirm **Open** and authenticate if prompted. If the button is missing, try opening
   RimOxide again, then return to settings. A managed Mac may restrict this option.

Leave Gatekeeper enabled. If macOS reports malware or a damaged app, stop and report it.
See [Apple's guidance on opening apps](https://support.apple.com/en-us/102445).

### Windows

Pick the file whose name starts with RimOxide- and ends with -windows-x64.zip.
Unzip it into any folder you like and run rimoxide.exe. Nothing is installed.

## Windows may warn you the first time

This beta is code-signed, but RimOxide is new, so Windows may not recognise it yet.

- **"Windows protected your PC"**: click **More info**, check that the app is rimoxide.exe, then click **Run anyway**.
  This comes back for each new version until Windows learns the file.
- **Edge says the file "isn't commonly downloaded"**: open Downloads (Ctrl+J), click the "..." next to the file,
  choose **Keep**, then **Show more** and **Keep anyway**.
- **Smart App Control**: this beta is signed, so Smart App Control should let it run. That has not been tried yet.
  If it blocks RimOxide there is no "Run anyway" button and no exception for one app; please tell us.
  You can see whether it is on in **Settings > Windows Security > App & browser control**.

## Check your Windows download

Only download RimOxide from the Releases page. Before you run it, you can check that your zip is exactly
the one that was published:

1. Open PowerShell in the folder that holds the zip. In File Explorer, type `powershell` in the address bar
   and press Enter.
2. Run `Get-FileHash .\RimOxide-0.9.3-windows-x64.zip`, with the name of the zip you downloaded.
3. Compare the long code under **Hash** with the zip's line in SHA256SUMS.txt on the release page, or with
   the "sha256:" value GitHub shows beside the file. Upper and lower case do not matter, but every other
   character must be the same. If they differ, delete the zip and tell us.

## What it needs

- Windows 10 or 11, 64-bit, or macOS 12 or later with Metal support.
- RimWorld, from Steam or not.
- On Mac, the Workshop tab uses the built-in WebKit browser.
- On Windows, the Workshop tab needs Microsoft Edge WebView2. Most Windows PCs already have it.
  If it is missing, install the WebView2 Runtime from Microsoft's website.

## Your data

On Mac, the data folder is `~/.local/share/rimoxide` or `$XDG_DATA_HOME/rimoxide` if you set that variable.
In Finder, choose **Go > Go to Folder** and paste the path. Use this folder wherever the Windows
instructions below refer to `%LOCALAPPDATA%\RimOxide`.

On Windows, RimOxide keeps its settings, profiles, checkpoints, logs, the copies of saves it makes
before a launch, the Workshop sign-in and a cache it can always rebuild (among other things
the pictures of mod descriptions) in this folder, wherever rimoxide.exe is:

    %LOCALAPPDATA%\RimOxide

So your data does not travel with the program folder: copying that folder to another PC copies the
program only.
Deleting the program folder does not touch that folder. RimOxide may also keep work files
in a RimOxideData folder at the top of your game's drive, when the game is on another drive,
and checkpoints in a folder you chose yourself.

A profile can have its own folder for RimWorld's settings and saves ("Own settings and
saves" in the profile menu). RimWorld then keeps that profile's settings and saves in the
profile's folder, not in its usual folder. That folder is inside %LOCALAPPDATA%\RimOxide
(in its "p" folder) unless you picked another place in Settings, Game & folders, "Folder for
profile settings and saves". A profile that goes back to the shared settings, or is deleted
with "Delete profile, keep its folder", leaves its folder on disk, listed under "Kept
folders" in the same part of Settings.

When a profile uses one of two Workshop copies of a mod, RimOxide places that copy in the
game's Mods folder, in a folder named by the Workshop item's number. Pinned versions and
mods downloaded through SteamCMD are put in Mods too. Every folder RimOxide put in Mods holds
a small file named .rimoxide-owned.json. Settings, Protection lists the copies it placed.

### Removing RimOxide

On Mac, quit RimOxide and move the app to the Trash. This leaves the data folder in place.
On Windows, delete the folder that holds rimoxide.exe.

Before you remove your data, keep what you want from it. A profile's own saves are in its
folder: in Settings, Game & folders, press "Open folder" beside the profile and copy that
folder somewhere else. Then close RimOxide and delete %LOCALAPPDATA%\RimOxide.
This cannot be undone: it permanently removes your checkpoints, profiles, settings, the
copies of saves made before launches, the Workshop sign-in and, for every profile whose own
folder is in there, that profile's RimWorld settings and saves.

RimOxide does not touch the saves and ModsConfig.xml in RimWorld's own folder when you
remove it. Copies of mods it placed in the game's Mods folder stay there: they are ordinary
mod folders (each holds .rimoxide-owned.json) and may be deleted by hand if you no longer
want them. A RimOxideData folder, if there is one, also stays.

## Updating

### Mac updates

RimOxide checks GitHub for updates every two hours while running. It verifies the update
signature and asks before installing. Save your changes before restarting. Use **Settings > About**
to check now or turn automatic checks off.

If you have an earlier test build, quit it and install the Universal ZIP once using the
[Mac instructions](#macos). To update manually, replace the app in Applications. Keep your data folder.

### Windows updates

RimOxide tells you when a newer version is out, and **View update** opens Settings, About. You can turn
version checks off in Settings, About, "Check for new versions".

To update by hand, close RimOxide, download the new zip from the Releases page, check its hash if you wish,
and unzip it into a new empty folder or replace rimoxide.exe and its licence files together. Your profiles,
checkpoints and settings stay in `%LOCALAPPDATA%\RimOxide`. Do not go back to an older version after opening a
newer one.

If an in-app update is ever interrupted and rimoxide.exe is missing from its folder, open that folder's
`.rimoxide-update` subfolder and run `Recover RimOxide.exe` to check or restore the previous copy when it is
safe to do so. If that recovery file is missing or asks for a manual repair, leave the folder as it is,
download the newest compatible zip from the Releases page, check its hash, and unzip it into a new empty
folder. Never delete `%LOCALAPPDATA%\RimOxide` or your profiles to fix a program update.

## Privacy

RimOxide has no accounts, no telemetry and no crash upload. It contacts only these:

- Valve's Steam services: Workshop details by item number (Steam's web API), the Workshop
  pages you open in the Workshop tab (Steam's community, store and sign-in sites), Steam's
  image servers, and Valve's download server if you choose SteamCMD. Workshop downloads and
  subscriptions go through your own Steam client.
- GitHub: the community sort rules and the Workshop database, updates of the Filter Plus
  extension, the check for a new RimOxide version, and, when you ask RimOxide to download an
  update, that release's files. Every two hours RimOxide asks GitHub for the newest version
  number. GitHub sees your IP address, the time and the name "RimOxide".
  Nothing else is sent. You can switch it off in Settings, About, "Check for new versions".
- The Workshop tab's extra details come from a small service run by RimOxide's author. It
  receives the Workshop item numbers on the page and, like any website, your IP address.
  It keeps no account and no mod list.
- Pictures in mod descriptions. When you look at a mod, RimOxide shows the pictures in its
  description. By default ("Steam images only") it loads only pictures kept on Steam's own
  image servers. Pictures kept anywhere else load only if you choose "All images"; "No
  images" loads none. You change this with the gear beside the description, or in Settings,
  Appearance, "Images in descriptions". Whoever hosts a picture sees your IP address, as when
  you open the mod's Workshop page. The request carries the picture's address and an
  ordinary-browser identification, nothing else: no cookie, nothing that names you. Loaded
  pictures are kept in the cache folder inside RimOxide's data folder.
- On Windows, the Workshop tab uses Microsoft Edge WebView2, which includes Microsoft Defender
  SmartScreen and sends information to Microsoft as described in Microsoft's Privacy
  Statement (https://aka.ms/privacy).

RimOxide never sends your mod list, profiles, saves, logs or file paths.

## Known issues

- Windows may warn you the first time, and with Smart App Control on, RimOxide will not run.
- Checkpoints are optional backups. The first one of a big setup is slow; later ones are quick.
  Starting RimOxide is not affected.
- Some newer features, such as playing from a restored profile, are still being proven.

The full list is in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Report a problem

Report problems on the [Issues page](https://github.com/dcave14/RimOxide-releases/issues/new/choose) with the bug form.
Attach the log files. In RimOxide open Settings, About, and press "Open logs folder".
session.log is always there: a few lines per session (start, the game found or not, messages shown,
finished downloads, saves, launches and exit), with counts but never your mod list.
The other logs appear only when something went wrong: panic-*.log after a crash, stalls.log after
a slow moment, downloads.log after a failed download.
Check the files before posting them. They can include your username and mod names.
Never share the workshop-browser folder: it holds your Steam sign-in.

For a security problem, read [SECURITY.md](SECURITY.md) first and do not post the details in public.

## Steam

Workshop actions (subscribe, unsubscribe and download) go through the Steam program on your computer and the
Steam library that came with your game. Valve has not approved or reviewed RimOxide.
Every Steam action starts with your click.

## Licence

RimOxide is free to download, use and pass on unchanged.
You may not change it, take it apart or reuse parts of it.
The full terms are in [LICENSE.txt](LICENSE.txt), here and inside the zip.
RimOxide's source code is not published.
The parts made by others keep their own licences: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) here
and THIRD-PARTY-LICENSES.txt in the Windows ZIP. On Mac, see the notices and Sparkle licence in the app's `Contents/Resources` folder.

Sharing is allowed. A link to this page is kinder than a re-upload, because people then get the newest version.

## Not official

RimOxide is a free community tool. It is not official and is not endorsed by Ludeon Studios Inc.
Portions of the materials used to create this content/mod are trademarks and/or copyrighted works of Ludeon Studios Inc.
All rights reserved by Ludeon.
This content/mod is not official and is not endorsed by Ludeon.
RimWorld is a trademark of Ludeon Studios Inc.

RimOxide is not affiliated with, endorsed by, or sponsored by Valve Corporation.
Steam and the Steam logo are trademarks and/or registered trademarks of Valve Corporation in the U.S. and/or other countries.
