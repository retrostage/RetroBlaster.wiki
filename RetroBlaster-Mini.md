## Get to Know the Hardware

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/3814d284-4448-4d7e-a1df-fbf9ab5d2621)

**LED**: This is an activity indicator. There are 3 possible LED states when you plug in your RetroBlaster Mini (using a USB-C cable) to your PC.
- **LED blinks 3 times**: This means it is in normal running mode, and should be working normally.
- **LED blinks 6 times rapidly, then stays on**: Your RetroBlaster Mini is in "UPDATE MODE", and will need to have the firmware updated (see firmware update section).
- **LED stays off**: If the LED doesn't light up at all when you plug in your RetroBlaster, and your PC does not recognize a device was connected, there may be a problem with your USB-C cable.

**USB-C Port**: This is the main USB port. Use a USB-C cable to connect your RetroBlaster Mini to your PC.

**Micro-USB Port**: This is only found on the **Voltage Boost** model of the RetroBlaster Mini, and is only required for dumping N64 prototype and rare development cartridges that are usually in a oversize gray cartridge shell. If you are dumping one of those cartridges, you will need to supply your own Micro-USB cable and plug it into an extra USB port on your PC, and the other end into the RetroBlaster Mini. Otherwise, this port is left unplugged.

**Adapter Slot**: This is where you will insert the **Mini Adapters** when you want to interface with a game cartridge. Do not attempt to put game cartridges directly into the Adapter Slot - game cartridges must be inserted into a Mini Adapter!

## How To Set Up

1) Insert the small end of the included USB-C cable into your RetroBlaster Mini, and the other end into your PC.
2) Download the latest version of the RetroBlaster software from [the RetroStage store directly](https://retrostage.net/?product=retroblaster-mini-programmer-dumper), or from the [RetroBlaster GitHub page](https://github.com/retrostage/RetroBlaster) in the "Releases" section. **IMPORTANT - The RetroBlaster Mini will not work on any version below 2.2.0**
3) Unzip the RetroBlaster software to your PC and open the main "RetroBlaster**x.xx**.exe", where **x.xx** is the version number.
4) Insert your Mini Adapter as shown below:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/29b72f3f-8637-470d-acaf-ac70d469f4c6)

5) Now insert your game onto the Mini Adapter as shown below:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/a6f1feb2-ab66-47d7-8ed5-be5ccf4d623b)

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c60ad723-33f9-4a3a-bc29-d3ae97323221) **IMPORTANT - Each Mini Adapter is labeled with "Label Side" text - make sure your game is inserted with the label facing the correct side otherwise you may short circuit both the RetroBlaster Mini and your game.**

## Get To Know The Software

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f18d662b-fa43-4eed-8252-8f8526a11341)

1) **Toolbar Menu** 
- **File**: This menu has 3 options:
  - Force COM: This is for when you know which COM port your RetroBlaster Mini is using, and want to hard-set it.
  - Update Firmware: Used when you want to perform a Firmware Update to your RetroBlaster Mini.
  - Exit: Close software.
- **Help**: In here, you can click on "Online User Guide", which brings you directly to this RetroBlaster Wiki.
- **About**: In here, you can click on "Check Version", which will show you the current Firmware running on your RetroBlaster Mini. Note - your RetroBlaster Mini **must** be connected to your PC.
- **Website Link**: This is a direct link to the RetroStage online store.

2) **Console Selection Tabs**

There are several tabs here, one for each console that the RetroBlaster Mini supports. You click on the tab for the game cartridge you will be interfacing with, and then you will have a number of things that you can do with it - Dump the game data to a ROM file, back up your saved game data, or even write a new game using one of our Blaster cartridges. Each console tab will be covered in their own section below, in more detail.

3) **There are three things to note here:**
- **Status Window**: This is where all current status is displayed as you are using the RetroBlaster Mini. Any important messages or current activity is going to be displayed here.
- **Progress Bar**: This will show how far along any particular operation is. You will see it start to fill up with green as your current task is being worked on. Once the green bar is full, the operation will be completed.
- **"Don't play sound when finished" checkbox**: If this box is checked, the fanfare that normally plays when an operation was completed successfully will not play. If this has been checked, it will remain checked every time you start up the RetroBlaster software.

### NES/FC Adapter Tab

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/fb250de4-da78-4467-b6b4-73e5362546ce)

**Mapper Type**: This is where you select what type of NES/FC cartridge you are going to be interacting with. By will be set to "Auto Detect" by default, and is the recommended option when dumping most NES/Famicom games. Notable types:
- **NES Discrete Blaster Pro**: Use this option when writing games to our NES Discrete Blaster Pro cartridge.
- **NES MMC Blaster Lite**: Use this option when writing games to our NES MMC Blaster Lite cartridge.

#### NES Mappers

If your game isn't recognized by the "Auto Detect" option, you will need to specify the mapper that game uses. Head to the [NES Cart Database](https://nescartdb.com/), and type in the name of the game you're trying to dump in the search bar on the right side as shown below:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/af4797d5-5cce-4baf-949e-33fba9351b00)

Once you've typed in the name of your game, click the **Go** button. 

Now you'll see all variations of that game, usually one for each region (USA, EUROPE, etc). Select the region for your copy of the game, in our case it's a USA version.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f70d70a4-3a74-483f-b217-0665cc264d73)

