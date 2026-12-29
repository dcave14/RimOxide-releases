# Changelog

The newest version is at the top.

## 0.9.8

2026-12-29

- **Safer modlists, duplicate copies, and capitalization repair.** RimOxide now
  detects mixed-case or space-padded entries in `ModsConfig.xml` that can stop
  RimWorld from activating mods or DLCs, holds launch until repaired, and offers
  one-click lossless repair with an automatic backup. Duplicate active entries
  and missing chosen copies now resolve cleanly without guessing or jumping to a
  rival copy, and switching between profiles with the same settled copy keeps
  duplicate warnings quiet.
- **Hardened checkpoints, restored profiles, and game-settings writes.**
  Interrupted checkpoint deletions re-check pins and active restored profiles
  before continuing, restored-profile teardown checks nested saves and scenarios
  recursively by content hash, and game-settings writes drain cleanly on close,
  respect pinned auto-config files, and isolate recovery journals per config
  folder.
- **Windows updater and data-safety hardening.** Added a durable data-access
  guard and safer cold-recovery path for interrupted Windows updates, preserved
  files written by newer RimOxide versions instead of overwriting them, and
  resolved Windows data directories cleanly across NTFS junctions.
- **More reliable Workshop downloads, unsubscribes, and imports.** Fixed
  same-version redownloads, large unsubscribe batches, pending-removal update
  filtering, incomplete Steam manifests, and interrupted swap recovery. Damaged
  import recovery journals no longer block startup and can be reviewed or set
  aside safely while keeping your modlist usable.
- **Sharper UI, layout, and scale performance.** Refreshed icons, Problems dock
  alignment, `Player.log` and Backups layouts, and danger styling on destructive
  confirmations. Added clearer disabled-button tooltips across modals and
  settings, fixed `Problems` Fix menus, command-palette typing + Enter races,
  and aborted split/column drags, and eliminated steady-frame disk I/O and
  large-library bottlenecks across thousands of mods.

## 0.9.7

2026-12-25

- **Cleaner left sidebar and aligned hover tooltips.** Grouped the sidebar into
  three balanced sections (**Rules / Saves / Backups**, **Update log /
  Player.log / Launch history**, and **Import / Guided bisect / Commands**) with
  **Reload**, **Theme**, and **Settings** pinned at the bottom. Fixed the
  Profile tooltip overlapping the sidebar edge, matched Profile hover styling to
  the rest of the sidebar, and lowered the expanded height thresholds so
  1280×800 at 125% keeps full rows instead of collapsing to the compact menu.
- **Vertically resizable `Player.log` sections.** Drag the horizontal dividers
  between the log entry list and the details pane — and between matched mod
  candidates and the raw log excerpt — to size each section freely, with
  double-click to reset and proportions preserved across window resizes.
- **Leftover folder cleanup moved to Settings.** **Remove leftover folders** now
  lives in **Settings → Game & folders** right beneath your Workshop folder,
  while keeping `LEFTOVER` tags in the Inactive list, the Details **Remove all**
  button, and the Commands palette action.
- **Guided Bisect closes on Escape or outside click.** Clicking outside the
  Guided Bisect dialog or pressing Escape now hides it just like every other
  modal, keeping any active bisect recovery record intact.

## 0.9.6

2026-12-25

- **Cancel a stalled launch right away.** You can now cancel while RimOxide is
  waiting for Steam, backing up saves, or placing copies instead of waiting out
  the 120-second timeout, and retry immediately afterward.
- **Much faster copy placement.** Placing Workshop copies for a profile now
  reads Steam's manifest once per library instead of once per mod, and shows
  live progress with clearer wording.
- **No more stuck Update badge or false Unavailable tags.** RimOxide no longer
  marks unlisted or private Workshop items as permanently removed, heals stale
  status from earlier versions on upgrade, and keeps the Update badge aligned
  with what **Update all** will actually update.
- **Catch inactive collection mods before launch.** When a profile follows a
  Workshop collection and an installed mod from that collection is turned off,
  RimOxide now asks before launching so you can activate it, keep it off, or
  launch anyway.
- **Back up, restore, reset and apply game settings.** Open **Backups → Game
  settings** to back up your `Config` files, restore earlier snapshots, reset
  mod settings cleanly, or apply a modpack's settings from a preset mod, folder,
  or ZIP without touching `ModsConfig.xml`. You can also seed a new profile
  folder with modpack settings when turning on own settings.
