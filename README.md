# my-say

Speaks a short text aloud, at a set volume, for scripts and jobs. Installed as
`say`, ahead of Apple's `/usr/bin/say` in `PATH`, so one call works on a Mac
and on Linux:

    say "backup done"                 # at CHANGE_VOLUME_TO (80%), the volume put back after
    say --volume 40 "backup done"     # at 40%
    say -n "backup done"              # at whatever the volume is; nothing touched
    say -f "disk full"                # even when the output is muted: unmuted, then muted again
    tail -n 50 mail | say --filter-from --filter-say   # "You've got mail from: Jane", then each 'SAY: ...' line
    say --run-tests                   # the built-in tests: stubs only, nothing is spoken

`say -h` has every option. `say -v` is the volume, where Apple's `-v` is the
voice; given a word, it says where Apple's voice option is. To keep Apple's
`say` at the prompt, alias it there: `alias say=/usr/bin/say`.

## Install

Copy `my-say` as `say` into a directory ahead of `/usr/bin` in `PATH`:

    install -m 755 my-say /usr/local/bin/say

## On a Mac

Nothing to set up. It speaks through Apple's `/usr/bin/say` (the text on its
stdin, so a text starting with `-` is spoken, never read as an option), and
sets the output volume and mute with `osascript`. An output with no volume of
its own (some HDMI or USB devices) is left as it is, and `-V` says so.

## On Linux

Nothing to set up either, once `flite` is installed (`apt install flite`,
`pacman -S flite`): with no `/usr/bin/say` there, it speaks through
`/usr/bin/flite -t`. The volume is set with ALSA's `amixer` when
`alsa-utils` is there, on card `AMIXER_CARD` (0):

- `OUTPUT_AUDIO_CONTROL` (`Speaker`) gets the volume while speaking -- set it
  to `Master` where the card has no `Speaker`; a missing control is left
  alone, the text still spoken, and `-V` names it;
- `PCM_OUTPUT_AUDIO_CONTROL` (`PCM`) gets `CHANGE_PCM_VOLUME_TO` or `SAY_PCM`,
  and 100% with `--volume`;
- `--force` also sets `FORCE_AUDIO_CONTROL` (`Master`) to
  `FORCED_MASTER_VOLUME` (100), unmuted.

Without `amixer`, the text is spoken at the volume it finds. Every control set
is put back as it was afterwards -- each channel of a stereo control to its own
level and switch -- on an error, on Ctrl-C and on a closed stdout too.

## Settings

The programs are picked by what is there, in this order, each a config key:
`SAY_BIN` (`/usr/bin/say`), else `FLITE_BIN` (`/usr/bin/flite`) to speak;
`OSASCRIPT_BIN`, else `AMIXER_BIN` for the volume. `say --create-config`
prints every key with its default. Without a config file the defaults apply.

The config is searched, first found: `$MY_SAY_CONFIG`, `--config <FILE>`, a
site's `CONFIG_SEARCH_DIR` as `my-say.conf` then `my-say` -- with its
`.GLOBAL` twin there read first -- `~/.my-say.conf`, `/etc/my-say.conf`,
`/usr/local/etc/my-say.conf`. A site names its `CONFIG_SEARCH_DIR` in
`/LINKS/default/site.conf` (a `KEY="value"` line); without that file the step
is left out.

- **Volume**: `--volume` (`40` or `40%`) wins over `$SAY_VOL`, which wins over
  `CHANGE_VOLUME_TO`. `-n` touches no volume at all; with `VOLUME_CHANGES=""`
  only `-v` and `-f` do (`-f` then only unmutes).
- **One at a time, also from stdin**: a `--from-stdin` run lets the lock go
  while it waits for its next line, so another `say` speaks meanwhile.
- **Muted**: a muted output speaks nothing (exit 0), unless `--force`.
- **Flag files**: `FLAG_FILE_Q` there -- nothing at all; `FLAG_FILE_S` there
  -- the text is printed and logged, not spoken. Their default is
  `my-say.QUIET` and `my-say.SILENT` in the site's `CONFIG_SEARCH_DIR`, else
  in `/etc`.
- **Log**: every text spoken or printed goes to syslog with the tag `say`.
- **One at a time**: `LOCK_DIR` (`/tmp/my-say.lock`) holds the run that
  speaks; another waits up to `LOCK_WAIT_SECONDS` (120), then fails. A lock
  whose process is gone is taken over.

## Learned

### 2026-11-19 23:30  #FROM:man say (macOS 26.5.1)
- `-f file`: "If file is - or neither this parameter nor a message is
  specified, read from standard input." `-v voice` is the voice, `-o` the
  output file.

### 2026-11-19 23:30  #FROM:osacompile (macOS 26.5.1)
- `set volume output volume N without output muted`, `... with output muted`
  and `get volume settings` compile; `output volume` and `output muted` of the
  settings read back as `83|false` (read, nothing set).

### 2026-11-19 23:30  #FROM:the `say` script this replaces (a hand-written file dated 2025-05-29, in no repository)
- It rendered with `/usr/bin/flite` and played with `afplay`, so it could
  speak neither on a Mac (no flite) nor on Linux (no afplay); its volume went
  through a helper script no machine had.
- Its interface is kept: `--volume/-v`, `--no-volume/-n`, `--force/-f`,
  `--from-stdin`, `--filter-say`, `--filter-from`, `SAY_VOL`, `SAY_PCM`, the
  QUIET/SILENT flag files, the syslog tag, and its config keys. Changed: an
  `$SAY_VOL` no longer beats `--volume` (its help said both ways), a muted
  output needs `--force`, and `--from-stdin` pauses `PAUSE_SECONDS` (1), not 5.
