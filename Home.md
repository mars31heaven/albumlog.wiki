# albumlog

A small offline album log for the terminal, like a personal, private anti-RateYourMusic. It keeps two plain text files:

- **The log:** every time you listened to an album, with year, first or last listen, favorite, format, genres and countries.
- **The wishlist:** albums you plan to listen to, with an optional priority star.

There is no account, no network access and no database. Everything is stored in tab-separated text files that you can read, edit and back up yourself.

This page is the full guide. For a quick reference in the terminal, run `albumlog -h`, which covers the same commands, options and rules in compact form.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [How logging works](#how-logging-works)
- [Adding an album](#adding-an-album)
- [Editing and removing](#editing-and-removing)
- [Browsing the log](#browsing-the-log)
- [Summaries and stats](#summaries-and-stats)
- [The wishlist](#the-wishlist)
- [Playing albums in MPD](#playing-albums-in-mpd)
- [Fields in detail](#fields-in-detail)
- [Typing at the prompts](#typing-at-the-prompts)
- [Data files](#data-files)
- [Using a spreadsheet](#using-a-spreadsheet)
- [Command reference](#command-reference)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Features

- Log an album every time you hear it. The list still shows each album once, with a count of how many times you logged it.
- Only artist and album are required. Everything else can be skipped.
- Fuzzy search of your logged albums when you add: pick one to log it again in a few keystrokes.
- Boxed, paged tables that you can sort and filter from the keyboard.
- Sort by most logged, date, artist, album, year or favorite, and filter by format, genre, country and more.
- Fuzzy country picker with fzf. The file stores only ISO 3166-1 alpha-2 country codes.
- A separate wishlist with a priority star, a random pick and a one-step move into the log.
- Optional MPD integration: search and play digital albums from the log, or any wishlist album, with fuzzy matching.
- Summaries per artist, year, genre, country and format, plus a `stats` overview.
- Plain text storage, safe writes and no dependencies besides Python.

## Requirements

- Python 3.8 or newer. It uses only the standard library.
- Optional but recommended: [fzf](https://github.com/junegunn/fzf). It powers the logged-album search in `add` and the country menu. Without it, you type artist, album and countries instead.
- Optional: a running [MPD](https://www.musicpd.org/) 0.21 or newer, for the `play` features. No `mpc` or Python module is needed.
- A terminal with a UTF-8 locale. The tables use box-drawing characters, and the favorite and priority marks are ♥ and ★.

## Installation

```bash
cp albumlog.py ~/.local/bin/albumlog
chmod +x ~/.local/bin/albumlog
```

Make sure `~/.local/bin` is in your `PATH`. Then check that it works:

```bash
albumlog -h
```

To install fzf (optional):

```bash
sudo pacman -S fzf       # Arch
sudo apt install fzf     # Debian, Ubuntu
brew install fzf         # macOS
```

The data folder, `~/.local/share/albumlog/`, is created the first time you save something.

## Quick start

```bash
albumlog add          # log an album: pick a logged one, or Esc for a new one
albumlog              # browse your albums
albumlog -s times     # most logged albums first
albumlog --all        # every single entry
albumlog stats        # totals for the log and the wishlist
albumlog wish add     # add an album to the wishlist
albumlog wish pick    # pick something to listen to
albumlog wish done 3  # move wishlist entry 3 into the log
albumlog play pick    # play a random digital album in MPD
albumlog wish play 3  # search and play wishlist entry 3 in MPD
```

Running `albumlog` with no command is the same as `albumlog list`.

## How logging works

Log an album **every time you listen to it**. Each time adds one entry with its own date. Nothing is refused or overwritten.

The list stays tidy because it shows **each album once**:

- The row is the **first entry** of the album, so the `Date` column is the first time you logged it.
- The `Logged` column counts how many entries the album has.
- `albumlog -s times` sorts from most logged to least logged. Add `-r` for the reverse.
- `albumlog --all` (or `-a`) shows every entry, each with its own date.

Example:

```
┌───┬────────────┬──────────────┬──────────┬──────┬────────┬────────┬───┬────────┐
│ # │ Date       │ Artist       │ Album    │ Year │ Logged │ Listen │ ♥ │ Format │
├───┼────────────┼──────────────┼──────────┼──────┼────────┼────────┼───┼────────┤
│ 1 │ 2026-11-17 │ Dinosaur Jr. │ Dinosaur │ 1985 │      3 │ first  │ ♥ │ vinyl  │
└───┴────────────┴──────────────┴──────────┴──────┴────────┴────────┴───┴────────┘
```

(The real table has more columns: genre and country.)

### Logging an album you already logged

Run `albumlog add`. fzf opens with every album you have logged, one per line, with how many times you logged it and the last date:

```
Dinosaur Jr. - Dinosaur  (3x, last 2026-11-19)
```

Type to search, then:

| Key   | Result                                      |
|-------|---------------------------------------------|
| Enter | Log the selected album again                |
| Esc   | Log a new album instead                     |

Without fzf, or when the log is empty, you type the artist and album. If they match a logged album (capitals don't matter), the same repeat flow runs.

For a repeat listen, the script:

1. prints the saved details and how many times you logged the album, with the first and last dates,
2. asks about each saved field, one at a time: **favorite, format, genres and countries**. The question is, for example, `Format: vinyl. Change it? [y/N]`. The default is no, so Enter (or `n`) keeps the saved value and moves on. Type `y` to open the normal prompt, with the saved value as the default,
3. uses **today's date** automatically, and tells you which time this is, for example `logging it for the 3rd time on 2026-11-25`.

Artist, album and year are not asked again. If one of them was entered wrongly, correct it in `log.tsv` (see [Editing by hand](#editing-by-hand)) or with `albumlog edit ID`.

Details are the same on every entry of an album. If you change them while logging, the change is saved on all of its entries, so the list never disagrees with itself.

## Adding an album

For a new album (Esc in fzf), `albumlog add` asks for each field in this order. The text in brackets is the default, so you can press Enter to accept it.

| Prompt        | Required | Notes                                                  |
|---------------|----------|--------------------------------------------------------|
| Artist        | yes      | The only required fields, with Album.                  |
| Album         | yes      |                                                        |
| Listen        | yes      | `f` for first, `l` for last. See [Listen](#listen).    |
| Year          | no       | Release year, between 1000 and next year. Enter skips. |
| Favorite?     | yes      | `y` or `n`. The default is `n`.                        |
| Format        | yes      | `digital` by default. See [Format](#format).           |
| Genres        | no       | Comma-separated.                                       |
| Countries     | no       | Enter opens the fzf menu, `s` skips, or type codes or names. |
| Date          | yes      | `YYYY-MM-DD`. The default is today.                    |

## Editing and removing

```bash
albumlog edit 12     # edit entry 12
albumlog fav 12      # toggle the favorite heart for the whole album
albumlog rm 12       # remove an entry, or all entries of the album
```

- **`edit`:** it asks every field, including artist, album and year, with the current values as defaults (Enter keeps a value). For optional fields (year and genres), type `-` to clear the value. At the Countries prompt, Enter opens the chooser, so press `s` to keep the saved countries and `-` to clear them. The date and listen type change only that entry. The other fields, including the artist and album names, are applied to every entry of the album.
- **`fav`:** the heart is switched for every entry of the album.
- **`rm`:** if the album has only one entry, you confirm with `y`. If it has several, you choose: `o` removes only that entry, `a` removes all of them, `c` cancels.

The `#` shown in the normal list is the number of the album's **first entry**. Use `albumlog --all` to see the number of each entry.

## Browsing the log

```bash
albumlog                         # one row per album, newest first
albumlog -s times                # most logged first
albumlog -s times -r             # least logged first
albumlog --all                   # every entry, each with its own date
albumlog -f                      # favorites only
albumlog -F vinyl                # only albums heard on vinyl
albumlog -l first                # only albums whose first entry is a first listen
albumlog -t "indie rock"         # only albums with that genre
albumlog -c japan -s year        # only that country, sorted by year
albumlog -g dinosaur             # text search
albumlog -n 15                   # 15 rows per page
albumlog -f -F vinyl -c jp       # filters can be combined
```

| Option             | Meaning                                                              |
|--------------------|----------------------------------------------------------------------|
| `-s`, `--sort`     | `date` (default), `times`, `artist`, `album`, `year` or `fav`        |
| `-r`, `--reverse`  | Reverse the order                                                    |
| `-a`, `--all`      | Show every entry instead of one row per album                        |
| `-f`               | Favorites only                                                       |
| `-l`               | `first` or `last`: filter by the listen type of the row              |
| `-F`               | One format: digital, vinyl, CD or cassette                           |
| `-t`               | One genre. It must match a whole tag, so `rock` does not match `post-rock`. |
| `-c`               | One country, as a code or a name (`jp` or `japan`)                   |
| `-g`               | Search artist, album, year, format, genres and countries             |
| `-n`               | Rows per page. The default fits the terminal.                        |
| `--no-page`        | Print everything once, without the navigation prompt                 |

Sort directions: `date`, `times` and `fav` start with the highest or newest first. The others start from A to Z or oldest first. `-r` flips any of them.

### Navigation keys

In a terminal, the list is paged. At the prompt, type one of:

| Key          | Action                    |
|--------------|---------------------------|
| `n` or Enter | Next page                 |
| `p`          | Previous page             |
| `d`          | Sort by date              |
| `f`          | Favorites first           |
| `a`          | Sort by artist            |
| `b`          | Sort by album             |
| `y`          | Sort by year              |
| `t`          | Most logged first         |
| `r`          | Reverse the current order |
| `l`          | Play an album in MPD (`l 12` plays #12; `l` alone asks for the number) |
| `q`          | Quit                      |

When the output is piped, for example `albumlog | less`, the script prints one full table with no prompt.

## Summaries and stats

```bash
albumlog artists                 # one row per artist
albumlog artists -s albums       # most albums first
albumlog years                   # albums per release year
albumlog years --listened        # albums per year you listened
albumlog tags                    # albums per genre
albumlog tags country            # albums per country
albumlog tags format             # albums per format
albumlog stats                   # overall totals
```

Sort options:

| Command   | `-s` values                          | Default          |
|-----------|--------------------------------------|------------------|
| `artists` | `name`, `albums`, `fav`, `recent`    | `name`           |
| `years`   | `year`, `albums`, `fav`              | `year`           |
| `tags`    | `name`, `albums`, `fav`              | `albums`         |

All of them accept `-r` to reverse the order.

How the numbers are counted:

- **Albums:** distinct albums, so listening to one album twice counts once.
- **Listens:** the number of entries, so every time you logged an album counts.
- **♥:** distinct albums marked as favorite.
- **No year:** in `albumlog years`, albums without a release year are grouped under `?`.

### `stats`

`albumlog stats` (or `albumlog --stats`) prints two boxes.

- **Log:** listens logged, distinct albums, artists, favorite albums, first and last listens, albums per format, the most logged album, earliest and latest entry, top genre and top country.
- **Wishlist:** albums waiting, priority albums, the oldest one waiting, and how many wishlist albums are already in your log.

## The wishlist

The wishlist is for albums you plan to hear. It is a separate file, with its own commands under `wish`.

```bash
albumlog wish                    # show the wishlist (same as wish list)
albumlog wish add                # artist, album, priority
albumlog wish -p                 # priority albums only
albumlog wish -s priority        # priority first
albumlog wish -g keyword         # search artist and album
albumlog wish star 3             # toggle the ★ on entry 3
albumlog wish edit 3             # edit entry 3
albumlog wish rm 3               # remove entry 3
albumlog wish pick               # pick a random album
albumlog wish pick -p            # pick among priority albums only
albumlog wish play 3             # search and play entry 3 in MPD
albumlog wish done 3             # you listened to it: move it into the log
```

How it works:

- **Date added:** it is saved automatically and never asked. The default order is oldest first, so the list works like a queue.
- **`wish add` checks:** an album already on the wishlist is refused. An album already in your log shows its last date and asks you to confirm.
- **`wish done`:** it logs the album without opening the fzf search, because the album is already known. A new album gets the full questions, with artist and album prefilled. An album already in your log gets the repeat flow described above. The entry is saved in the log first, then removed from the wishlist, so an interruption cannot lose it.
- **`wish pick`:** after showing the random album, it asks `Search and play it in MPD? [y/N]`. The question is skipped when MPD is not running or when the output is not a terminal.
- **`wish play ID`:** it searches MPD for that entry and plays it. If MPD is not running, it says it will not work.
- **Sort values:** `-s` accepts `added`, `priority`, `artist` and `album`.

## Playing albums in MPD

albumlog can search your [MPD](https://www.musicpd.org/) database and play an album. It talks to MPD directly, so it needs nothing beyond a running MPD 0.21 or newer.

### Commands

```bash
albumlog play 12          # play logged album 12
albumlog play pick        # play a random digital album
albumlog play pick fav    # play a random digital favorite
albumlog wish play 3      # play wishlist entry 3
albumlog wish pick        # random wishlist album, then "Search and play it in MPD? [y/N]"
```

In the list, type `l` at the navigation prompt, then the `#` number (or `l 12` in one go).

### Which albums are searched

- **Log:** only albums logged as `digital`. Vinyl, CD and cassette albums are most likely not in MPD, so albumlog refuses them with a message.
- **Wishlist:** every entry, because the wishlist has no format.
- `play pick fav` chooses among digital albums marked ♥.

### How the search works

The match is fuzzy because not every album is tagged the way you typed it. Capitals, accents, punctuation, `&` versus `and`, a leading "The" and bracketed text such as "(Deluxe Edition)" are ignored. Artist (album artist or track artist) counts 40% and album 60%.

| Result                                   | What happens                                                                 |
|------------------------------------------|------------------------------------------------------------------------------|
| One match of 95% or better               | Plays immediately.                                                           |
| Several or uncertain matches             | Shows a numbered list with year, genre, track count, formats, match percentage and folder path (no tracklist). Type a number to play it, or Enter to cancel. |
| Nothing close                            | Prints `not found in the MPD database`.                                      |

Playing **replaces the MPD queue** with the album (sorted by disc and track) and starts playback.

### Folder paths

MPD reports paths relative to its music directory. The full path is shown when MPD returns its `music_directory` (this only works over a local socket) or when you set `MPD_MUSIC_DIR`.

### When MPD is not running

- `albumlog wish play ID` and `albumlog play ...` print that they will not work because no MPD service is running.
- `albumlog wish pick` does not ask the play question.
- In the list, `l` prints the same message.

### Connection settings

| Variable        | Meaning                                                      |
|-----------------|--------------------------------------------------------------|
| `MPD_HOST`      | Host or socket path. `password@host` is accepted.            |
| `MPD_PORT`      | Port (default 6600).                                         |
| `MPD_MUSIC_DIR` | Optional. Used to show full folder paths when MPD does not report them. |

If `MPD_HOST` is not set, albumlog tries `/run/mpd/socket`, `$XDG_RUNTIME_DIR/mpd/socket` and `localhost:6600`.

## Fields in detail

### Year

- Optional. Only artist and album are required.
- Release year, between 1000 and next year.
- Enter keeps the current value, and `-` clears it.
- Albums without a year show a blank cell. They sort first when sorted by year and appear as `?` in `albumlog years`.

### Listen

`first` or `last` tells whether an entry was the first time you heard the album.

- It is only asked for new albums. Answer `f` if you are hearing it for the first time, or `l` if you had heard it before you started logging.
- Every repeat entry is saved as `last`.
- In the list, the `Listen` column shows the value of the album's first entry.

### Format

| Value      | Shortcuts          |
|------------|--------------------|
| `digital`  | `d`                |
| `vinyl`    | `v`, `lp`          |
| `CD`       | `cd`               |
| `cassette` | `k`, `ca`, `tape`  |

- The default is `digital`.
- `c` is not accepted because it could mean CD or cassette.
- Entries with no format, such as those from an older file, count as `digital`.
- Only `digital` albums are searched in MPD.

### Genres

- Several values are separated by commas: `indie rock, noise pop`.
- They are saved in lowercase, with duplicates removed.
- Spelling matters. `post-rock` and `post rock` are different tags.

### Countries

At the Countries prompt:

| You type                | Result                                                 |
|-------------------------|--------------------------------------------------------|
| Enter                   | Opens the fzf menu                                     |
| `s`                     | Skips, or keeps the current value                      |
| `jp, brazil`            | Codes or names are converted to codes                  |
| `-`                     | Clears the current value                               |

In the fzf menu, type part of a name or a code, press Tab to mark several countries, press Enter to confirm, or press Esc to cancel. fzf starts empty, so choosing again replaces the old value.

- The file stores only the ISO 3166-1 alpha-2 code, for example `JP, US`.
- Tables and summaries show the code with the name, such as `JP Japan`.
- Without fzf, you type codes or names instead.
- Common aliases work: `uk`, `usa`, `czech republic`, `turkey` and `ivory coast`.
- England, Scotland, Wales and Northern Ireland have no code of their own and are saved as `GB`.

### Symbols

- ♥ marks a favorite in the log.
- ★ marks a priority album on the wishlist.

The two symbols are different on purpose, so you don't mix them up.

### Date

Dates are saved as `YYYY-MM-DD`, with no time. Each entry has its own date. A repeat listen uses today's date automatically. In the normal list, the date is the album's first entry. Entries from the same day keep the order in which you added them. To backdate an entry, use `albumlog edit ID`.

## Typing at the prompts

Arrow keys, Home and End move the cursor, Backspace and Delete work anywhere in the line, and Up and Down recall earlier answers from the current run. This needs the `readline` module, which is included with Python on Linux and macOS.

## Data files

Files are stored in `~/.local/share/albumlog/`.

| File           | Content                         |
|----------------|---------------------------------|
| `log.tsv`      | Every time you logged an album  |
| `wishlist.tsv` | Albums you plan to listen to    |

Both are UTF-8 text with one tab-separated row per entry and a header row. In `log.tsv`, **one row is one listen**. The grouped list is built when the script runs, so the file keeps your complete history.

`log.tsv` columns:

```
date  artist  album  year  listen  favorite  format  genre  country
```

`wishlist.tsv` columns:

```
added  artist  album  priority
```

Example rows in `log.tsv` (the same album logged twice):

```
2026-11-17	Dinosaur Jr.	Dinosaur	1985	first	yes	vinyl	indie rock	US
2026-11-19	Dinosaur Jr.	Dinosaur	1985	last	yes	vinyl	indie rock	US
```

### Editing by hand

You can edit the files in any text editor. This is also how you correct a wrongly entered artist, album or year. Keep these rules:

- Keep the header row and separate every value with a single tab character.
- Use `yes` or `no` for `favorite` and `priority`.
- Use `first` or `last` for `listen`.
- Use one of `digital`, `vinyl`, `CD` or `cassette` for `format`. Common spellings such as `lp` or `cd` are corrected when the file is loaded.
- Write countries as uppercase codes: `JP, US`.
- The `year` column can be empty.
- Keep each entry on one line. When the script saves, it collapses tabs and line breaks inside values to single spaces.
- Entries of the same album are grouped by artist and album name, ignoring capitals. When you correct a name, change it on every row of that album.

### Safety and backups

- The script writes a temporary file and then replaces the original, so a crash cannot leave a half-written file.
- To back up, copy the folder:

```bash
cp -r ~/.local/share/albumlog ~/albumlog-backup
```

- Files can be kept in git or a synced folder, since they are plain text.

## Using a spreadsheet

There is no export command, because the data files are already spreadsheet-ready.

1. Open `log.tsv` or `wishlist.tsv` in LibreOffice Calc or Excel.
2. In the import dialog, choose **Tab** as the separator and **UTF-8** as the encoding.
3. Save the result as XLSX or CSV if you want.

## Command reference

```
albumlog [command] [options]
```

| Command               | Description                                              |
|-----------------------|----------------------------------------------------------|
| `add`                 | Log an album: pick a logged one with fzf, or Esc for new |
| `list`                | Browse your albums (the default command)                 |
| `edit ID`             | Edit an entry; album details apply to all its entries    |
| `fav ID`              | Toggle the favorite heart for the album                  |
| `rm ID`               | Remove an entry, or all entries of the album             |
| `play ID`             | Search and play a digital logged album in MPD            |
| `play pick [fav]`     | Play a random digital album, or a random digital favorite |
| `artists`             | Summary per artist                                       |
| `years`               | Summary per year                                         |
| `tags [kind]`         | Summary per `genre` (default), `country` or `format`     |
| `stats`               | Totals for the log and the wishlist (also `--stats`)     |
| `wish [command]`      | The wishlist: `list`, `add`, `edit`, `star`, `rm`, `done`, `pick`, `play` |

Run `albumlog -h` for the full help text, or `albumlog list -h` and `albumlog wish -h` for a single command.

## Limitations

- **IDs are row positions.** The `#` number is not saved in the file. It is counted each time the script runs, so it can change after a removal. For example, after `albumlog rm 3`, entries 4, 5 and 6 become 3, 4 and 5. Check the `#` column before using `fav`, `edit`, `rm` or `wish star`.
- **The list shows the first entry.** The `#` of an album is its first entry's number. Use `albumlog --all` to find the number of a specific listen.
- **Merging by renaming.** If you rename an album so that it matches another logged album, the two are listed as one.
- **Artist and album spelling.** A repeat is recognized by exact name (ignoring capitals), so a typo creates a separate album. Fix it in `log.tsv`.
- **No time of day.** Only the date is stored.
- **No rating and no notes.** This is intentional.
- **Single user.** There is no locking, so avoid running two write commands at the same moment.
- **Country list.** It follows ISO 3166-1 and has no entries for England, Scotland, Wales or Kosovo.
- **MPD matching depends on tags.** Badly tagged albums may be listed with a low match percentage or reported as not found.
- **Playing replaces the MPD queue.**

## Troubleshooting

| Problem                                   | What to do                                                                 |
|-------------------------------------------|----------------------------------------------------------------------------|
| `albumlog: command not found`             | Add `~/.local/bin` to your `PATH`, and check that the file is executable.  |
| `add` asks for artist and album instead of opening fzf | fzf is not installed, or the log is empty. Install fzf, or type the names. |
| I pressed Enter in fzf but got the new-album questions | Nothing matched your search, so it counts as Esc. Clear the search and pick a line. |
| Enter at the country prompt asks me to type instead of opening a menu | fzf is not installed. Type codes or names instead, or install fzf. |
| `unknown: ...` at the country prompt      | The name or code was not recognized. Use the fzf menu or a 2-letter code.  |
| An album is not recognized as a repeat    | Artist or album is spelled differently. Matching ignores capitals only. Fix the spelling in `log.tsv` or with `edit`. |
| An album shows `Logged 1` after logging twice | The two entries are spelled differently. Run `albumlog --all` to compare them. |
| Arrow keys print `^[[D`                   | The `readline` module is missing. It is loaded at the top of current versions of the script. |
| Table borders look misaligned             | Your terminal may draw ♥ or ★ wider than one cell. Change `HEART` or `STAR` at the top of the script to a plain character such as `*`. |
| `no entries`                              | The log is empty, or the filters match nothing. Remove a filter or add an entry. |
| Accents look wrong in a spreadsheet       | Choose UTF-8 as the file encoding when opening the file.                   |
| Wrong entry changed                       | IDs shift after a removal. Run `albumlog` again and check the `#` column.  |
| `MPD is not running on this machine`      | Start MPD, or set `MPD_HOST` and `MPD_PORT` to where it runs.              |
| `not found in the MPD database`           | The album is not in MPD, or its tags differ a lot. Update the MPD database (for example `mpc update`) or check the tags. |
| `is logged as vinyl; only digital albums are searched in MPD` | Only albums logged as digital are searched. Change the format with `albumlog edit ID` if you also own it digitally. |
| Folder shows a relative path              | MPD did not report its music directory. Set `MPD_MUSIC_DIR` to see full paths. |
