# Contents
[Get to Know the Hardware](#get-to-know-your-hardware)
<br />
[How to Set Up](#how-to-set-up)
<br />
[Get to Know the Software](#get-to-know-the-software)
<br />
[NES Adapter Tab Interface](#nes-adapter-tab-interface)
<br />
[SNES Adapter Tab Interface](#snes-adapter-tab-interface)

## **Get to Know the Hardware**
<br />
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/daa063cf-c895-4034-abd4-603aaea29680)


**USB PORT**: Plug the USB cable into this port.

**VOLTAGE SWITCH**: set to 3v for N64 or GBA, 5V for everything else.

**ACTIVITY LED**: will flash while RetroBlaster is working on something.

**DFU BUTTON**: Push when you want to do an firmware update. See [Updating Firmware] section for more information.

**ADAPTER SLOTS**: Each cartridge adapter goes into these slots. Make sure the white indent on the adapter is on the same side as RetroBlaster.
<br />
<br />
<br />

## **How To Set Up**

1) Insert the included USB cable into the USB port on the RetroBlaster.

2) Plug the RetroBlaster into an available USB port on your computer. Try not to run it through a USB hub or splitter, as these may degrade performance or cause the RetroBlaster to behave erratically.

3) There is a voltage switch on the RetroBlaster that needs to be set depending on what type of game cartridge you're using. **VERY IMPORTANT** Set to *3V* for N64 or GBA, and *5V* for everything else!

4) To remove/change out a cartridge adapter, the easiest way is to use a pen or Sharpie to gently lift under each side of the adapter until it comes free. Yanking on the adapter on either side can cause the pins on the adapter to bend, which will make it difficult to use for further insertions. For a good video reference on the best method, check out our YouTube video below!

[![How best to remove adapters](https://img.youtube.com/vi/ztO-3DqHu1M/0.jpg)](https://www.youtube.com/watch?v=ztO-3DqHu1M)

5) Download the newest RetroBlaster software, if you haven't already. The newest version is available on the [RetroStage GitHub Page](https://github.com/retrostage/RetroBlaster) (https://github.com/retrostage/RetroBlaster).

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/79d07d5c-ce27-494a-be78-9a329e9a0e11)
6) Games, when inserted into their corresponding adapter, will have their cartridge label facing towards the Activity LED. GB/GBC/GBA, TG-16, and other handheld console games will usually have their label facing towards the ceiling, because of how they sit in their adapters, unless otherwise noted. _**If your game’s label is facing the USB port, then you have it in backwards!**_

7) Once the download is complete, open the RetroBlaster software.
<br />
<br />


## **Get to Know The Software**

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/4f4ad605-04be-4018-9936-6865f148bb71)
<br />
<br />

**Force COM**: This is to manually set the COM port that the RetroBlaster is using. This may be needed for specific cases where another USB device is plugged into the computer that is interfering with the RetroBlaster identification process, or when the computer is in an unsupported language. The COM port can be found be looking in your Device Manager, under Ports.

**Exit**: Exit the program.
<br />
<br />

### **NES Adapter Tab Interface**
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f2bc7abe-e20d-4cf9-8de0-8fa4913740d8)
<br />
<br />
**Mapper Type**: Here is where you select what mapper your game uses. This part may seem confusing, but there is a very helpful website that makes this easy (more about finding mappers below).

