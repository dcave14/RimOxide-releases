# UI preview checks

These files are test builds. Use [the release page](https://github.com/dcave14/RimOxide-releases/releases) for regular downloads.

The Windows and Linux workflow verifies each archive and its executable by SHA-256. It tests the Steam helper with invalid input before launching the UI in a clean runner session. Windows checks window responsiveness and orderly exit. Ubuntu checks rendered pixels before opening the command palette, while it is open and after it closes.

The Windows archive contains the unsigned portable preview. The Linux archive contains the stripped executable from the test AppImage and the applicable licenses. Use it only for UI checks. Its Workshop browser and updater require the full AppImage.

To review a run, open **Actions**, select the preview workflow, and match its branch and commit to this test build. These checks do not install RimWorld or require a Steam account.
