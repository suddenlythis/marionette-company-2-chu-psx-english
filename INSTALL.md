# Installing Marionette Company 2 Chu!, the English translation (v1.0.1)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Marionette Company 2 Chu! (Japan)** (SLPS-02743), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Marionette Company 2 Chu! (Japan) (Track 1).bin` | 470,997,408 bytes | `344ab5fb85be2079b7fee019928c62a234f2b754` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Marionette Company 2 Chu! (English).cue from the zip next to the patched file and your untouched Track 2, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `MarionetteCompany2Chu-EN-v1.0.1.xdelta` | The patch |
| `Marionette Company 2 Chu! (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Marionette Company 2 Chu! (Japan) (Track 1).bin`
2. XDelta patch = `MarionetteCompany2Chu-EN-v1.0.1.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Marionette Company 2 Chu! (English) (Track 1).bin`.

### With the command line

```
xdelta3 -d -s "Marionette Company 2 Chu! (Japan) (Track 1).bin" "MarionetteCompany2Chu-EN-v1.0.1.xdelta" "Marionette Company 2 Chu! (English) (Track 1).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Marionette Company 2 Chu! (English) (Track 1).bin` | 471,025,632 bytes | `f2cfc306a6cd07f2cffab1fc9051324d02c4afe2` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