**Write ROM**: Once you Click this it will prompt you to select a ROM file, and once selected, it will begin writing. Once the write is complete, your Blaster cartridge should be ready to play in an NES console!
**Note**: This will write the game to a NES Blaster cartridge ([sold separately](https://retrostage.net/)). This will NOT allow writing new game data to normal NES games.

**Dump Cart**: This dumps the game data (PRG and CHR data) from the NES cart and puts it into a ROM file that you can play in an emulator or other flash cart device. It asks you the PRG, CHR and WRAM sizes (if applicable). 

**Write SRAM**: This will write a save game file (SRAM) to a NES cartridge. It will prompt you to select the save file, and then attempt to write it to the cartridge. Ensure you’ve selected the right mapper first.

**Dump SRAM**: This will dump the save game data. Depending on the mapper you chose, it may ask how much save data to dump. 
<br />
<br />

#### **NES Mapper Database Info**
<br />
In order to find out what mapper your game uses, there is a fantastic website resource for that: [The NES Cart Database](https://nescartdb.com/) (https://nescartdb.com/)!

The NES Cart Database has all retail NES and Famicom games, and all the hardware information that you need to properly dump your NES games.
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/0a924477-2747-4aa7-9404-fd402c282424)

<br />
Go to the circled area on that page (shown above), and enter the name of the game, like so:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/afacfcf8-eeb3-4417-8223-6e0f24294640)

<br />

Then click "Go".

Then you'll see a large list of titles that are close to what searched for. In our example, we want to click on Super Mario Bros 3. (with the USA flag, as our copy is a USA release of the game).
<br />
![image](https://github.com/retrostage/RetroBlaster/assets/31593627/5359c13f-a59a-471f-9776-ae2167212822)

<br />
Now we'll see a page like this. We've circled the important parts:
<br />
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/8a95fa02-5592-48c5-a210-cad4e5dde195)
<br />
Where it says PRG0 and CHR0, that refers to the game data. We need to remember that PRG is 256KB and CHR is 128KB. Those values will be asked by the RetroBlaster software so it can dump the right data.

Near the bottom we circled “Nintendo MMC3’. This is the mapper the game uses, which we'll select from the Mapper type list in the RetroBlaster software.

Some games, like ones that use the ANROM mapper, will instead show their mapper in the PCB Class row, circled in blue. For ANROM, it would say NES-ANROM, or similar.

Lastly is WRAM. It says 8KB, so we need to tell the RetroBlaster that No, the game doesn't use “SRAM for battery-backed saving”. SMB3 doesn’t actually have a save feature, but it still uses SRAM as extra RAM for the console - just a fun fact! MMC3 games only ever have 8KB of SRAM max, so the RetroBlaster will just ask if it’s present or not as it doesn't need to set specific sizes. Other mappers, like MMC1, may have different SRAM sizes.

That’s it! We have all the information we need to dump this game. Some other mappers will have “Horizontal” or “Vertical” in the “Mirroring” column (circled in blue). For those, the RetroBlaster will ask if it’s Horizontal or Vertical mirroring - just enter H or V, respectively.
<br />
<br />

### **SNES Adapter Tab Interface**
![image](https://github.com/retrostage/RetroBlaster/assets/31593627/19743ade-7036-4706-841a-e13be76b3840)
<br />
Most SNES games have some internal information that the RetroBlaster can use to automatically detect what size the game is, and all other important info. If that info isn’t found, the RetroBlaster will throw an error, as it usually means the game isn’t being read properly. Make sure the game cartridge connector has been cleaned, and try again.

To write a game to a SNES Blaster cartridge ([sold separately](https://retrostage.net/)), insert the SNES Blaster (with the battery side facing toward the USB port) and then click Write ROM. This will prompt you to select the game to write. Any game that doesn't use an enhancement chip can be written to the SNES Blaster. A complete list of incompatible games is found [here](https://en.wikipedia.org/wiki/List_of_Super_NES_enhancement_chips) (https://en.wikipedia.org/wiki/List_of_Super_NES_enhancement_chips).

For dumping a SNES cartridge, make sure the voltage switch is set to 5V and pop your game in with the cartridge label facing towards the Activity LED on the RetroBlaster. Click the Dump ROM button, enter the name that you’d like the ROM file to have, and the RetroBlaster will do the rest! The dumped file should work in any emulator or flash cart device.

For dumping SRAM, as above, make sure the game is inserted into the SNES adapter and click Dump SRAM. Name the file, and the RetroBlaster will dump the save data to a file. This file should work in any emulator or flash cart device.

For writing a save file to a SNES cart, make sure the game is inserted (as above) and click the Write SRAM button. It will prompt you to select the save file you’d like to use. If the save file you’re attempting to write doesn’t match the expected SRAM size of the game, the RetroBlaster will give you an error. Double check that you’re writing a proper save file!
<br />
<br />
### **GB/GBC Adapter Tab Interface**

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/ec05c506-77e9-46a3-8516-be3385f0e80f)
<br />

Most GB/GBC games have some internal information that the RetroBlaster can use to automatically detect what size the game is, and all other important info. If that info isn’t found, the RetroBlaster may throw an error or dump the wrong file size. This usually means the game isn’t being read properly. Make sure the game cartridge connector has been cleaned, and try again.

To write a game to a GB/GBC Blaster cartridge ([sold separately](https://retrostage.net/)), insert the Blaster into the GB/GBC adapter, and then click Write ROM. This will prompt you to select the game to write. If the game doesn’t boot up in the console, make sure it works in an emulator, and that it’s a valid GB/GBC ROM file!

For dumping a GB/GBC cartridge, make sure the voltage switch is set to 5V and pop your game into the GB/GBC adapter. Click the Dump ROM button, enter the name that you'd like the ROM file to have, and the RetroBlaster will do the rest! The dumped file should work in any emulator or flash cart device. The file extension will default to “.gb”, but you can select “.gbc” from the “Save as type:” drop down box in the save prompt window, if dumping a GameBoy Color game.

For dumping SRAM, as above, make sure the game is inserted into the GB/GBC adapter and click Dump SRAM. Name the file, and the RetroBlaster will dump the save data to a file. This file should work in any emulator or flash cart device.

For writing a save file to a GB/GBC cart, make sure the game is inserted (as above) and click the Write SRAM button. It will prompt you to select the save file you'd like to use. If the save file you’re attempting to write doesn’t match the expected SRAM size of the game, the RetroBlaster will give you an error. Double check that you’re writing a proper save file!
<br />
<br />

### **GBA Adapter Tab Interface**

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/5bb3031c-ec65-4fcb-98a0-4cd957a92965)

GBA is a bit more complex than GB/GBC, in that there are 3 different save types that games used. GBA games also don't have that sort of data available to the RetroBlaster automatically, so to figure out what game uses what save, and how big the game is, go to [http://offlinelistgba.free.fr/](http://offlinelistgba.free.fr/).

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f0c19f5d-c980-48e4-9936-3c2fd163c258)
**IMPORTANT - When interfacing with GBA games, make sure to first set the voltage switch on the RetroBlaster to 3V! Otherwise you'll be putting too much voltage into the game, which can damage it if left too long.**

To write a game to a GBA Blaster cartridge ([sold separately](https://retrostage.net/)), insert the Blaster into the GB/GBC/GBA adapter, and then click Write ROM. This will prompt you to select the game to write. If the game doesn’t boot up in the console, make sure it works in an emulator, and that it’s a valid GBA ROM file!

For dumping a GBA game ROM, you'll need the ROM size first. Look on the next page for how to get that information.

For dumping or writing the save files, you'll need the save type that the game uses first (see the next section for more info). Once you have the save type, simply click on the button corresponding to that save type, for writing or dumping.

#### **GBA ROM Header Information**

As mentioned on the previous page, go to [this website](http://offlinelistgba.free.fr/) (http://offlinelistgba.free.fr/).


Once there, enter the name of the game you're trying to work with in the search bar.

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/d294a524-f5d0-4584-90e7-83a73803f37b)

In our example, we'll be looking Metroid Fusion. Once we've hit Search, the next page will show us some games (or just one, if you’ve typed the name exactly).


![image](https://github.com/retrostage/RetroBlaster/assets/31593627/cbce821c-2fd0-4852-98fc-a434e7491f7b)

The information we want is “Save type” and “Mbits”. In the example above, our save type is “Sram_v112” - the v112 isn’t important to us, but we now know it uses SRAM. Great!

Next is “Mbit” - that is the file size. Don't let the number fool you, though! That size is in Mbits, not MBytes. 64Mbits is actually 8MBytes!
The RetroBlaster is expecting the file size is MBytes, so to get that number we just take the number in Mbits and divide by 8. 64 / 8 = 8. Easy!

So now we know the game is 8MByte in size, and uses SRAM. That is all the information we need to properly dump this GBA game! Use that website whenever you're not sure what sizes to use.
