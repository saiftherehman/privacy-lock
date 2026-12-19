# Changelog

## 1.1.1 (2026-12-19)

- Linux: the installer and "Turn off" also remove the polkit file under its
  early name (`io.github.privacylock.policy`), so an upgraded machine does
  not keep two policies for the same helpers.

## 1.1.0 (2026-12-19)

- Added a logo (`common/icons/privacy-lock-symbolic.svg`): a padlock with a
  camera lens for a keyhole and a mic grille. Linux uses it for the app
  launcher entry and notifications; it also heads the README.
- Linux top bar: four state icons drawn from the logo replace the stock
  system icons. Open shackle: nothing blocked. Capped lens: camera
  blocked. Mic slots closed into one: microphone blocked.
- Windows and macOS installers now install exact package versions from
  `requirements.txt`, prebuilt wheels only, instead of the latest release
  of each.
- Linux menu: the per-login marker and single-instance lock fall back to
  `/run/user/<uid>` instead of the shared `/tmp` when `XDG_RUNTIME_DIR` is
  not set.
- Docs: status marks are plain words and checkboxes; the Linux test
  checklist is generic (no machine-specific paths, times or user ids).

## 1.0.1 (2026-11-14)

- Linux: locking the mic no longer takes the speakers with it. PipeWire hid
  the whole sound card while a capture node was inaccessible; the capture
  nodes are now removed instead, and recreated on unlock.
- Added `docs/security-review.md`.

## 1.0.0 (2026-10-31)

- First version: PIN-protected camera and microphone blocking for Linux,
  tested on Ubuntu 26.04 GNOME Wayland. Windows and macOS versions written,
  not yet run on those systems.
