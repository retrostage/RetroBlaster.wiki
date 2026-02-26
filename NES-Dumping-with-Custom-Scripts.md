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
