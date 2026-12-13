# Decko Gekko

English · [Українською](README.uk.md)

> **Beta.** It's used every day on a real Deck, but parts of it haven't been tried on many setups yet. If something goes wrong, use **Help → Write to the developer**, or [open an issue](../../issues).

**Put Windows games and ROMs on your Steam Deck from your PC. Drag them onto the window, and they show up in Steam, with Proton and artwork.**

No USB sticks, no Desktop Mode, no "Add a Non-Steam Game". The PC and the Deck only need to be on the same home network.

![The games on the Deck, with their artwork](screenshots/games.png)

## What it does

- **Games.** Drop a game folder, an installer or an archive. Decko Gekko copies the game to the Deck, picks the `.exe` to run, adds it to Steam, turns on Proton and fetches artwork from SteamGridDB. Installers (Inno Setup, NSIS) are run quietly on the PC first and cleaned up after.
- **ROMs.** Drop ROMs or archives of them. Each file goes to its system's folder in EmuDeck or RetroDECK. With EmuDeck, Steam ROM Manager adds them to Steam with no window. RetroDECK gets covers, and with one tick its own Steam Sync puts the games into Steam. Have both? You see both, get a word before copying a game twice, and can move ROMs from one to the other in seconds. One Steam restart covers everything in the queue.
- **What's already there.** It lists every game and ROM on the Deck, however it got there: the size, which drive it's on, and whether it has artwork. Change a game's name, exe, launch options or Proton version, or remove it along with its Steam shortcut, artwork and shader cache.
- **How it'll run.** The ProtonDB rating and Steam Deck Verified status are shown before you copy.
- **Artwork.** Every SteamGridDB picture for the game, sorted by kind: cover, wide, background, logo and icon. The first picture of each kind is picked for you. Games with no artwork can all get it in one click.
- **BIOS.** It tells you which consoles are missing a BIOS and which file each one needs. Drop the BIOS, or an archive with it, and it's checked by its hash and saved under the name the emulator looks for.
- **Free up space.** It finds the Proton prefixes and shader caches left behind by removed games. Ones that hold saves stay unticked.
- **A queue.** Keep dropping things while a copy is running.
- **An SSH switch on the Deck.** An optional "SSH" entry in the Steam library turns SSH on and off from Game Mode. It switches off by itself after two hours.

<table>
  <tr>
    <td><img src="screenshots/new-game.png" alt="Adding a game: its name in Steam, the exe, free space and how it runs on the Deck"></td>
    <td><img src="screenshots/copying.png" alt="Copying a game, with more waiting in the queue"></td>
  </tr>
  <tr>
    <td><img src="screenshots/roms.png" alt="ROMs grouped by system, with a note about a missing BIOS"></td>
    <td><img src="screenshots/artwork.png" alt="Picking artwork from SteamGridDB"></td>
  </tr>
  <tr>
    <td><img src="screenshots/free-up-space.png" alt="Free up space: what removed games left behind"></td>
    <td></td>
  </tr>
</table>

## Install

1. Download `Decko-Gekko-Setup-….exe` from the [latest release](../../releases/latest) and run it. It installs for your user only and doesn't need admin rights.
   The installer isn't signed, so Windows may say "Windows protected your PC". Click **More info**, then **Run anyway**.
2. Turn on SSH on the Deck once. Go to Desktop Mode, open Konsole (Steam + X brings up the keyboard) and type:
   ```sh
   passwd                              # only if the Deck has no password yet
   sudo systemctl enable --now sshd
   ```
3. Open Decko Gekko. It finds the Deck on your network and asks for the Deck's password once. From then on it signs in with a key: **the password is never saved**.

For artwork, add a free [SteamGridDB API key](https://www.steamgriddb.com/profile/preferences/api) in the settings. ROMs need [EmuDeck](https://www.emudeck.com/) or [RetroDECK](https://retrodeck.net/) on the Deck.

## Updates

The app checks this repository, downloads new versions in the background and installs them when you close it. To update right away, click **Restart** when the bar at the bottom says a new version is ready. To check yourself, go to **Help → Check for updates**.

## Good to know

- Windows 10 or 11 on the PC, SteamOS on the Deck.
- What leaves your PC: the files you drop go to your Deck. To look up a game's rating and artwork, its name goes to ProtonDB, Steam and SteamGridDB. Updates come from this repository on GitHub. There are no analytics.
- **Help → Write to the developer** sends a message, and if you leave the box ticked, the versions and the app's recent activity log. You can read all of it before it goes. IP addresses and your PC and user names are taken out. It goes by email through Web3Forms.
- BIOS files and games aren't included or downloaded. Use your own.
- The interface is in English and Ukrainian (**Language** menu).

This repository holds releases only; the code lives separately.