You'll see a lot of information on this next screen, but we're only interested in a few things:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/31c9e870-b693-4262-8888-07c9ceb7abdd)

1) **Mapper/PCB type**: For this game, PCB Class is listed as "NES-TLROM". That may not sound like anything, but NES games have different PCB classes. "TxROM", where x can be "S", "L", "K", etc, means MMC3. To verify that, you can see the "iNES Mapper" number is 4 which is the mapper number assigned to MMC3. To further verify, the "Hardware" listed is MMC3B - so it's definitely using the MMC3 mapper. 

2) **PRG and CHR ROM sizes**: This data is needed in order to know how big the final NES ROM should be. The RetroBlaster will prompt for PRG and CHR sizes, and it's referring to the values shown here. In our example, PRG shows 256KB, CHR shows 128KB. So the values we'll enter when the RetroBlaster software prompts us is 256 for PRG, and 128 for CHR.

3) **Battery Saves**: The last thing we need is whether the game has a save feature or not. If "Battery Present" says "Yes", then the game has a save feature, and we'll need to let the RetroBlaster software know when it prompts us. In our example, this game does **NOT** use a battery, so we know it doesn't have a save feature.


![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **IMPORTANT** Mappers that use standard logic components like UNROM, CNROM, etc, will have the PCB Class named the same as the mapper:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f700a695-7bf3-4405-8647-e263061282f5)

In this example, we can see the PCB Class is listed as NES-UNROM - that means the mapper is UNROM. For this selection we'd select the "UxROM" mapper from our RetroBlaster **Mapper Type** list.

Lastly, next to "Mirroring" will be what type of mirroring the game uses. Games that use simple logic mappers need this information to know how to handle the CHR data when the game is playing. For Castlevania, we can see the Mirroring type is "Vertical". So we'll enter "V" in the RetroBlaster when it prompts for the mirroring type if we were manually dumping Castlevania.

Now that we know all the cartridge information, we can now dump the game properly!

#### Dumping NES/Famicom Games

In our example, we're going to be dumping "Mega Man 3".

Insert the NES/Famicom Mini adapter into your RetroBlaster Mini Adapter slot, then insert your game into a) the NES cartridge slot for NES games, or b) the Famicom cartridge slot for Famicom games.

Select "Auto Detect" from the Mapper Type menu, or select the mapper the game uses (see above for how to find the mapper), then click on "Dump Cart":

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/56f9ebe6-2fb7-4539-80e7-3712c75d34db)

- **Auto Detect**: A Window will pop up asking what you'd like to name your game file. Enter a name, then click "Save". If using Auto Detect, your game should be automatically recognized and the game will start dumping as soon as the "Dump Cart" button is clicked.
- **Manual mapper mode (using MMC3 for our example)**: A Window will pop up asking what you'd like to name your game file. When manually dumping based on mapper type, you will be prompted for some information now:
  - PRG File Size: Enter the "PRG" size we found earlier on the NES Cart Database. In our Mega Man 3 example, the number we enter here is 256.
  - CHR File Size: Enter the "CHR" size we found earlier on the NES Cart Database. In our Mega Man 3 example, the number we enter here is 128.
  - SRAM Saving: If our game uses battery saves, enter "Y" for yes. In our Mega Man 3 example, we'll be entering "N" as our game doesn't have battery saves.
Once finished, you should have a playable NES ROM file that you can play in your favorite emulator, flash cart, or NES Blaster cartridge.

#### Dumping/Writing NES/Famicom Save Data

Insert the NES/Famicom Mini adapter into your RetroBlaster Mini Adapter slot, then insert your game into a) the NES cartridge slot for NES games, or b) the Famicom cartridge slot for Famicom games.

Select "Auto Detect" from the Mapper Type menu, or select the mapper the game uses (see above for how to find the mapper), then click on "Dump SRAM" for backing up your save data, or "Write SRAM" for writing save data to your cartridge.
- Dumping SRAM: You will be prompted to name your save file. Give it a name, and click the Save button. The game's save data will be dumped to a file that you can use in an emulator, flash cart or Blaster cartridge.
- Writing SRAM: You will be prompted to select which save file you'd like to write. Make sure the file is meant for the game you're trying to write to, otherwise the save game data won't work.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **IMPORTANT** If you plan to use the save data with an emulator, make sure you've also dumped the game ROM from your cartridge. You will also need to make sure both the game and the save file have the same game name (ex - "The Legend of Zelda.nes" and "The Legend of Zelda.sav").

#### NES Blaster

This button is used exclusively by our NES Blaster products. When used with our NES Blasters, you can write NES ROM files and then play them on a real console.

"Auto Detect" does not work when writing games, so you will need to specify what NES Blaster you're writing to. There are several options:

- NES Discrete Blaster Pro
- NES MMC Blaster Lite
- NROM
- CNROM
- UxROM
- AxROM

Our NES Blasters are all labelled, so select the one that corresponds to your NES Blaster product.

After you've selected which mapper/board type, click on "Write ROM" then select the appropriate ROM file that corresponds to the mapper/board type. The file will write, and once the task is completed you can play your Blaster cartridge on any compatible NES console.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.
