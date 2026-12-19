# Alfred workflows

[Alfred](https://www.alfredapp.com/) workflows I wrote or keep up to date. Each one lives in its own repo; this page lists them and how to install them.

All of them need Alfred with the [Powerpack](https://www.alfredapp.com/powerpack/).

| Workflow | Keyword | What it does | Download |
|---|---|---|---|
| [Chrome Bookmarks](https://github.com/duanemay/alfred-workflow-chrome-bookmarks) | `bm` | Searches your Chrome bookmarks across every Chrome profile, with each profile's icon | [Chrome&nbsp;Bookmarks.alfredworkflow](https://github.com/duanemay/alfred-workflow-chrome-bookmarks/releases/latest/download/Chrome.Bookmarks.alfredworkflow) |
| [Currency Converter](https://github.com/duanemay/alfred3-workflow-CurrencyConvert) | `cy` | Converts about 150 currencies and the cryptocurrencies Coinbase lists; no API key needed | [Currency&nbsp;Converter.alfredworkflow](https://github.com/duanemay/alfred3-workflow-CurrencyConvert/releases/latest/download/Currency.Converter.alfredworkflow) |
| [EggTimer 2](https://github.com/duanemay/EggTimer2) | `timer` | Timers, alarms and repeating reminders with notifications | [EggTimer&nbsp;2.alfredworkflow](https://github.com/duanemay/EggTimer2/releases/latest/download/EggTimer.2.alfredworkflow) |

## Install

1. Download the workflow's `.alfredworkflow` file from the table above.
2. Double-click it. Alfred opens and asks you to import the workflow.

To update, download the newer file and double-click it again. Alfred offers to replace the old version and keeps your settings. Each repo's Releases page lists every version.

Chrome Bookmarks and Currency Converter run on `/usr/bin/python3`, which comes with Apple's Command Line Tools. If macOS asks to install them the first time you use the workflow, say yes, or run `xcode-select --install`.

### Build from source

To change a workflow, clone its repo. Chrome Bookmarks and Currency Converter have a `build.sh` that makes the `.alfredworkflow` file. For EggTimer 2, zip the folder yourself: `zip -qr ../EggTimer2.alfredworkflow . -x '.git/*'`.

## Credits

Currency Converter is a fork of [jin5354/alfred3-workflow-CurrencyConvert](https://github.com/jin5354/alfred3-workflow-CurrencyConvert). EggTimer 2 is a fork of Carl Smith's ([@CarlosNZ](https://github.com/CarlosNZ)) EggTimer, kept working on current Alfred.
