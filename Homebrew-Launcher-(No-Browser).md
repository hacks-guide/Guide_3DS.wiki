The Homebrew Launcher has many different entrypoints, or methods of launching. The most common is browserhax, which launches the Homebrew Launcher using nothing more than the included browser. This can then be used to install menuhax, which lets you hold a button while the console is booting up to launch the Homebrew Launcher before the rest of the system starts.

**11.0.0 - 11.1.0**: You MUST have [downgraded your firmware](Firmware-Downgrade) already.

#### What you need

+ The Homebrew [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)

#### Instructions

1. Copy _the contents of_ the `starter` folder in `starter.zip` to the root of your SD card, then put the SD card back into your 3DS
2. Use one of the following alternate entrypoints to get into the homebrew launcher:
    + [smashbroshax](https://gbatemp.net/threads/397194/)
        + **Requires**: *Super Smash Bros*
            + **Editions**: Cart, eShop
            + **Devices**: New 3DS
            + **Regions**: EUR, JPN, USA
            + **Game Versions**: <1.1.3
                + Carts with "amiibo" on the cover are preinstalled with v1.1.4
        + **System Versions**: 9.0.0-X up to and including 11.1.0-X
    + [supermysterychunkhax](https://smd.salthax.org/)
        + **Requires**: *Pokemon Super Mystery Dungeon*
            + **Editions**: Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: EUR, JPN, USA
            + **Game Versions**: All
        + **Requires**: Another 3DS which already has the Homebrew Launcher
        + **System Versions**: 9.9.0-X (USA/JPN) / 10.2.0-X (EUR) up to and including 11.0.0-X
    + [freakyhax](http://plutooo.github.io/freakyhax/)
        + **Requires**: *Freakyforms Deluxe*
            + **Editions**: eShop, Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: EUR, JPN, USA
            + **Game Versions**: All
        + **System Versions**: 9.0.0-X up to and including 11.0.0-X
    + [basehaxx](http://mrnbayoh.github.io/basehaxx/)
        + **Requires**: *Pokemon Omega Ruby/Alpha Sapphire*
            + **Editions**: Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: USA
            + **Game Versions**: 1.0, 1.4
        + **Requires**: Another 3DS which already has the Homebrew Launcher
        + **System Versions**: 9.0.0-X up to and including 11.0.0-X
    + [BASICSploit](https://mrnbayoh.github.io/basicsploit/)
        + **Requires**: *SmileBASIC*
            + **Editions**: eShop
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: USA
            + **Game Versions**: 3.2.1
        + **System Versions**: 9.0.0-X up to and including 11.0.0-X
    + [smilehax](https://plutooo.github.io/smilehax/)
        + **Requires**: *SmileBASIC*
            + **Editions**: eShop
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: JPN, USA
            + **Game Versions**: 3.3.1
        + **System Versions**: 9.0.0-X up to and including 11.0.0-X
    + [stickerhax](https://github.com/yellows8/stickerhax)
        + **Requires**: *Paper Mario: Sticker Star*    
            + **Editions**: eShop, Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: EUR, JPN, KOR, USA
            + **Game Versions**: All
        + **Requires**: Another 3DS which already has the Homebrew Launcher
        + **System Versions**: 9.0.0-X up to and including 11.1.0-X
    + [Ninjhax 2](http://smealum.github.io/ninjhax2/)
        + **Requires**: *Cubic Ninja*
            + **Editions**: eShop, Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: EUR, JPN, USA
            + **Game Versions**: All
        + **System Versions**: 9.0.0-X up to and including 10.7.0-X
    + [oot3dhax](https://github.com/yellows8/oot3dhax)
        + **Requires**: *Ocarina of Time 3D*
            + **Editions**: Cart
            + **Devices**: New 3DS, Old 3DS, 2DS
            + **Regions**: EUR, JPN, USA
            + **Game Versions**: All
        + **Requires**: Either a powersaves or another 3DS which already has the Homebrew Launcher
        + **System Versions**: 9.0.0-X up to and including 11.1.0-X

### All versions above 9.2.0 should continue to [9.2.0 Downgrade](9.2.0-Downgrade).

___

### If you are between 9.0.0 and 9.2.0, do the following:

#### What you need

* The Homebrew Launcher and an entrypoint (such as menuhax)
* The latest release of [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/latest)

#### Instructions

1. Create a folder named `files9` on the root of your SD card if it does not already exist
3. Copy the `Decrypt9WIP` folder from the Decrypt9WIP zip to `/3ds/` on your SD card
6. Reinsert your SD card into your 3DS
1. Check the system settings, you should be on 9.2.0
2. Launch the Homebrew Launcher using the entrypoint of your choice (such as menuhax)
3. Open Decrypt9WIP **(This can sometimes take a few tries)**
    + If you cannot launch Decrypt9WIP after many tries, you most likely have a partial downgrade and should redo Section II

You can now continue to [Part 2 - 2.1.0 ctrtransfer](Part-2-(2.1.0-ctrtransfer)).