- **See every managed copy in Settings.** Settings → Protection now shows
  placed, pinned, SteamCMD, and kept copies with which profiles use them, lets
  you reset forgotten choices for mods no longer in a list, and protects copies
  that are still in use.
- **Smoother saving after closing RimWorld.** Saving while RimWorld is running
  clears its warning automatically once the game closes, and choosing **Keep
  mine** on an outside change lets you save without an extra prompt.
- **Tools in the left sidebar and cleaner dialogs.** Import, Player.log, Guided
  Bisect, Launch history, Commands, and Remove leftover folders now live
  directly in the left sidebar (and collapse gracefully on shorter windows).
  The **Player.log** window no longer clips the bottom excerpt, the import
  dialog scrollbar stays steady while scrolling, and open dialogs dim and lock
  the custom title bar controls behind them.
- **Linux Workshop setup help.** When the Workshop browser cannot start on
  Linux, RimOxide now checks for missing WebKitGTK packages or Ubuntu AppArmor
  restrictions and shows a copyable setup command for Ubuntu, Debian, Fedora,
  or Arch.

## 0.9.5

2026-12-25

- **Everything is faster.** Scanning mods, reading what they need, sorting and
  live checks take less time on big lists. Group View, the Size and Date
  columns and scrolling are smoother. Restoring a checkpoint is quicker, and
  background checks no longer hold up the window.
- **Find the broken mod with less guessing.** Guided Bisect can now track down
  problems that need two or more mods together, and has a fast mode for a
  single culprit. You can step back, skip a split, and pin suspects or limit
  the search to them.
- **See what each bisect trial found.** RimOxide notices when a crash resets
  your mod list, reads the game log and exit code, and watches for the error
  you care about. Look at any trial, then act on the final report.
- **Clearer game log reports.** Diagnostics name the mod and version behind a
  file, show warnings, and can read the log from the previous game session.
- **Fix problems in bulk.** The Problems list can fix several entries at once,
  and mod details show what each mod is **Required by**.
- **Look back at past launches.** Launch History now lets you browse earlier
  launches, not only the last one.
- **Do more with groups, search and rules.** Change whole groups at once. Search
  for exact phrases in quotes, or use `supports:` and `has:rules`. Add comments
  to your own rules and search them.
- **Get a save back safely.** Restore a save from Launch Save Backups without
  overwriting the one you have.
- **Windows fixes.** In-app updates are more reliable.
- **Linux fixes.** Closed games no longer leave processes behind, mods whose
  file names differ only in capital letters load correctly, and the built-in
  Workshop browser is steadier.
- **Better Mac support.** RimOxide now works with the Steam app on Mac for
  Workshop subscriptions and downloads, and follows Mac folders and the Trash.

## 0.9.4

2026-12-24

- **Find commands faster.** Press **Ctrl+K** on Windows or Linux to search
  commands. The toolbar and keyboard focus are easier to follow.
- **Work with large mod lists.** Scrolling and editing stay responsive with
  thousands of mods. RimOxide now recognizes a Workshop folder that links to
  a directory with a different name.
- **Use smaller windows.** Profile, import, export and update controls stay
  within reach. Confirmation dialogs close when the action no longer applies.
- **Launch on Mac and Linux.** After a direct launch, Steam can now show that
  RimWorld has exited while RimOxide stays open. Save listings also stay
  available while the game rotates autosaves.

## 0.9.3

2026-12-20

- **Add a Workshop collection to an existing profile.** Open the profile menu
  and choose **Import → Add collection**. Preview what’s new before adding it
  to the end of your list. Existing mods keep their order and copy choices.
- **Remember extra collections.** Leave **Remember for this profile** checked
  and save your list. Open **Added collections** on the active profile and
  choose **Review** to check for changes whenever you like. Forgetting a
  collection leaves its mods in your list. For a one-time import, uncheck the box.
- **Change optional packs later.** Open **Linked collections** on a profile
  created from a collection to change which packs it follows. You can review
  which mods to deactivate. Shared mods stay active.
- The **Import** and **Restored profiles** submenus now sit flush against the
  profile menu.
