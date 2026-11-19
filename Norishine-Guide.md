Norishine is the host: it runs on the gaming PC and streams it to Norilight, Moonlight,
Artemis and other compatible clients. First time? Start with the [Setup Guide](Setup-Guide).

* [Getting started](#getting-started)
* [First start](#first-start)
* [Host controls in Norilight](#host-controls-in-norilight)
* [Pairing](#pairing)
* [Devices and permissions](#devices-and-permissions)
* [Apps](#apps)
* [Settings](#settings)
* [Tuning](#tuning)
* [Troubleshooting](#troubleshooting)
* [Resetting Norishine](#resetting-norishine)
* [Forgot the password](#forgot-the-password)
* [Updating](#updating)
* [Coming from another host](Coming-from-Another-Host)
* [Settings reference](https://github.com/Nori-Oppi/Norishine/blob/master/docs/SETTINGS.md)

***

## Getting started

1. **Install on your host PC.** Download the Windows x64 installer from the
   [nightly release](https://github.com/Nori-Oppi/Norishine/releases/tag/nightly).
   Nightlies are unsigned development builds; there is no stable release yet.
2. **Set up the host.** Open Norishine's local web UI (<https://localhost:47990>), create
   your sign-in and follow the [setup wizard](#first-start), which also pairs your first
   device.
3. **Start streaming.** Pick Desktop or an app in your client. Norishine's SudoVDA
   integration provides virtual displays that can follow the client.

## First start

The first time the web UI opens (and after a [reset](#resetting-norishine)), it asks for the
account you'll sign in with, then runs a short setup wizard. Each step can be skipped, and
everything can be changed later in Settings and on the Devices page.

1. **Import** (only when Apollo or Vibepollo is on this PC, installed or left behind after
   uninstalling): copies its settings and apps, including app covers. Paired devices, its
   sign-in and its identity are not copied, so devices pair with Norishine as a new host.
   The previous `sunshine.conf` and `apps.json` are kept as `*.before-import`. **Start
   fresh** skips it. The installer's own replace option still carries everything over, as
   described under [Coming from another host](Coming-from-Another-Host).
2. **Name**: what devices show for this PC. Leave it empty for the PC's own name.
3. **Display**: **A virtual display** gives every stream its own screen matching the device,
   and leaves your monitors alone (the **Stream to a virtual display** setting).
   **One of my monitors** streams a real monitor instead.
4. **Encoder**: checks which hardware encoder works and which formats it can send (H.264,
   HEVC, AV1, HDR). **No working encoder found** usually means an outdated GPU driver;
   update it and press **Check again**.
5. **First device**: start pairing in the client (in Norilight, click the PC); the request
   appears here. Enter the PIN the client shows and press **Pair**, then choose what it may
   do (see [Devices and permissions](#devices-and-permissions)) and its
   [host management](#host-controls-in-norilight) access. **Later** skips this; pair from the
   Pairing page any time.

**Finish** restarts the host when a choice needs it. **Skip setup** leaves the wizard at any
step and keeps what was already saved.

## Host controls in Norilight

[Norilight](https://github.com/Nori-Oppi/Norilight) can show the host's status, change its
settings, restart it, and manage its apps, paired devices and displays. It signs in with
the certificate from pairing, so it never needs the web UI password.

1. In the host's web UI, open **Devices**, edit your Norilight device, and under
   **Host management** choose **View** (look only) or **Manage** (change things too).
   Manage is full control of the PC, because app and device commands run on it.
2. In Norilight, click the gear on the host's tile (or right-click the host) and choose
   **Host settings** or **Manage host**.

A device can't change its own permissions. Settings with lists or scripts are changed in
the web UI.

## Pairing

Pairing lets a device stream from this PC. Afterwards, choose what it may do (see
[Devices and permissions](#devices-and-permissions)). Only pair devices you control: a
paired device can get full control of this PC if you allow it.

**PIN shown on the device** (Moonlight, Norilight and most clients): in the client, add
this PC and start pairing. The request shows up on the **Pairing** page within a few
seconds; type the 4-digit PIN the client shows, optionally give the device a name, and
press **Pair**. **Set permissions** then opens the new device. If several devices ask at
once, pick the right one; the ✕ turns a request down.

**One-time PIN (Artemis only)**: pick a passphrase of at least 4 letters or digits and press
**Make a PIN**. Enter the PIN and passphrase in Artemis, or scan the code with it. The PIN
works for 3 minutes. If the address in the code is wrong (for example when the web UI is
opened through another name), change it under the code.

## Devices and permissions

The **Devices** page lists paired devices; click one to change it. The first device you
pair may start apps and send input. Devices paired later are **Watch only** (they join
streams others started, without input) until you allow more; starting an app from them
answers "Permission denied" until then.

**What it can do** sets the usual combinations in one click:

| Choice | Means |
| --- | --- |
| Watch only | Joins streams others started. No input. |
| Play | Starts apps. Controller and touch input. |
| Full control | Starts apps. All input and the clipboard. |

**Fine-tune** has the individual parts, and opens by itself when a device has a mix that
isn't one of the three:

- **Streaming**: Nothing (can't see or start apps), See apps (lists them, can't stream),
  Watch (joins streams others started), Start apps (starts and stops apps).
- **Input it may send**: controller, keyboard, mouse, touch and pen, each on or off.
- **Extras**: *Send clipboard* (paste from the device into this PC), *Read clipboard* (copy
  from this PC to the device), *Run server commands* (the commands listed under
  Settings › Commands).

**Host management** is for Norilight: it lets the device see (**View**: status, settings,
apps, devices and displays) or change (**Manage**: settings, apps and paired devices; end
streams; restart the host) this host without the web UI password. App and device commands
run on this PC, so only give Manage to devices you trust like this account.

**Display**: *Display mode for this device* replaces the resolution the device asks for, as
width x height x refresh rate (for example `1920x1080x60`); leave it empty to use the
device's. *Always create virtual display* gives this device its own screen every time.
*Enable legacy ordering* sorts the app list for older clients; turn it off if the device
shows app names wrongly.

**Commands** run on this PC when the device connects and disconnects (and allow apps' client
commands for it). Turn them off to skip both.

**Unpair** removes a device; it has to pair again to stream. A running stream continues
until it ends, so disconnect it first to stop it now. **Unpair all** is at the bottom of the
list.

## Apps

**Apps** are what clients can start on this PC; clients see changes the next time they
refresh their list, and the list is read again when a stream ends. Click an app to edit it.
**Launch** starts it on the PC without a stream. Drag the handle, or use **⋯ › Move up /
Move down**, to change the order clients show; **Alphabetize** sorts by name. **⋯** also has
**Export for Artemis** (a launcher file) and **Delete** (nothing is removed from the PC).
Saving a change reloads the list, which closes a running app.

In the editor:

- **Command**: the program to start. Leave it empty to stream the desktop. Put quotes around
  a path with spaces. **Working directory** is the folder it starts in; **Output log file**
  is where its output goes (optional).
- **Image**: a PNG file on this PC, shown as the app's picture. **Find cover** downloads one.
- **Run as administrator**, the gamepad type and how long to wait when closing.
- **Commands before and after**: run before the app starts and after it ends. If one fails,
  the app doesn't start. **Resume and pause commands** run when the first device connects and
  the last one disconnects. **Background commands** start with the app and keep running.
- Hover a switch's name for what it does. **Environment variables** (at the bottom) lists
  what commands and the app receive.

## Settings

Every setting is explained in [Settings](https://github.com/Nori-Oppi/Norishine/blob/master/docs/SETTINGS.md); hover a setting's name in the web UI
for the same text. Search (press `/`) covers all settings, advanced ones too. **Show advanced
settings** adds the rarely needed ones to each page, and shows each setting's name in
`sunshine.conf` on hover. Pages under **Expert** are for working around specific problems.
Encoder settings, error correction and the bitrate limits take effect as soon as they're
saved, also in streams that are running: the picture pauses for a moment while the encoder
starts again, and nobody has to reconnect. Most other changes take effect after the host
restarts: **Save and restart** does both, **Save only** keeps them for the next restart.
Ctrl+S saves.

## Tuning

Each stream's bitrate and error correction follow the network by themselves, for every
client (**Adapt to the network**, Settings, Network and pairing; on by default). After a
few streams the host may recommend encoder settings at the top of Settings, under **Recommended**:
**Apply** changes them, **Undo** puts the earlier values back. Norilight's Tuning goal also
picks the encoder preset for its own streams. Details in [AUTOTUNE.md](https://github.com/Nori-Oppi/Norishine/blob/master/docs/AUTOTUNE.md).

## Encoder test

**Test encoder** (Settings, under **Optimise**, and in the setup wizard's encoder step)
finds the best encoder preset for this PC. A moving test picture covers the screen for
about ten seconds while the host encodes it with each preset, from the fastest to the
highest quality it would recommend. The table shows the time each one needs per frame (95 %
of frames were faster). The pick is the highest-quality preset that stays well within a
frame at 60 fps (under 6.7 ms), so streams keep up with room to spare. **Apply** saves it;
**Undo** under **Recommended** puts the earlier preset back. It takes effect at once.

The test can't run during a stream, and streams can't start while it runs. Norilight runs
the same test from a host's **Optimise** page (with the **Change Host Settings** permission),
together with its own test streams; see [Norilight's guide](Norilight-Guide#optimise).

## Troubleshooting

- **Close the running app**: when a client says an app is still running. Streams of it end.
- **Restart Norishine**: streams on this host stop while it restarts.
- **Forget display changes** (Windows): when Norishine keeps trying to put back display
  settings it changed for a stream. Your displays aren't changed now; set them in Windows
  yourself if needed.
- **Quit Norishine**: stops the host. Start it again from the Start menu, or restart the
  Norishine service.
- **Reset Norishine**: starts over with the setup wizard; see
  [Resetting Norishine](#resetting-norishine).

The log below shows what the host did; filter it, search it, or copy and download it for a
bug report.

## Resetting Norishine

**Troubleshooting › Reset Norishine** starts over, for example when settings are in a state
that's hard to undo one by one. After you confirm, the host restarts, moves its files to a
backup while it's stopped, and opens the [setup wizard](#first-start). Streams end.
`norishine --reset`, in a Command Prompt opened as administrator, does the same: it stops the
Norishine service, moves the files and starts the service again. Paired clients can't start
a reset, whatever their permissions.

Nothing is deleted. These move to `Norishine-backup-<date>-<time>` in the config folder
(`C:\Program Files\Norishine\config` when installed), in the same places they had there:

| What | Files |
| --- | --- |
| Settings | `sunshine.conf`, with its `.bak` and `.before-import` copies |
| Apps | `apps.json` (and its copies), and app covers in `covers` |
| Paired devices, host identity, sign-in | `state` (or `sunshine_state.json`), `credentials\cacert.pem` and `cakey.pem` |
| Tuning recommendations, signed-in sessions | `state` |

The log and display-restore files stay. Because the host's identity and the paired devices
go with the backup, every device has to pair again; clients see a new host (remove the old
entry in the client). Files kept elsewhere through custom paths in the settings are renamed
next to where they are, to `<name>.backup-<date>-<time>`.

To undo a reset, quit Norishine (or stop the Norishine service), move everything in the
backup folder back into the config folder, replacing what's there, and start it again.
The log names each file it moved, on lines starting with `Reset:`.

## Forgot the password

Changing the sign-in (account menu › **Change password**) signs everyone out. If you forgot
it: on the host PC, open a Command Prompt as administrator, run
`norishine --creds <username> <password>`, then restart Norishine.

## Updating

**From the web UI or a client.** When a newer version is out, the home page shows it with
an **Update** button. This works from any device that can open the web UI, so you don't
need to be at the PC. The host downloads the installer, checks it against the checksum
GitHub publishes, and installs it. Streams end while the host restarts, which takes about a
minute (Norilight waits and starts the stream again by itself); the page follows along and
says when the new version is running. Afterwards the
service is started again even if the installer failed, and the home page says what went
wrong (details in `config\updates\update.log` in the install folder). Clients with
**Change** host management permission can start an update too (`POST /api/v1/update`).

Nightlies are offered only with **Tell me about beta versions** on (Settings, General).
Updating from here needs a host installed with the installer, from a version that has
this feature; development builds and older installs show a **Download** link instead, so
install the next version by hand once.

**By hand.** Download the latest installer from the
[nightly release](https://github.com/Nori-Oppi/Norishine/releases/tag/nightly) and run it
over the installed version; settings, sign-in and paired devices are kept. The nightly is
rebuilt when `master` changes; check its commit when you're looking for a specific change.

Windows x64 is the developed and tested target. The Linux and macOS source is kept but
isn't verified here.
