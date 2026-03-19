# UNREAL

## How to install source game

- Download the game asset installer https://github.com/OldUnreal/FullGameInstallers/releases/download/macos-installers-1/OldUnreal-UT2004Installer-macOS.zip
- Run the installer, you may need to open it twice if it does not succeed on the first run.
- Finally unzip the `mods.zip` and run the install script to automatically install mods.

### On first launch (Important)
- Head to settings and set everything under `graphics` to `Maximum/High`
- Set your screen resolution appropriately
- Change your player name to whatever you like
- Choose your character skin (this is how other people should see you in game)

---

## Mod Installation (For Clients)

If you wish to play on the server with all the custom characters, weapons, and maps, you need to install the provided mod assets. 

1. Ensure you have the `mods.zip` and `install.sh` files downloaded into the same directory.
2. Open a terminal, navigate to that directory, and run:
   ```bash
   bash install.sh
   ```
3. The script will automatically safely extract and merge the assets into `~/Library/Application Support/UT2004`. 
4. No `.ini` changes are required on your end! The server will communicate all required package loading for you.

---

## Mod Content Summary

The following is a brief overview of the custom content installed for this server:

### Custom Characters
- Super Mario Series (Mario, Luigi, Yoshi, Princesses, Bowser)
- Futurama Cast (Fry, Bender, Leela, Professor Farnsworth, Zapp Brannigan)
- Simpsons Characters (Homer Simpson, Mr. Burns)
- Dragon Ball Z Characters
- Halo Master Chief & Cortana
- Superheroes (Iron Man, Batman, Spawn)
- Sci-Fi Icons (Terminator, Predator, Aliens, Robocop, Agent Smith, Neo)
- Assorted Cartoons & Anime (Sailor Moon, Scooby Doo Gang & Villains, Gumby, Rayman, Doraemon, Hatsune Miku)
- WWE (John Cena)
- Other assorted high-quality custom rigs and voice packs

### Weapons & Modes
- Ballistic Weapons Definitive Edition
- Annihilation Arsenal
- Arkon Weapons & Shields
- Jailbreak (Various maps and core game types)
- Battle Bikes
- Strangelove
- UT2004 RPG System

### Maps
- Comprehensive Custom BP and CBP Maps (Community Bonus Packs 1 & 2)
- UCMP Map Volumes
- Over 100+ new custom maps for Deathmatch, Capture The Flag, Onslaught, Bombing Run, Assault, and Vehicle CTF including standout maps like `AS-ChocolateFactory`, `AS-Area51`, `AS-WarOfTheWorlds`, and `ONS-Torlan-Night`.

---

## Running a Server

You can launch a server via `ucc` directly on your Mac.

**Example launch command:**
```bash
caffeinate -i ./ucc server "ONS-Torlan?game=Onslaught.ONSOnslaughtGame?Difficulty=4?lanplay=true"
```

### Game Mode Strings

When switching maps and game modes via `ucc server`, make sure you use the appropriate `?game=` class name for each mode, such as:

*   **Onslaught:** `?game=Onslaught.ONSOnslaughtGame`
*   **Deathmatch:** `?game=XGame.xDeathMatch`
*   **Team Deathmatch:** `?game=XGame.xTeamGame`
*   **Capture the Flag:** `?game=XGame.xCTFGame`
*   **Vehicle CTF:** `?game=XGame.xVehicleCTFGame`
*   **Assault:** `?game=UT2k4Assault.ASGameInfo`
*   **Bombing Run:** `?game=XGame.xBombingRun`
*   **Double Domination:** `?game=XGame.xDoubleDom`
*   **Jailbreak:** `?game=Jailbreak.Jailbreak`

**Example launching Jailbreak:**
```bash
caffeinate -i ./ucc server "JB-Torlan?game=Jailbreak.Jailbreak?Difficulty=4?lanplay=true"
