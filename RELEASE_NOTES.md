# DIALZAP release notes

> Zap'em: a sysop types /ZAP name, and strange things happen on that caller's screen
>
> By Marc (Dialsoft) and Claude (Anthropic AI). Original Zap'em 1.0 to 1.8 by Richard Iglar.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALZAP\DIALZAP.RLN.

## v2.0.1 (2026-12-25) Zap'em is back

> The 1997 classic, rebuilt for The Major BBS v10

New
- **Runs on The Major BBS v10**, with a Windows installer and uninstaller.
- **Free, no activation code.** The demo mode and its limits are gone.
- **Three new zaps**: FIRE (the screen burns), MATRIX (green rain) and GHOST
  (somebody types on the caller's keyboard, your words or ours). RANDOM picks
  a zap for you.
- **/ZAP SET** changes 16 settings live, each with an explanation. No restart.
- **/ZAP WHO** shows who is zapped, by whom, and for how long. **/UNZAP ALL**
  lets everybody go. **/ZAP FILES** lists the files you can use.
- When the time is up, you choose: disconnect the caller, as always, or give
  the prompt back (HANGUP).
- A key that protects callers from being zapped (IMMUNE). Sysops have it.
- After a zap the caller is told that it was only a trick and that nothing
  happened to the computer.

Better
- Every zap is redrawn: a marquee with running lights, a format with a
  progress bar, smooth bands of color. Only what changes is sent, so a slow
  line no longer falls behind.
- FLASH and STROBE stay at three flashes a second unless you change it, for
  people with photosensitive epilepsy.
- The caller stays in the same place, and gets the prompt back exactly there.
- User-IDs with spaces work, and a full name wins over the start of a name.
- ANSI files of any length work with FILE. They used to be cut off.

Fixed
- **Security:** FILE and SCROLL opened any file name that was typed, so
  anyone with the ZAP key could read files on the BBS computer. Files now
  come from the DIALZAP\ART folder only.
- A % in a file or a message could crash the BBS.
- MAXHANG 0 means no time limit, as the help always said. It disconnected
  the caller at once.
- Two callers with a scroller each saw the same text.
- Channel numbers above 127 are safe on every compiler.
- Someone in a file transfer, a game or an editor can't be zapped any more.
  It broke what they were doing.

Upgrading from Zap'em 1.8
- Setup keeps your keys, command names, time limit and other options. The
  texts are new.
- Files for FILE and SCROLL must be copied to DIALZAP\ART.

Not tested yet
- This version passed its tests on a stand-in BBS but has not run on a live
  board.
