# Alfred workflows

[Alfred](https://www.alfredapp.com/) workflows I wrote or keep up to date. Each one lives in its own repo; this page lists them and how to install them.

All of them need Alfred with the [Powerpack](https://www.alfredapp.com/powerpack/).

| Workflow | Keyword | What it does |
|---|---|---|
| [Chrome Bookmarks](https://github.com/duanemay/alfred-workflow-chrome-bookmarks) | `bm` | Searches your Chrome bookmarks across every Chrome profile, with each profile's icon |
| [Currency Converter](https://github.com/duanemay/alfred3-workflow-CurrencyConvert) | `cy` | Converts about 150 currencies and the cryptocurrencies Coinbase lists; no API key needed |
| [EggTimer 2](https://github.com/duanemay/EggTimer2) | `timer` | Timers, alarms and repeating reminders with notifications |

## Install

Chrome Bookmarks and Currency Converter need `/usr/bin/python3`, which comes with Apple's Command Line Tools (`xcode-select --install`). Each has a build script:

```bash
git clone https://github.com/duanemay/alfred-workflow-chrome-bookmarks.git
cd alfred-workflow-chrome-bookmarks
./build.sh
open "Chrome Bookmarks.alfredworkflow"
```

```bash
git clone https://github.com/duanemay/alfred3-workflow-CurrencyConvert.git
cd alfred3-workflow-CurrencyConvert
./build.sh
open "Currency Converter.alfredworkflow"
```

EggTimer 2 has no build script. An `.alfredworkflow` file is a zip of the workflow folder, so:

```bash
git clone https://github.com/duanemay/EggTimer2.git
cd EggTimer2
zip -qr ../EggTimer2.alfredworkflow . -x '.git/*'
open ../EggTimer2.alfredworkflow
```

Alfred opens and asks you to import the workflow. To update one later, `git pull` in its folder and run the same steps again; Alfred offers to replace the old version and keeps your settings.

## Credits

Currency Converter is a fork of [jin5354/alfred3-workflow-CurrencyConvert](https://github.com/jin5354/alfred3-workflow-CurrencyConvert). EggTimer 2 is a fork of Carl Smith's ([@CarlosNZ](https://github.com/CarlosNZ)) EggTimer, kept working on current Alfred.
