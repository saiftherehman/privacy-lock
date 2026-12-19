# Development

## Status (2026-10-31)

| Platform | State |
|---|---|
| Linux | Feature-complete per [design.md](design.md). Tested on Ubuntu 26.04 GNOME Wayland (checklist below). Since the last test: the rules moved into the shared core, plus support for other distributions, desktops, PulseAudio, OpenRC and MIPI cameras. Needs a reinstall and a re-run of the checklist. |
| Windows | Written ([windows.md](windows.md)), lint-clean, shared parts unit-tested. Not yet run on Windows. |
| macOS | Written ([macos.md](macos.md)), best effort only (see the limit there), lint-clean, shared parts unit-tested. Not yet run on a Mac. |

## Layout

```text
common/   the rules (privacy_lock_core.py) and what Windows and macOS share:
          request handling, menu logic, command line
linux/    engine, GTK indicator, polkit helpers, systemd and OpenRC services
windows/  service (SYSTEM), notification-area menu, installer
macos/    LaunchDaemon (root), menu-bar app, CoreAudio/CoreMediaIO bindings, installer
tests/    unit tests for common/ (python3 -m unittest discover tests)
```

Every platform engine is a `Platform` subclass that blocks devices, checks
the account and the password, and reads PINs; `privacy_lock_core.Engine`
does everything else. Change a rule in `design.md` and `privacy_lock_core.py`,
and all three platforms follow.

Next steps, in order:

1. Linux: finish the restart and Forgot PIN tests below with the installed
   version, then reinstall (`sudo ./linux/install.sh`) and re-run the
   checklist on the new code.
2. Windows: install and run the Windows checklist.
3. macOS: install and run the macOS checklist.
4. Linux on other distributions (Fedora, Arch, KDE, OpenRC) in VMs.

## Automated tests

```bash
python3 -m unittest discover -b tests
```

`tests/test_core.py` runs every rule (PIN, lockout, modes, restart, login,
Forgot PIN, Turn off) against a fake platform in a temporary folder.
`tests/test_shared.py` covers the Windows / macOS request handling (allow-list,
bad input) and the menu flows (PIN before password, lockout, cancelling).

## Linux test checklist

Run after every change, on a real machine, in a real terminal (`sudo` needs a
TTY). `[x]` = passed on Ubuntu 26.04, 2026-10-31.

**Install**
- [x] `sudo ./install.sh` prints `OK: this computer is password protected.`
- [x] Indicator appears in the top bar; status notification shows right away.
- [x] Upgrading from the first version moves old `/etc` blocks to `/run`.

**Blocking**
- [x] `camera off`: `uvcvideo` unloaded, `/dev/video*` gone, `modprobe uvcvideo`
  as user → `Operation not permitted`, PipeWire lists no camera.
- [x] `mic off`: `arecord -D hw:0,0` → `Permission denied`, PipeWire lists no
  source, `/dev/snd/pcmC0D0c` is `c---------` with no ACL.
- [x] `privacy-lock status` reports leaks if any node is still accessible.

**Unblocking**
- [x] PIN unblock from the indicator: camera opens, mic records, PipeWire lists
  both, capture switch back on.
- [x] Restart-only block refuses the PIN (exit 5), unit-tested.
- [x] 5 wrong PINs → 1-hour lockout; right PIN refused during it; works again
  after it, unit-tested and done by hand.
- [x] Restart after lockout, while blocked: block camera and mic (`pin`
  mode), enter 5 wrong PINs, restart. Before login the boot service logs
  `Kept blocked until login: camera, mic`; after login the login service logs
  `Unblocked after login of <user>: camera, mic`. Both devices work and the
  lockout is cleared. To check the order, compare
  `journalctl -b -u privacy-lock-boot -u privacy-lock-login -o short-precise`
  with `journalctl -b -u systemd-logind | grep "New session"`. (Don't use a
  text console to check the login screen: logging in there counts as a login
  and lifts the block.)
  - [x] Block/unblock from the menu accepts the right PIN after the restart.
  - [x] "Camera and Microphone unblocked" notification shown once after login.
