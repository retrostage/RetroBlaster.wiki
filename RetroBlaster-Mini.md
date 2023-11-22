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

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.**

### SNES/SFC Adapter Tab

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/1734c4be-80cf-445d-97d4-82b1c7cb3e0e)

- **Write ROM**: This allows writing SNES ROM files to our SNES Blaster products. Select your game ROM, and writing will begin. Please note that games that use [Enhancement Chips](https://en.wikipedia.org/wiki/List_of_Super_NES_enhancement_chips) are not supported by the SNES Blaster.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **^^We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.^^**

- **Dump ROM**: This will dump your SNES/SFC game data into a ROM file that you can use in your favorite emulator, flash cart, or SNES Blaster. If the "Manual Dump Size" box is checked, you will be asked to enter how many KB (kilobytes) of data you want to dump.

- **Write SRAM**: This will write save game data to any SNES/SFC game cartridge (including our SNES Blaster). 

- **Dump SRAM**: This will dump the save data from any SNES/SFC game (including our SNES Blaster), which you can then use with any emulator, flash cart, or SNES Blaster. You will need to make sure both the game and the save file have the same game name (ex - "Secret of Mana.sfc" and "Secret of Mana.srm").

### GameBoy/GBC Adapter Tab

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/04ab33a0-4582-471f-8a92-415d0caadc43)

- **Write ROM**: This allows writing GB/GBC ROM files to our GameBoy Blaster products. Select your game ROM, and writing will begin.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **^^We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.^^**

- **Dump ROM**: This will dump your GameBoy/GBC game data into a ROM file that you can use in your favorite emulator, flash cart, or GameBoy Blaster.

- **Write SRAM**: This will write save game data to any GameBoy/GBC game cartridge (including our GameBoy Blaster). 

- **Dump SRAM**: This will dump the save data from any GameBoy/GBC game (including our GameBoy Blaster), which you can then use with any emulator, flash cart, or GameBoy Blaster. You will need to make sure both the game and the save file have the same game name (ex - "Donkey Kong Land.gb" and "Donkey Kong Land.sav").

### GBA Adapter Tab

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/7b53dd3c-7aee-4fba-b1d6-728deb72e425)

- **Write ROM**: This allows writing GBA ROM files to our GBA Blaster products. Select your game ROM, and writing will begin. The RetroBlaster software automatically converts games that use EEPROM or Flash save types into compatible SRAM saves for the GBA Blaster.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **^^We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.^^**

- **Write Save**: Use this option when writing SRAM, EEPROM or Flash saves to a GBA Blaster **only**. For normal retail games, use the other Write buttons.

- **Dump ROM**: This will dump your GBA game data into a ROM file that you can use in your favorite emulator, flash cart, or GBA Blaster. Most games will have their file sizes detected automatically. If the game isn't recognized, or if the "Manual Dump Size" box is checked, you will be asked to enter how many MB (Megabytes) of data you want to dump. 

- **Dump SRAM**: This will dump the SRAM data from any GBA game (including our GBA Blaster). Note: You will select this option whenever dumping save game data from the GBA Blaster.

- **Dump EEPROM**: This will dump the EEPROM data from a GBA game. 

- **Dump Flash**: This will dump the Flash save data from a GBA game. 

**IMPORTANT** You will need to make sure both the game and the save file have the same name (ex - "Metroid Fusion.gba" and "Metroid Fusion.srm").

- **Write SRAM**: This will write SRAM save game data to any retail GBA game cartridge.

- **Write EEPROM**: This will write EEPROM save game data to any retail GBA game cartridge.

- **Write Flash**: This will write Flash save game data to any retail GBA game cartridge.

### N64 Adapter Tab

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/a798300e-062f-4804-96e8-f6b6da3ca37c)

- **Write ROM**: This allows writing N64 ROM files to our N64 Blaster products. Select your game ROM, and writing will begin. Please note that games that use FlashRAM for saving, or games that use a RTC (real-time clock) are **NOT** supported.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/c0eecae5-a649-4035-81ad-c1373bae5b6e) **^^We do not condone piracy, and recommend only using your own legally owned game data. Please use this feature responsibly.^^**

- **Dump ROM**: This will dump your N64 game data into a ROM file that you can use in your favorite emulator, flash cart, or N64 Blaster. Most games will have their file sizes detected automatically. If the game isn't recognized, or if the "Manual ROM Dump" box is checked, you will be asked to enter how many MB (Megabytes) of data you want to dump. 

- **Dump SRAM**: This will dump the SRAM data from any N64 game (including our N64 Blaster). If the game you have inserted doesn't use this save type, you will be prompted to use a different option, unless the "Manual Save Dump" checkbox is checked.

- **Dump EEPROM**: This will dump the EEPROM data from a N64 game (including our N64 Blaster).  If the game you have inserted doesn't use this save type, you will be prompted to use a different option, unless the "Manual Save Dump" checkbox is checked.

- **Dump FlashRAM**: This will dump the FlashRAM save data from a N64 game. If the game you have inserted doesn't use this save type, you will be prompted to use a different option, unless the "Manual Save Dump" checkbox is checked. 

**IMPORTANT** You will need to make sure both the game and the save file have the same name (ex - "Zelda 64.z64" and "Zelda 64.sra").

- **Write SRAM**: This will write SRAM save game data to any N64 game cartridge (including our N64 Blaster).

- **Write EEPROM**: This will write EEPROM save game data to any retail N64 game cartridge (including our N64 Blaster).

- **Write FlashRAM**: This will write FlashRAM save game data to any retail N64 game cartridge.


