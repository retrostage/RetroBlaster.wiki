## Getting Started

![image](https://retrostage.net/wp-content/uploads/2026/02/start.png)

1) Select **Custom** from the Mapper type menu.
2) Click on Dump Cart or Dump SRAM
3) Select where to save the file, and give it a name.

------
## The Dump Settings Window

![image](https://retrostage.net/wp-content/uploads/2026/02/script.png)

This window is split into different groups:

### PRG/CHR ROM sizes
- Enter the full PRG and CHR sizes (in KB)
- Enter a 0 for CHR if the game uses CHR RAM

### PRG RAM
- If the game uses a battery, check the **Battery-backed?** box, otherwise leave unchecked.
- Enter the size of PRG-RAM (if applicable) for your game. Leave empty or '0' if no PRG RAM is used.

### PRG/CHR Bank sizes
- Enter the bank sizes (in KB) for both PRG and CHR banks.

### Mapper Presets
- Select one of the pre-configured mappers here in the dropdown box, and it will auto-populate the data for you.
  Note: You will likely still need to adjust PRG/CHR ROM size, and if the game uses PRG RAM or not.
- Enter the mapper number (selecting a preset will do this for you).
- Enter a Submapper number (ignore if your game doesn't need this).
- If you need INES 2.0 headers, check the **Force INES 2.0 Header** box.

### Mirroring
- Enter the mirroring type used for your game. Advanced mappers (MMC1, MMC3, MMC5, etc) almost always use **Mapper-controlled**.

### Code Preview
- This is a pseudo-code preview of what the script is going to do, with a bit of information about banks, sizes, etc. This is meant to give
the user some insight into what is happening behind the scenes.

### Dumping Script
- This is the most important area. Here you will enter the script that tells the RetroBlaster how to dump your game.

------

## Finding your game info

You will need to do some sleuthing for manually dumping your game, since there are some very important pieces of info that the Script will need.

### NES Cart Database

First, head over to the [NES Cart Database](https://nescartdb.com/) , and enter your game name in the `Quick Search` window.

![image](https://private-user-images.githubusercontent.com/31593627/284983595-af4797d5-5cce-4baf-949e-33fba9351b00.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzIxMzY0NTIsIm5iZiI6MTc3MjEzNjE1MiwicGF0aCI6Ii8zMTU5MzYyNy8yODQ5ODM1OTUtYWY0Nzk3ZDUtNWNjZS00YmFmLTk0OWUtMzNmYmE5MzUxYjAwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAyMjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMjI2VDIwMDIzMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTgzOTU4Njc0MGE3MTNjMWQ4ZmI2OGEyM2RhODZiZTE0MTE1YzYxN2JiMzE4MWVjNWQ4OTEzZGI5MTU1YzBkZjkmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.XcH1JfOiVNXA_-Mov1mQ5PMkgMJA5wU6LW0r-hgJq_4)

![image](https://private-user-images.githubusercontent.com/31593627/284984187-f70d70a4-3a74-483f-b217-0665cc264d73.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzIxMzY0NTIsIm5iZiI6MTc3MjEzNjE1MiwicGF0aCI6Ii8zMTU5MzYyNy8yODQ5ODQxODctZjcwZDcwYTQtM2E3NC00ODNmLWIyMTctMDY2NWNjMjY0ZDczLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAyMjYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMjI2VDIwMDIzMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWIzMzE0ODhkMTJkYzM4NWFjYjQ4OGI5YzU3M2UxMGVjZTIzZjQyNjAyNjk4YWZlOWI5NWVkM2M1NzU5OTU3OTgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.wH5zHLn3HIL2s0hdbWZ7wd4jK1tDlBilQI8pQEgPCiQ)

There is a lot of info here, but we only need a few pieces:

![image](https://retrostage.net/wp-content/uploads/2026/02/info.png)

What this tells us is the game has:

`256KB PRG`

`128KB CHR`

`INES Mapper 4`

`Mirroring : Mapper Ctrl`

`Battery Present : No`

`0KB WRAM`


We will use that information to run our script later!

### Getting Mapper Information

We will be using the fantastic NesDev Wiki to help us find the important information for our game. In our example, we know that Megaman 3 uses INES Mapper 4 MMC3.

Head to the [Wiki](https://www.nesdev.org/wiki/Mapper) and click on mapper 004. You will be taken to the MMC3 page:

![image](https://retrostage.net/wp-content/uploads/2026/02/Capture4.png)

At a quick glance, we can see on the left that the `Bank Select` register is `$8000-$9FFE`, and the `Bank Data` register is `$8001-$9FFF`. So we'll be using `$8000` and `$8001` for our registers. MMC3 uses both registers for changing ROM banks, where lots of mappers will just use a single register.

On the right, we can see `PRG ROM WINDOW` shows 3 options: `8K + 8K + 16K`. Let's use standard 8KB banks, so `PRG Bank size` in our Script will be 8.

We can see `CHR WINDOW` is `2Kx2 + 1Kx4`. Sounds confusing, but we'll be using 2K banks. So our `CHR Bank size` will be 2.

Some mappers can be confusing, like MMC3 or MMC5, but that's why we have the Mapper Presets! Simply select the one you need, and only tweak what is necessary. Play around with it - the worst thing that can happen is the game doesn't dump properly. Simply tweak your settings and try again.

------

## The Script

If you selected a Mapper Preset, you will see a script for that mapper appear in the **Dumping Script** window. You can edit this, or run it as-is, depending on what your game/mapper requires.

The Mapper Script language allows you to define how your NES cartridge mapper performs
initialization and bank switching.

Instead of hardcoding mapper logic, you describe register writes in a simple script format.

The RetroBlaster executes your script during each stage of the operation.

!!!IMPORTANT!!!

The script requires the dollar sign ($) in front of the address you're writing to, 
and all command bytes are in hex format (0x00), check the Mapper Presets to see examples.


### Script Structure

The script is divided into sections, for both ROM and SRAM:

**ROM DUMPING**

![image](https://retrostage.net/wp-content/uploads/2026/02/Capture1.png)

**SRAM DUMPING**

![image](https://retrostage.net/wp-content/uploads/2026/02/Capture2.png)

### Definitions

**INIT:**
Runs once at the start of the operation.
Used for setting up important registers, enabling SRAM, etc

**PRG:**
Runs once per PRG ROM bank during ROM dumping.

**CHR:**
Runs once per CHR ROM bank during ROM dumping.

**RAM:**
Runs once per PRG RAM bank (if applicable) during SRAM dumping.
This is used infrequently, as most mappers only support a single SRAM bank.
Can be omitted entirely if dumping only a single bank.

**FINISH:**
Runs once after SRAM dumping completes.
Used for disabling SRAM, restoring mapper state, etc
Can be omitted entirely if the mapper doesn't require any extra steps.


### Supported Operations

**The Script supports simple bit operations:**

Shift Right:

`WRITE $8000 PRG_BANK >> 0x01`

Shift Left:

`WRITE $8000 PRG_BANK << 0x01`

Mask:

`WRITE $8000 PRG_BANK & 0x03`

OR:

`WRITE $8000 PRG_BANK | 0x80`

Supported operators are: `>>, <<, &, |`

Addition, subtraction, multiplication, parentheses, or complex expressions are not supported.

### MMC1 Special Instructions

MMC1 requires serial writes. Use 'MMC1WRITE' instead of 'WRITE' for any MMC1 (mapper 1), or MMC1 variant, game.
'MMC1WRITE' automatically performs the required serial writes.

`INIT:`

`WRITE 000 0x80`

`MMC1WRITE 000 0x1C`

`PRG:`

`MMC1WRITE $E000 PRG_BANK`

`CHR:`

`MMC1WRITE $A000 CHR_BANK`

------

## Full Example

Using our Megaman 3 info that we collected earlier, let's put it all together.

![image](https://retrostage.net/wp-content/uploads/2026/02/Capture3.png)

In our case, Megaman 3 uses this exact information, so we just have to run the default script. That's it!

Play around and try different settings and scripts. The `Code Preview` section will let you know if you've entered anything invalid in the script, so some trial and error doesn't hurt!

------

## Saving / Loading Scripts

You can save a script you've been working on by clicking the `Save Script...` button, or you can load an existing script using `Load Script...`.
This is a great way to keep the script for later use, or share it with others. The scripts are saved as simple `.txt` files.

## Common Mistakes

Missing `$` in address:

Wrong:
`WRITE 8000 0x01`

Correct:
`WRITE $8000 0x01`

Using decimal instead of hex:

Wrong:
`WRITE $8000 3`

Correct:
`WRITE $8000 0x03`

Using unsupported operators:
`Only >>, <<, &, and | are supported.`

## Final Notes

This feature is still experimental, but it is a great tool that everyone should learn to use.
