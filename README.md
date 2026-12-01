# Sentimental Graffiti (PlayStation) English translation v1.0

An unofficial fan translation patch for **Sentimental Graffiti** (センチメンタルグラフティ).
It contains only the changes to the game's disc image, not the game: you need your own
disc image of **Sentimental Graffiti (Japan)**.

Sentimental Graffiti is a dating sim and travel game. Just before his last spring break of high
school, a boy who changed schools all over Japan as a child gets a letter with no sender's name.
It says only "I want to see you." In twelve cities from Sapporo to Nagasaki live twelve girls he
once knew. He has one year, a little money and the trains, buses, ferries and planes of Japan to
find out who wrote it.

**[Download the patch (v1.0)](https://github.com/suddenlythis/sentimental-graffiti-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" height="300" alt="The title screen: the Sentimental Graffiti logo and the English credit lines '(C)NEC Interchannel / Cybelle / Studio Comix' and 'Character Design: Tomohisa Kai'.">
</p>

## Progress

Version 1.0: the script, the menus and the pictures with text are translated.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The kanji font was replaced with a proportional English font and the code that draws it. A message box holds three lines |
| Dialogue and narration | Done | All of it: the opening, all twelve heroines' meetings, dates, phone calls, letters and endings, the travel scenes and the graduation. About 20,600 text boxes, 250 choice menus and 440 place captions |
| Name entry | Done | A new English name-entry screen, with up to 9 letters for each name. The game shows the name given name first |
| Menus and system text | Done | The city menu, the Travel Map and its transport list, lodging, part-time jobs, the schedule, the phone, the heroine profiles, the Heartache Map, options, sound test, save and load, and the memory-card messages. About 800 strings |
| Travel guide | Done | The guide entry for every place in every city |
| Pictures with text | Done | 12 pictures redrawn in English: the eight transport cards, the credit lines on the title screen, the menu backdrop, the karaoke score screen and the words scratched into a desk |
| Staff roll | Done | Every heading and name |
| Memory card | Done | The save title shows in English in the console's memory card screen |
| Tested on | PCSX-Redux, DuckStation | Not tested on real hardware. See [Technical](#technical) |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 29 March 2001, Japan only (the Sega Saturn original: 22 January 1998) |
| Publisher | NEC Interchannel |
| Developer | NEC Interchannel and Cybelle |
| Scenario | Raita Okura |
| Character design | Tomohisa Kai (original design), Yukihiro Jokyu |
| Platform | PlayStation |
| Product code | SLPS-03184 |

It was never released outside Japan, and this is the first time it has been released in English.

**The story.** One day, just before the second and last spring break of his high-school years, a
letter comes for the hero. It has no sender's name, and it says just one thing: "I want to see
you." For nine years, until he started high school, his family moved again and again, all over
Japan. Whoever sent the letter has to be one of the girls he got to know along the way. From
spring break to graduation, he sets out to see them again.

**How it plays.** You live in Tokyo, and the Travel Map shows the whole country. Every trip costs
money, time and energy: a rapid train is cheap and slow, the Shinkansen fast and dear, sleeper
trains and night buses travel through the night, and hitchhiking depends on who stops. In each city
you walk from place to place hoping to run into her, work part-time jobs to pay for the next
journey, and choose where to spend the night. Once you have her number you can call her from
home and make a date. What you say to each girl matters, and a girl you neglect grows lonely: the
Heartache Map shows how much each of them misses you. On school days you have to be back in
Tokyo by morning.

**The heroines.** Honoka Sawatari (Sapporo), Taeko Adachi (Aomori), Emiru Nagakura (Sendai),
Asuka Hoshino (Yokohama), Miyuki Hosaka (Kanazawa), Rurika Yamamoto (Nagoya), Wakana Ayasaki
(Kyoto), Kaho Morii (Osaka), Manami Sugihara (Takamatsu), Yuu Nanase (Hiroshima), Chie Matsuoka
(Fukuoka) and Akira Endo (Nagasaki). Their voices are Mariko Suzuki, Junko Okada, Ai Maeda, Asami
Okamoto, Yuki Makishima, Hiromi Konno, Michiko Oda, Yukiko Mitsunaka, Yuka Nishiguchi, Machiko
Toyoshima, Chizu Yonemoto and Reiko Suzuki.

## Screenshots

| | |
|---|---|
| ![The title menu: 'NEW GAME' and 'SOUND TEST'.](screenshots/02-title-menu.png) | ![Name entry with the English letter grid: surname 'Abe', first name 'Ed', and the prompt 'Is Ed Abe correct?' with 'Yes' selected.](screenshots/03-name-entry.png) |
| ![The opening flashback: Asuka's picture with the line 'Asuka Hoshino, my classmate in Yokohama from August to March of my second year of middle school. A cheerful girl who loved anything new.'](screenshots/04-opening.png) | ![The 'Travel Map' of Japan: from Yokohama to Kyoto by bullet train, arriving 'Day 22, 21:00' with '289930 yen' and '15P' left.](screenshots/05-travel-map.png) |
| ![A transport card during travel: the bullet train with the caption 'Express Train'.](screenshots/06-transport.png) | ![The Yokohama city map with the place label 'Minato Mirai 21' and the status bar '3/22 18:00'.](screenshots/07-city-map.png) |
| ![The city menu over a photo of Minato Mirai 21: the 'Travel' command, '299650 yen' and '17P/ 25P'.](screenshots/08-city-menu.png) | ![Asuka at the restaurant, the first meeting: 'Girl: Welcome... Are you ready to order?'](screenshots/09-first-meeting.png) |
| ![Honoka in the lavender fields of Furano: 'Honoka: Oh!'](screenshots/10-honoka-furano.png) | ![A choice in Furano: 'I swear to God, I didn't see!', 'I couldn't help it!', 'I saw it, all right! Got a great view!'](screenshots/11-choice.png) |
| ![The Schedule: the March 1998 calendar and 'March 23 is Spring Break.'](screenshots/12-schedule.png) |   |

## How to Patch

Short version: patch your `Sentimental Graffiti (Japan) (Track 1).bin` with the `.xdelta` file,
keep the file name, and open your usual `.cue`. The two audio tracks are not changed.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so boot the game fresh instead.

## About this translation

**Tone.** The translation keeps the tone of the original: a gentle, nostalgic romance about old
friends and first love, with plenty of comedy along the way, and moments that turn bittersweet.

**Voices.** Each heroine keeps the voice the Japanese gives her: Emiru's whimsy and the name she
calls herself, "Emiryun"; Kaho's Osaka bluntness; Wakana's formal Kyoto manners; Asuka's slang;
Akira's pride; Manami's shy, careful speech. Regional speech is shown by word choice and rhythm,
not by phonetic spelling. Lines that call back to earlier lines use the same words, so a promise
made in spring sounds the same when it is kept in winter.

**Names.** Names are given name first, as English speakers expect. The heroines' names are spelled
as in the official English release of the anime *Sentimental Journey*. Real places use their usual English names; where the travel guide gets a fact or a date
wrong, the translation says what the game says.

**No honorifics.** There are no Japanese honorifics. Whether a girl calls the hero by his surname
or his given name, as in the Japanese, carries the closeness instead.

**The meter.** The meter the Japanese calls *setsunasa* is "heartache".

**Voices.** The Japanese voice acting is kept.

AI was used to assist with the code and translation.

## What is in English

- All dialogue and narration: the opening, the twelve heroines' first meetings, dates, phone
  calls, letters and endings, the chance meetings on the road, and the graduation.
- All 250 choice menus and the place captions that open each scene.
- Menus and system messages: the city menu, the Travel Map, the transport list with its times,
  fares and energy costs, lodging, part-time jobs, the schedule, the phone, the heroine profile
  pages, the Heartache Map, options, sound test, save and load, and the memory-card messages.
- The travel guide entry for every place.
- The staff roll, with every heading and name.
- Pictures with text, redrawn in English: the eight transport cards shown while travelling, the
  credit lines on the title screen (the katakana reading under the logo was removed, since the logo
  already reads "Sentimental Graffiti"), the menu backdrop, the karaoke score screen, and the words
  scratched into a desk in one heroine's story.
- The save title in the console's memory card screen.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws
its text. Nothing about the rules, the story, the calendar or the content was changed.

Text
- The kanji font file now holds a proportional English font and the code that draws it. A message
  box holds three lines; the speaker's name is shown at the start of the first.
- The name-entry screen is new: an English letter grid, with up to 9 letters for each name.

Interface
- Screens that were laid out for Japanese were re-laid out for English: the options sliders, the
  staff roll columns, the save and load panel, the travel guide box, the part-time job panel and the
  out-of-town panel.
- The name confirmation and the save panel show the given name first.

The original's own slips
- In one scene of each heroine's story the original has a developer's note ("standard lead-in")
  where text was never written. The patch has a pause ("...") there.
- An unexpanded developer code in one line of Kaho's story is not shown.
- Message boxes that are empty in the original stay empty.

No file on the disc changes size, and nothing is moved.

## Not translated

- The voices and the songs.
- The opening movie.
- Signs in the background photographs, and the lettering on a sports-day poster, which is too
  small to redraw legibly.

## Known issues

- The Travel Map shows the arrival date as "Day 23, 7:00": the game gives the day of the month
  there and no month.
- On the Yokohama city map the label "Minato Mirai 21" touches the right edge of its frame.
- The readings of some staff names, and of nine of the heroines' school names, could not be
  checked against a published source and are best guesses.
- A save made with the Japanese game has a name typed in Japanese, which the English font cannot
  show. Start a new game.

If you find a problem, please open an issue and say where in the game, on which date and with
which heroine it happened.

## Technical

- The patch changes one file, the disc image's data track (Track 1). The patched track is the same
  size as the original. The two audio tracks are not changed.
- The patch is made against the Redump image and will not apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so boot the
  game fresh after patching. In-game saves on a memory card work.
- Tested on PCSX-Redux and DuckStation. Not tested on real hardware.
- Seen in English: the opening and the first trips, every menu and system screen, saving and
  loading and the memory-card messages, travel by every kind of transport, the part-time jobs, dates
  and phone calls, letters, the best endings of all twelve heroines and the staff roll, and the
  completion save.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-01 | First release. Full script, menus, travel guide, staff roll, pictures with text |

---

This is an unofficial, non-commercial fan work. Sentimental Graffiti and everything in it belong to
their owners. The patch contains no game data that can be used without an original disc image.