- **Linux beta.** RimOxide 0.9.3 is now available as an AppImage for 64-bit Linux PCs. See the
  [Linux instructions](README.md#linux) and [known issues](KNOWN-ISSUES.md#linux).

## 0.9.2

2026-12-19

- **Follow the Workshop copy chosen by a collection.** When a collection replaces a
  mod with a different Workshop item that has the same package ID, RimOxide now
  updates automatic copy choices after the collection update is saved. Profiles
  already updated in 0.9.1 get the same correction when opened. You don’t need to
  reimport the collection or unsubscribe from the old item.
- **Keep control of duplicates.** RimOxide only switches when it can identify one
  matching installed item. It respects manual choices and pins. Custom profiles
  still ask you to choose between unresolved duplicates.

## 0.9.1

2026-12-19

- **Fix collection updates when Workshop items are swapped for forks:** Updating a
  profile from a Workshop collection now keeps a mod in its existing load-order slot
  when the collection swaps an older Workshop item for another copy or fork with the
  same package ID, and saves the updated collection record cleanly on **Save** instead
  of showing the same collection-changed banner again.
- **Instant Check now and faster automatic update checks:** Added a **Check now**
  button in **Settings > About** to check for new RimOxide versions immediately, and
  shortened the automatic check interval from once a day to every two hours (including
  while RimOxide stays open).

## 0.9.0-beta.12

2026-12-19

- **Shorter Profiles menu with per-profile submenus:** Each profile row now has a
  right-edge `›` menu for its own actions (**Own settings and saves**, **Check
  collection for changes**, **Rename…**, **Duplicate**, **Duplicate and use**, and
  **Delete…**), which work on both active and inactive profiles without switching
  first. **Check collection for changes** is clickable on profiles made from a
  collection and disabled with **No collection** otherwise. Hovering a profile keeps
  its row a single line instead of expanding with a mod diff, profiles with their own
  folder show an inline **Own** badge, and scrolled profile lists snap to whole rows.
- **Move an existing profile's folder:** Added **Move folder** in **Own settings and
  saves** and in **Settings > Game & folders**. Same-drive moves happen in place;
  cross-drive moves copy and verify every file and save first, switch the profile
  over, and send the old copy to the Windows Recycle Bin instead of deleting it.
- **Per-profile folder location and clearer copy preview:** Redesigned **Own settings
  and saves** into a compact two-column dialog. Picking a **Folder location** when
  turning own settings on now applies to just that profile without changing your
  global default. **What gets copied** shows the exact source path, top-level folders
  and loose files with a live total file count, while **Not copied** explains that
  installed mods and Workshop folders stay shared alongside excluded saves, caches,
  and logs.

## 0.9.0-beta.11

2026-12-18

- **In-app RimOxide updater:** Starting from this version, RimOxide can download,
  verify and install future signed RimOxide updates directly from **Settings > About**
  (**Update RimOxide**, then **Restart and update** when you are ready). Updates verify
  both a signed release approval and the Windows publisher signature, check the new
  version before opening your data, and can roll back a failed startup test.
  If an interruption leaves `rimoxide.exe` missing, run `Recover RimOxide.exe`
  inside `.rimoxide-update` for recovery options. The manual download remains
  available for installations that do not meet the in-app update checks.
- **Source column and sorting:** Added an optional **Source** column in the active and
  inactive mod lists (switched from the Columns menu). It marks base game and DLC
  content, local Mods folders and Steam Workshop items, highlights which copy a row
  uses when both are installed, and sorts by source with three clicks.
- **Clearer icons:** Sharper mod source artwork and a dedicated **Save** toolbar icon
  across standard and fractional display scales.
- **Workshop Filter Plus 1.5.5:** Updated the bundled Workshop Filter Plus extension
  to version 1.5.5.

## 0.9.0-beta.10

2026-12-17

- **Mod source icons** are larger and clearer at normal and fractional display
  scales. A folder marks local mods and the Steam logo marks Workshop mods.
  If both copies are installed, the highlighted icon shows which copy the
  row represents.

## 0.9.0-beta.9

2026-12-17

- **Custom themes** now let you choose the text and icon colors for the current
  sidebar page and for accent buttons. Automatic colors keep labels readable on
  bright backgrounds. The color fields also have more space before **Make automatic**.
- **Mod source icons** show a folder for local mods and a storefront for Workshop
  mods. When both copies are installed, the highlighted icon identifies the copy
  on that row. Hover over the row for details.
- **Workshop links** can open in Steam or your default browser. Right-click a mod
  and choose **Open Workshop in Steam** or **Open Workshop in browser**.
  **Open Workshop page** still opens inside RimOxide.

## 0.9.0-beta.8

2026-12-17

- **Workshop browser readability, depth and polish:** Workshop browse, mod, collection,
  discussion, changelog and extension pages now follow every theme in both light and dark
  shades, with clearer surface stepping, subtle background texture grain, crisp category and
  DLC `+` and `-` filter buttons, clean sidebar spacing and a flush Filter Plus settings
  dropdown.
- **Faster Workshop browsing:** Replaced heavy stylesheet selectors and live SVG filters with
  pre-baked texture tiles, in-place style updates and off-screen list skipping, greatly
  reducing style recalculations and scroll hitches on large collections.
- **Leftover Workshop folders:** Workshop folders Steam no longer lists (such as leftover
  texture files with no `About.xml`) now carry a **LEFTOVER** tag with an explanation on
  hover, hold **Unsubscribe** instead of sending a false unsubscribe, recycle cleanly on
  **Delete mod**, and can be cleared together with one confirmation showing the count,
  folders and total size (moved to the Recycle Bin).
- **Collection checks and updates:** **Check collection for changes** now checks the profile
  currently in use instead of the last hovered profile, **Update profile** starts downloading
  any mods it adds, and **Save** keeps the collection link on the profile.
- **Dark warm accent ink:** Dark themes with warm accents (such as Dockyard Dark) keep light
  text on accent controls instead of flipping to dark ink.

## 0.9.0-beta.7

2026-12-17

- New: **Copy display settings from shared settings** in Own settings and saves. For a profile
  with its own folder it brings your usual display mode, resolution, window position and UI
  scale into that profile. You see each value before and after, nothing else in the file
  changes, and the earlier file is kept as a backup. Key bindings, mod settings and saves stay
  as they are.
- Settings > Launch now says how a profile with its own settings folder really starts. RimOxide
  always starts the game exe itself for such a profile, on its own folder, and passes Steam's
  launch options along. Before, the page said the game would start through Steam.
- For such a profile, **Start the game exe directly** is shown but held, with the reason: the
  switch applies to profiles on the shared settings.
- Extra arguments says what such a profile gets, and that `-savedatafolder` and `-mod` are
  refused there.
- Two launch messages no longer tell you to turn on **Start the game exe directly** for a
  profile with its own folder, where the switch does nothing.
- Own settings and saves: **Start with game defaults** now says that mod settings and the
  game's display mode, resolution and key bindings start fresh in that profile.

## 0.9.0-beta.6

2026-12-12

- SteamCMD setup can now accept an updated download from Valve. If the files differ from the
  known copy, RimOxide checks the Windows signature on the program before installing it.
- Steam download progress stays within the reported total and no longer moves backwards when
  Steam sends an older progress update. Completed items show their full size.
- The Workshop cache loads in the background so you can keep using the mod list while it loads.
- On narrower windows, the toolbar keeps the **Sort** and **Sort and play** labels whenever
  they fit. **Sort** previews the order. **Sort and play** saves it and starts the game.
- RimOxide now distinguishes a missing About.xml from a file it could not read, even when
  Windows reports errors in another language.
- RimOxide warns you if settings.toml is larger than 1 MB and leaves the file in place.

## 0.9.0-beta.5

Built on 2026-12-08. The first signed build. Nearly all of it is one piece of work: colours. The
whole window was gone over for colour, contrast and depth, and you can now pick how it looks.

- New: twenty-four ready-made colour sets, each in a dark and a light shade, in
  Settings > Appearance. The set in use carries a moon and a sun to switch between the two.
- New: Match Windows takes the dark or light shade from your Windows setting, over whichever set
  you picked.
- New: make your own colour set from seven colours, down to the colour of the selected mod, the
  sidebar's current page and the profile box.
- The sidebar has a Theme menu, so you can switch without opening Settings.
- Panels, lists, menus and windows sit on clear tone steps. In the dark looks a menu, window or
  dialog no longer reads as one slab with the page behind it, and a dialog dims the page.
- The selected row, a hovered row and the problem colours stand apart in every set.
- Text, scroll handles and the counts on the top bar are easier to read, and the light look's
  secondary text is darker.
- A mod's error or caution word reads as a small stamp on its row, so a long list is calmer.
- Mod descriptions draw headings, bold, links and bullets, and keep the line breaks the author
  wrote.
- Details shows less until you ask for more: the mod's name on a plate, a fixed picture box, and an
  UPDATE badge when a newer copy is waiting.
- A requirement RimWorld does not check for itself says NOT CHECKED instead of reading as a problem.
- The Workshop tab follows your colours, and a mod's page there reads in every shade.
- New: Instant tooltips in Settings > Appearance. The top bar's icon buttons show their tooltip at
  once instead of waiting.
- Settings groups each page's rows under headings.
- A status message stays up long enough to read.
- Dragging a mod no longer starts from a click you meant as a scroll, and small controls take a
  bigger click area.
- At 150% Windows scaling the top bar keeps the number of inactive mods, and the buttons under
  Details are no longer cut short.
- The Saves window opens at its full height and ends on a whole row.
- The Backups table has room for its words, and four-digit counts fit.
- After you switch profile, the hover says the list is not saved to the game yet.
- Before an update, a mod you downloaded without Steam now reports the version it really has.

Good to know:

- Do not go back to an older beta after using a newer one.
- This build is code-signed, but the signature is new: Windows may still warn about it the first
  time.
- It has been tried on two PCs only.

## 0.9.0-beta.4

Built on 2026-11-22.

- Fixed: in 0.9.0-beta.2 and 0.9.0-beta.3 the mod list stayed empty at start until you pressed
  Reload. Your mods and lists were never touched; the first load was simply not started.
- While RimOxide reads your mods at start, the window now says it is loading. It no longer says
  that no mods are installed.
- The taskbar and title-bar icon follow the theme, and rimoxide.exe has its icon in File Explorer.
- Details shows a mod's own version; the game versions it supports are under "For game".
- A copy of the game that no store knows is found from the game's own log, once the game has been
  started at least once.
- Opening Rules in Details scrolls the rules into view.

Good to know:

- Do not go back to an older beta after using a newer one.
- This beta is not code-signed and has been tried on two PCs only.

## 0.9.0-beta.3

Built on 2026-11-22. Small fixes from a test run on a second PC.

- After a sort that puts the list back in its saved order, the status no longer asks you to save.
- In the sort proposal, a long reason for a move is shown in full on more lines, not cut off.
- The Search field has a name for screen readers.

Good to know:

- Do not go back to an older beta after using a newer one.
- This beta is not code-signed and has been tried on two PCs only.

## 0.9.0-beta.2

Built on 2026-11-22. It fixes what the first try on a second PC found.

- After a download without Steam (through SteamCMD), RimOxide now confirms what was installed.
  Before, that check answered "unreadable" for every mod.
- The library-guard folder in RimOxide's data folder no longer grows with every download run.
- New: logs\session.log. It notes the start, the game that was found, the notices shown, download
  runs, saves and launches, so a problem report always has a log to attach. It holds no mod list.

Good to know:

- Do not go back to an older beta after using a newer one.
- This beta is not code-signed and has been tried on two PCs only.

## 0.9.0-beta.1

The first public beta, built on 2026-11-21.

- Finds RimWorld, your Steam libraries and your Workshop mods by itself. You can choose each folder in Settings.
- Shows your active and inactive mods and sorts them, with a reason for every move.
- Lists problems such as missing dependencies or a wrong order, with a fix where there is one.
- Writes the game's mod list only when you press Save, and backs it up first.
- Keeps named profiles. A profile can have its own RimWorld settings and saves.
- Checks Workshop mods for updates and downloads them through Steam, or through SteamCMD without Steam.
- Keeps checkpoints of your whole setup, so you can go back to one that worked.
- Brings your mod lists, rules and colours over from the mod manager you used before.
- Starts the game, and backs up your newest save before it does.

Good to know:

- The first start after an update reads all your mods again, once. That start takes a little longer.
- Do not go back to an older beta after using a newer one.
- This beta is not code-signed and has not yet been tried on a clean PC.
