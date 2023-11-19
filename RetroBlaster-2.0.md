**Get to Know the Hardware**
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

**How To Set Up**

1) Insert the included USB cable into the USB port on the RetroBlaster.

2) Plug the RetroBlaster into an available USB port on your computer. Try not to run it through a USB hub or splitter, as these may degrade performance or cause the RetroBlaster to behave erratically.

3) There is a voltage switch on the RetroBlaster that needs to be set depending on what type of game cartridge you're using. **VERY IMPORTANT** Set to *3V* for N64 or GBA, and *5V* for everything else!

4) To remove/change out a cartridge adapter, the easiest way is to use a pen or Sharpie to gently lift under each side of the adapter until it comes free. Yanking on the adapter on either side can cause the pins on the adapter to bend, which will make it difficult to use for further insertions. For a good video reference on the best method, check out our YouTube video below!

[![How best to remove adapters](https://img.youtube.com/vi/ztO-3DqHu1M/0.jpg)](https://www.youtube.com/watch?v=ztO-3DqHu1M)

5) Download the newest RetroBlaster software, if you haven't already. The newest version is available on the [RetroStage GitHub Page](https://github.com/retrostage/RetroBlaster) (https://github.com/retrostage/RetroBlaster).

6) Games, when inserted into their corresponding adapter, will have their cartridge label facing towards the Activity LED. GB/GBC/GBA, TG-16, and other handheld console games will usually have their label facing towards the ceiling, because of how they sit in their adapters, unless otherwise noted. _**If your game’s label is facing the USB port, then you have it in backwards!**_

7) Once the download is complete, open the RetroBlaster software.
<br />
<br />


**Get to Know The Software**

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/4f4ad605-04be-4018-9936-6865f148bb71)
<br />
<br />

**Force COM**: This is to manually set the COM port that the RetroBlaster is using. This may be needed for specific cases where another USB device is plugged into the computer that is interfering with the RetroBlaster identification process, or when the computer is in an unsupported language. The COM port can be found be looking in your Device Manager, under Ports.

**Exit**: Exit the program.
<br />
<br />

**NES Adapter Tab Interface**
<br />
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/f2bc7abe-e20d-4cf9-8de0-8fa4913740d8)
<br />
<br />
**Mapper Type**: Here is w[here](https://consolemods.org/wiki/RetroBlaster#NES_Mapper_Database_Info) you select what mapper your game uses. This part may seem confusing, but there is a very helpful website that makes this easy (more about finding mappers here).

**Write ROM**: Once you Click this it will prompt you to select a ROM file, and once selected, it will begin writing. Once the write is complete, your Blaster cartridge should be ready to play in an NES console!
**Note**: This will write the game to a NES Blaster cartridge ([sold separately](https://retrostage.net/)). This will NOT allow writing new game data to normal NES games.

**Dump Cart**: This dumps the game data (PRG and CHR data) from the NES cart and puts it into a ROM file that you can play in an emulator or other flash cart device. It asks you the PRG, CHR and WRAM sizes (if applicable). More info on this (more about finding mappers [here](https://consolemods.org/wiki/RetroBlaster#NES_Mapper_Database_Info)).

**Write SRAM**: This will write a save game file (SRAM) to a NES cartridge. It will prompt you to select the save file, and then attempt to write it to the cartridge. Ensure you’ve selected the right mapper first.

**Dump SRAM**: This will dump the save game data. Depending on the mapper you chose, it may ask how much save data to dump. More info for that (more about finding mappers [here](https://consolemods.org/wiki/RetroBlaster#NES_Mapper_Database_Info)).
<br />
<br />

**NES Mapper Database Info**
<br />
In order to find out what mapper your game uses, there is a fantastic website resource for that: [The NES Cart Database](https://nescartdb.com/) (https://nescartdb.com/)!

The NES Cart Database has all retail NES and Famicom games, and all the hardware information that you need to properly dump your NES games.
<br />

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/0a924477-2747-4aa7-9404-fd402c282424)

<br />
Go to the circled area on that page (shown above), and enter the name of the game, like so:

![image](https://github.com/retrostage/RetroBlaster/assets/31593627/afacfcf8-eeb3-4417-8223-6e0f24294640)


