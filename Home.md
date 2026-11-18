# albumlog

A small offline album log for the terminal, like a personal, private anti-RateYourMusic. It keeps two plain text files:

- **The log:** albums you listened to, with year, first or last listen, favorite, format, genres, countries and a note.
- **The wishlist:** albums you plan to listen to, with an optional priority star and a note.

There is no account, no network access and no database. Everything is stored in tab-separated text files that you can read, edit and back up yourself.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Adding an album](#adding-an-album)
- [Browsing the log](#browsing-the-log)
- [Summaries and stats](#summaries-and-stats)
- [The wishlist](#the-wishlist)
- [Fields in detail](#fields-in-detail)
- [Data files](#data-files)
- [Using a spreadsheet](#using-a-spreadsheet)
- [Command reference](#command-reference)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Features

- Log albums with artist, album, year, listen type, favorite, format, genres, countries, note and date.
- Boxed, paged tables that you can sort and filter from the keyboard.
- Fuzzy country picker with fzf. The file stores only ISO 3166-1 alpha-2 codes.
- A separate wishlist with a priority star, a random pick and a one-step move into the log.
- Summaries per artist, year, genre, country and format, plus a `stats` overview.
- Plain text storage, safe writes and no dependencies besides Python.

## Requirements

- Python 3.8 or newer. It uses only the standard library.
- Optional: [fzf](https://github.com/junegunn/fzf), for the country menu.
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
sudo apt install fzf     # Debian, Ubuntu
brew install fzf         # macOS
```

The data folder, `~/.local/share/albumlog/`, is created the first time you save something.

## Quick start

```bash
albumlog add          # log an album you listened to
albumlog              # browse the log
albumlog stats        # totals for the log and the wishlist
albumlog wish add     # add an album to the wishlist
albumlog wish pick    # pick something to listen to
albumlog wish done 3  # move wishlist entry 3 into the log
```

Running `albumlog` with no command is the same as `albumlog list`.

## Adding an album

`albumlog add` asks for each field in this order. The text in brackets is the default, so you can press Enter to accept it.

| Prompt        | Required | Notes                                                  |
|---------------|----------|--------------------------------------------------------|
| Artist        | yes      |                                                        |
| Album         | yes      |                                                        |
| Year          | yes      | Release year, between 1000 and next year.              |
| Listen        | yes      | `f` for first, `l` for last. Skipped for repeat albums.|
| Favorite?     | yes      | `y` or `n`. The default is `n`.                        |
| Format        | yes      | `digital` by default. See [Format](#format).           |
| Genres        | no       | Comma-separated.                                       |
| Countries     | no       | Press `y` for the fzf menu, or type codes or names.    |
| Note          | no       | Free text.                                             |
| Date          | yes      | `YYYY-MM-DD`. The default is today.                    |

### Repeat albums

If the same artist and album are already in the log (matching ignores capitals), the script:

- does not ask first or last, and saves the entry as a **last** listen,
- prefills the year, format, genres and countries from the earlier entry, so you can press Enter through them.

A record of the first listen and a later one are two separate entries.

### Editing and removing

```bash
albumlog edit 12     # asks the same questions, with current values as defaults
albumlog fav 12      # toggle the favorite heart
albumlog rm 12       # remove, after a confirmation
```

While editing, Enter keeps the current value. For optional fields (genres, countries and note), type `-` to clear the value.

## Browsing the log

```bash
albumlog                         # everything, newest first
albumlog -f                      # favorites only
albumlog -F vinyl                # only entries heard on vinyl
albumlog -l first                # only first listens
albumlog -t "indie rock"         # only entries with that genre
albumlog -c japan -s year        # only that country, sorted by year
albumlog -g dinosaur             # text search
albumlog -n 15                   # 15 rows per page
```

Filters can be combined, for example `albumlog -f -F vinyl -c jp`.

| Option             | Meaning                                                              |
|--------------------|----------------------------------------------------------------------|
| `-s`, `--sort`     | `date` (default), `artist`, `album`, `year` or `fav`                 |
| `-r`, `--reverse`  | Reverse the order                                                    |
| `-f`               | Favorites only                                                       |
| `-l`               | `first` or `last` listens only                                       |
| `-F`               | One format: digital, vinyl, CD or cassette                           |
| `-t`               | One genre. It must match a whole tag, so `rock` does not match `post-rock`. |
| `-c`               | One country, as a code or a name (`jp` or `japan`)                   |
| `-g`               | Search artist, album, year, format, genres, countries and note       |
| `-n`               | Rows per page. The default fits the terminal.                        |
| `--no-page`        | Print everything once, without the navigation prompt                 |

### Navigation keys

In a terminal, the list is paged. At the prompt, type one of:

| Key          | Action                  |
|--------------|-------------------------|
| `n` or Enter | Next page               |
| `p`          | Previous page           |
| `d`          | Sort by date            |
| `f`          | Favorites first         |
| `a`          | Sort by artist          |
| `b`          | Sort by album           |
| `y`          | Sort by year            |
| `r`          | Reverse the current order |
| `q`          | Quit                    |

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
- **Listens:** the number of entries.
- **♥:** distinct albums with at least one favorite entry.

### `stats`

`albumlog stats` (or `albumlog --stats`) prints two boxes.

- **Log:** entries, distinct albums, artists, favorite albums, first and last listens, albums per format, earliest and latest entry, top genre and top country.
- **Wishlist:** albums waiting, priority albums, the oldest one waiting, and how many wishlist albums are already in your log.

## The wishlist

The wishlist is for albums you plan to hear. It is a separate file, with its own commands under `wish`.

```bash
albumlog wish                    # show the wishlist (same as wish list)
albumlog wish add                # artist, album, priority, optional note
albumlog wish -p                 # priority albums only
albumlog wish -s priority        # priority first
albumlog wish -g keyword         # search artist, album and note
albumlog wish star 3             # toggle the ★ on entry 3
albumlog wish edit 3             # edit entry 3
albumlog wish rm 3               # remove entry 3
albumlog wish pick               # pick a random album
albumlog wish pick -p            # pick among priority albums only
albumlog wish done 3             # you listened to it: move it into the log
```

How it works:

- **Date added:** it is saved automatically and never asked. The default order is oldest first, so the list works like a queue.
- **`wish add` checks:** an album already on the wishlist is refused. An album already in your log shows its last date and asks you to confirm.
- **`wish done`:** it opens the normal `add` questions with artist, album and note prefilled. It saves the entry in the log first, then removes it from the wishlist, so an interruption cannot lose it.
- **Sort values:** `-s` accepts `added`, `priority`, `artist` and `album`.

## Fields in detail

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

### Genres

- Several values are separated by commas: `indie rock, noise pop`.
- They are saved in lowercase, with duplicates removed.
- Spelling matters. `post-rock` and `post rock` are different tags.

### Countries

At the Countries prompt:

| You type                | Result                                                 |
|-------------------------|--------------------------------------------------------|
| `y`                     | Opens the fzf menu                                     |
| `jp, brazil`            | Codes or names are converted to codes                  |
| `-`                     | Clears the current value                               |
| Enter                   | Skips, or keeps the current value                      |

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

Dates are saved as `YYYY-MM-DD`, with no time. Entries from the same day keep the order in which you added them.

## Data files

Files are stored in `~/.local/share/albumlog/`.

| File           | Content                      |
|----------------|------------------------------|
| `log.tsv`      | Albums you listened to       |
| `wishlist.tsv` | Albums you plan to listen to |

Both are UTF-8 text with one tab-separated row per entry and a header row.

`log.tsv` columns:

```
date  artist  album  year  listen  favorite  format  genre  country  note
```

`wishlist.tsv` columns:

```
added  artist  album  priority  note
```

Example row in `log.tsv`:

```
2026-11-18	Dinosaur Jr.	Dinosaur	1985	first	yes	vinyl	indie rock, noise pop	US	Great debut
```

### Editing by hand

You can edit the files in any text editor. Keep these rules:

- Keep the header row and separate every value with a single tab character.
- Use `yes` or `no` for `favorite` and `priority`.
- Use `first` or `last` for `listen`.
- Use one of `digital`, `vinyl`, `CD` or `cassette` for `format`. Common spellings such as `lp` or `cd` are corrected when the file is loaded.
- Write countries as uppercase codes: `JP, US`.
- Keep each entry on one line. When the script saves, it collapses tabs and line breaks inside values to single spaces.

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

| Command               | Description                                             |
|-----------------------|---------------------------------------------------------|
| `add`                 | Add an entry to the log                                 |
| `list`                | Browse the log (the default command)                    |
| `edit ID`             | Edit an entry                                           |
| `fav ID`              | Toggle the favorite heart                               |
| `rm ID`               | Remove an entry after confirmation                      |
| `artists`             | Summary per artist                                      |
| `years`               | Summary per year                                        |
| `tags [kind]`         | Summary per `genre` (default), `country` or `format`    |
| `stats`               | Totals for the log and the wishlist (also `--stats`)    |
| `wish [command]`      | The wishlist: `list`, `add`, `edit`, `star`, `rm`, `done`, `pick` |

Run `albumlog -h` for the full help text, or `albumlog list -h` and `albumlog wish -h` for a single command.

## Limitations

- **IDs are row positions.** The `#` number is not saved in the file. It is counted each time the script runs, so it can change after a removal. For example, after `albumlog rm 3`, entries 4, 5 and 6 become 3, 4 and 5. Check the `#` column before using `fav`, `edit`, `rm` or `wish star`.
- **No time of day.** Only the date is stored.
- **No rating.** This is intentional.
- **Single user.** There is no locking, so avoid running two write commands at the same moment.
- **Country list.** It follows ISO 3166-1 and has no entries for England, Scotland, Wales or Kosovo.

## Troubleshooting

| Problem                                   | What to do                                                                 |
|-------------------------------------------|----------------------------------------------------------------------------|
| `albumlog: command not found`             | Add `~/.local/bin` to your `PATH`, and check that the file is executable.  |
| `y` at the country prompt shows no menu   | fzf is not installed. Type codes or names instead, or install fzf.         |
| `unknown: ...` at the country prompt      | The name or code was not recognized. Use the fzf menu or a 2-letter code.  |
| Table borders look misaligned             | Your terminal may draw ♥ or ★ wider than one cell. Change `HEART` or `STAR` at the top of the script to a plain character such as `*`. |
| `no entries`                              | The log is empty, or the filters match nothing. Remove a filter or add an entry. |
| Accents look wrong in a spreadsheet       | Choose UTF-8 as the file encoding when opening the file.                   |
| Wrong entry changed                       | IDs shift after a removal. Run `albumlog` again and check the `#` column.  |
