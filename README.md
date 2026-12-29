# nattop-blood

[nattop](https://github.com/adelmonte/nattop), the process and system monitor for the terminal,
rewritten in [Blood](https://github.com/anomalyco/blood). It has the same tabs, keys, mouse, options
and config file (`~/.config/nattop/config.toml`), and draws the same screens.

```sh
blood build nattop.main -o ./nattop
./nattop
./nattop --demo     # made-up data; nothing is read from or sent to real processes
```

Linux only.

## Compared with the original

Measured on one laptop with about 75 processes, in a 180×50 terminal, refreshing every second, both
running at the same time for 11 seconds a tab.

| | nattop | nattop-blood |
|---|---|---|
| CPU, Processes tab | 1.8–2.0% | 0.5–0.6% |
| CPU, Disk tab | 1.8% | 0.5% |
| CPU, System tab | 2.0% | 1.8% |
| CPU, 10 refreshes a second | 13% | 3.4% |
| Memory (RSS) | 11.5 MB | 3.9 MB |
| First table on screen | 93–129 ms | 16–23 ms |
| Key to screen, median | 1.2 ms | 0.6 ms |
| Key to screen, worst, System tab | 5 ms | 49 ms |
| Program | 3.7 MB | 1.3 MB |

Much of this comes from working differently, which the original could do too: files in `/proc` stay
open between rounds, only what's on screen is measured, and the program sleeps until there's
something to do. How much is due to the language hasn't been measured.

Everything runs on one thread, so a slow sensor holds up the keys while it's read. That's the worst
case on the System tab.

## Differences

- There's no `--verbose` and no log file. Problems with the config are shown on screen.
- A small second process gives the terminal back if nattop crashes or is killed, and then shows the
  error. It uses about 0.2 MB and sleeps the whole time.
- The selected row stays on its process as soon as the sort order changes, and popups fit in very
  small windows.

## Working on it

`blood check`, `blood lint` and `blood test`. The tests draw every tab and popup at several sizes with
the demo's data.
