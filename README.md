# Edgemont: Day Zero builds

Game builds for the Edgemont Launcher. This repo holds only finished builds (no source code).

## Play
1. Open **[Releases](../../releases)** and download the launcher from the newest `launcher-…` release:
   - Mac: `Edgemont_Launcher_macOS.zip`: unzip and move "Edgemont Launcher" to Applications. macOS blocks it the
     first time ("Apple could not verify…", click **Done**). Then open **System Settings > Privacy & Security**,
     scroll down to "Edgemont Launcher was blocked", click **Open Anyway** and confirm. Only needed once; game
     updates the launcher downloads open normally.
     (Terminal alternative: `xattr -dr com.apple.quarantine "/Applications/Edgemont Launcher.app"`)
   - Windows: `Edgemont_Launcher_Windows.zip`: unzip and run `Edgemont Launcher.exe` (SmartScreen: More info > Run anyway).
2. Press **INSTALL**, then **PLAY**. Every time you open the launcher it checks here and offers new builds.

Each game release has a macOS and a Windows zip; the release notes are the changelog shown in the launcher.
