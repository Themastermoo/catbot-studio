# catbot-studio
The Comfyui and Voice Studio Expansion for Catbot all in one

**Catbot Studio** is an optional expansion for [Catbot](https://github.com/Themastermoo/catbot).
Once it's installed, a **Catbot | Studio** switch appears at the top of Catbot's sidebar. The
Studio is a tab inside Catbot's own window, with its own bot team led by the **Studio Producer**.
The team makes pictures, sound and video from start to finish, with ComfyUI doing the work
underneath, on this computer or in the cloud.

## Status

Just started. The design is settled in part; no Studio code is written yet. Catbot first needs its
**expansion host**: the place where the switch appears, Settings › Expansions to download and
check an expansion, and the check that an expansion works with the Catbot that's running.

## How it plugs into Catbot

- **A download, like game DLC.** Catbot comes without the Studio. The Studio is built and released
  here, separately, with its own version numbers.
- **Its own program.** The Studio's engine runs beside Catbot's server, which starts and stops it.
  Its screens are web pages that show in the Studio tab. Studio code is never compiled into
  Catbot's own programs.
- **Which Catbot it works with.** `expansion.toml` says which Catbot versions this Studio works
  with. If Catbot moves past that, Catbot switches the Studio off and says it needs an update,
  instead of letting it break.
- **Pinned to a Catbot release.** Where the Studio uses Catbot's code (the shared plug, Catbot's
  look), it depends on Catbot's repo at a release tag, so a Catbot change can't quietly break it.
  That dependency comes with the expansion host, the first Catbot release that has the plug.
- **Approvals and records stay in Catbot.** The Studio's tools go through Catbot's approval cards
  and audit log, the same in both tabs.

## Licence

Catbot Studio is licensed under the **GNU Affero General Public License, version 3 or later**
(`LICENSE`). Catbot itself is Apache-2.0. See `NOTICE`.