- [x] Restart during the lockout with a state file in the previous version's
  format: same result as above, and the right PIN is accepted afterwards.
- [ ] Restart while PIN-blocked, **no** lockout. After login:
  - the journal (command above) shows `Kept blocked (PIN to unblock): camera,
    mic` before the login and no `Unblocked after login` line;
  - `privacy-lock status` shows both `OFF (unlock: PIN)`; `uvcvideo` is not
    loaded, there is no `/dev/video*`, and the capture nodes are gone;
  - no "unblocked" notification; the login status notice says both blocked;
  - the PIN from the menu unblocks both; camera gives a frame, mic records.
- [ ] Restart with a restart-only block: lifted after login, as before.

**Indicator**
- [x] No Quit item; killing it → back within ~2 s (`Restart=always`).
- [x] Status notification at login and at screen unlock.
- [x] Change PIN from the menu (old PIN + new PIN twice → PIN checked → password
  dialog).
- [ ] Forgot PIN while something is blocked: explanation shown, no password
  dialog; `sudo privacy-lock reset-pin` refused the same way.
- [ ] Forgot PIN with nothing blocked: new PIN twice → password dialog → the
  new PIN works, the old one is refused. Engine logic is unit-tested.
- [ ] Wrong PIN in any menu action: error shown, **no** password dialog.
- [ ] Turn off from the menu (do it last, it uninstalls).

**Password checks**
- [x] Autologin detection for GDM, LightDM, SDDM, ignoring commented lines,
  unit-tested.
- [ ] On an account without a password: setup / unblock / change refused with
  the warning; blocking still works.

**After the shared-core update (reinstall first)**
- [ ] `privacy-lock status` and `--json` unchanged; menu looks the same.
- [ ] Block / unblock camera and mic from the menu and the terminal.
- [ ] Restart with a PIN block and with a restart-only block; journal now says
  `Unblocked after login of <user>: ...` (user name instead of uid).
- [ ] Wrong PIN, lockout, Forgot PIN, Change PIN behave as before.

**Other distributions and desktops (VMs)**
- [ ] Fedora GNOME, Arch KDE, Debian XFCE: install, block, unblock, restart.
- [ ] KDE / XFCE / Cinnamon: status notice after screen unlock.
- [ ] PulseAudio system: mic block drops a running recording.
- [ ] Gentoo or Artix with OpenRC + elogind: boot service runs before the
  display manager; restart-only block lifted at login; menu comes back after
  being killed.
- [ ] Laptop with an IPU6 camera: no app can open it while blocked.

## Windows test checklist

Not run yet. On a Windows 10 and a Windows 11 machine, Python from python.org
for all users:

**Install**
- [ ] `install.ps1` refuses a per-user Python; with an all-users Python it
  prints `OK: this computer is password protected.`
- [ ] Task `\privacy-lock\privacy-lock-service` runs as SYSTEM; the lock icon
  appears and the status notification shows.
- [ ] `privacy-lock status` works from a normal (not admin) terminal.

**Blocking**
- [ ] Block camera: Camera app and a browser lose the picture at once;
  Device Manager shows the camera disabled; Settings > Privacy > Camera is
  off and cannot be turned on without admin rights.
- [ ] Block mic: Voice Recorder stops; Sound settings show no input; speakers
  still play.
- [ ] USB webcam or headset plugged in while blocked: disabled within ~5 s.
- [ ] A device disabled by hand before blocking stays disabled after unblocking.

**Unblocking and PIN**
- [ ] PIN, then the Windows Security dialog; wrong password refused; wrong PIN
  never shows the dialog.
- [ ] 5 wrong PINs → lockout; blocking still works with only the password.
- [ ] Forgot PIN refused while blocked, works while not.

