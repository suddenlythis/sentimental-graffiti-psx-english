# Installing the Sentimental Graffiti English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your
own disc image of Sentimental Graffiti (Japan), the Redump version.

## What you need

- The Redump version of **Sentimental Graffiti (Japan)** (product code SLPS-03184): one `.cue`
  and three `.bin` files, a data track and two audio tracks.
- The file that gets patched is the data track, and it must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Sentimental Graffiti (Japan) (Track 1).bin` | 637,805,952 bytes | `dc114822863d6b17a5bca2393a4543217919131d` |

  With any other file the patch refuses to apply. The two audio tracks are not changed.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator. Tested in PCSX-Redux and DuckStation. Not tested on real hardware.

## What is in the zip

| File | What it is |
|---|---|
| `SentimentalGraffiti-EN-v1.0.xdelta` | The patch, for Track 1 |
| `Sentimental Graffiti (English).cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes |

## How to apply

Patch `Sentimental Graffiti (Japan) (Track 1).bin` with the `.xdelta`. Keep the file name, and
open your usual `.cue`. That is all.

### With Delta Patcher

1. Original file = your `Sentimental Graffiti (Japan) (Track 1).bin`
2. XDelta patch = `SentimentalGraffiti-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "Sentimental Graffiti (Japan) (Track 1).bin" "original.bin"
xdelta3 -d -s "original.bin" SentimentalGraffiti-EN-v1.0.xdelta "Sentimental Graffiti (Japan) (Track 1).bin"
```

### Check the result

The patched file is 637,805,952 bytes with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched Track 1 `.bin` | `390d35f9ad5e8247ec09b7d19f4e70b18d73a504` |

## Alternative: keep the Japanese and English discs side by side

Leave your files alone, save the patched file as `Sentimental Graffiti (English) (Track 1).bin`
in the same folder as your two audio tracks, and open `Sentimental Graffiti (English).cue` from the
zip. It uses the patched data track and your original `Sentimental Graffiti (Japan) (Track 2).bin`
and `(Track 3).bin`.

## After patching

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so load the game normally instead. A save made with the Japanese game has a name typed in
Japanese, which the English font cannot show.

Controls: Circle confirms and advances the text, Cross cancels and goes back, and the directional
buttons move the cursor. On the name-entry screen, Cross deletes a letter, L1 and R1 switch
between the surname and the first name, and START finishes.
