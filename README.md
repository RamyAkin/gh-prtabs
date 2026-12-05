# gh-prtabs

A [GitHub CLI](https://cli.github.com) extension for [prtabs](https://github.com/RamyAkin/prtabs): it shows which of your pull requests to other people's projects are waiting on you.

```bash
gh extension install RamyAkin/gh-prtabs
```

```bash
gh prtabs --demo
```

`--demo` uses made-up PRs. Drop it to see your own:

```bash
gh prtabs
```

To check every day at a set time (launchd on macOS; on Linux it prints a cron line):

```bash
gh prtabs install --at 09:00
```

`gh prtabs uninstall` removes the daily check. Every other option is in the [prtabs README](https://github.com/RamyAkin/prtabs#readme).

On first run the extension downloads the tagged prtabs release it is pinned to, through `gh`, into `~/.local/share/gh-prtabs/`. It needs Python 3.9 or newer. `gh extension upgrade prtabs` moves it to the next release.

MIT