**Restart**
- [ ] PIN block survives Restart; restart-only block stays at the sign-in
  screen and is lifted after signing in; notification shown once.
- [ ] Restart-only block after *Shut down* with Fast Startup stays (documented).
- [ ] Killing the service: back within a minute, and it does not count as a
  restart (restart-only block stays).
- [ ] Remote Desktop sign-in does not lift a restart-only block.

**Menu**
- [ ] Killing the menu: back within a few seconds; only one icon per session.
- [ ] Status notification after unlocking the screen.
- [ ] Turn off: everything enabled again, task, `Run` entry, `PATH` entry and
  both folders gone (do it last).

**Password checks**
- [ ] Account without a password, `AutoAdminLogon=1`, Sysinternals Autologon,
  UAC set to never notify: each one reported by `privacy-lock check`.

## macOS test checklist

Not run yet. On an Apple silicon and an Intel Mac, with `/usr/bin/python3`:

- [ ] `sudo ./install.sh` refuses Homebrew Python; installs, prints the check
  and the limit note; icon in the menu bar.
- [ ] Block camera: FaceTime / Photo Booth / a browser lose the picture within
  a second, each time they try again; a notification says an app was stopped.
  Check `/Library/Logs/privacy-lock.log` for which services were ended.
- [ ] Block mic: inputs muted at volume 0 in Sound settings and kept there;
  on macOS 14+ a recording app is ended; unblocking puts the volume back.
- [ ] PIN before password, lockout, Forgot PIN, Change PIN as on Linux.
- [ ] Restart: PIN block stays; restart-only block lifted only after logging
  in; notification once.
- [ ] Killing the menu: launchd brings it back.
- [ ] Automatic login and an account without password are reported by
  `privacy-lock check`.
- [ ] Turn off removes everything, including the daemon.



## Known gaps

- Linux: the `NOPASSWD` check flags *any* `NOPASSWD` rule, even a harmless
  one for a single command.
- Linux: `libayatana-appindicator` prints a deprecation warning; consider
  `libayatana-appindicator-glib` or a StatusNotifierItem over D-Bus.
- Linux: no runit / s6 services.
- Windows and macOS: never run yet (see the checklists and the open points
  in [windows.md](windows.md) and [macos.md](macos.md)).
- macOS: a block stops apps quickly but cannot keep them from opening the
  device; this is a macOS limit.

## Conventions

- Each platform lives in its own top-level folder (`linux/`, `windows/`,
  `macos/`) and must implement [design.md](design.md) exactly; behavior
  changes go into `design.md` first, then into `common/privacy_lock_core.py`
  with a test.
- No em dashes in code, comments or docs.
- User-facing wording (menu items, notifications, warnings) is shared across
  platforms: copy it from `design.md`, or better, use the strings in
  `common/`.
- Privileged code stays small; the indicator never runs with privileges.
- Commit messages and documentation describe the change only.

## Useful commands (Linux)

```bash
privacy-lock status --json                       # state as JSON
systemctl --user status privacy-lock-tray        # indicator service
journalctl --user -u privacy-lock-tray -b        # indicator log
systemctl status privacy-lock-boot               # boot service
pkaction --action-id io.github.saiftherehman.privacylock.pin --verbose
ls -l /dev/video* /dev/snd/pcm*c; getfacl /dev/snd/pcmC0D0c
```

## Updating the Python packages (Windows and macOS)

`windows/requirements.txt` and `macos/requirements.txt` pin exact versions.
To update, check each package on PyPI, make sure a wheel exists for every
Python version a line covers (the installers pass `--only-binary :all:`),
then run `pip-audit -r <file>` against each tier.

Pillow 11.3.0 and 12.3.0 (the Python 3.9 and 3.10 tiers) have known
advisories, all in image file readers and writers. Privacy Lock only draws
its tray icons in memory and never opens an image file, so none of them
apply. Pillow 13 fixes them but needs Python 3.11.
