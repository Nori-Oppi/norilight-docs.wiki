Switching to Norishine from Apollo, Vibepollo or Sunshine, or running them side by side.

The Windows installer can replace Apollo or Vibepollo and copy its settings, apps and
paired devices, or keep both hosts installed.

| Installation choice | What happens |
| --- | --- |
| **Replace Apollo or Vibepollo** | Copies its configuration to Norishine and uninstalls the previous host. |
| **Keep both** | Leaves the existing host installed and uses port **48989** for Norishine. |
| **Uninstall Norishine later** | Keeps a configuration copy for migration back and preserves shared drivers when another host needs them. |

If another host (Apollo, Vibepollo, Sunshine) is listening on the default ports or its
service is running when Norishine starts, and no port is set in Norishine's settings,
Norishine uses port 48989 for that run (web UI at `https://localhost:48990`) and says so on
its home page. Nothing is saved: once the other host is gone, Norishine is back on the
default port at its next start. Clients that added the PC by address need `:48989`
meanwhile; set a fixed **Port** in the network settings to avoid the switch.

Replacement has been tested on one machine. Fresh installation, coexistence and
migration back still need broader validation. Read the [known limits](#known-limits) below before switching hosts.

## Importing in the setup wizard

When Apollo or Vibepollo is on the PC (installed, or its configuration left behind after
uninstalling), Norishine's [setup wizard](Norishine-Guide#first-start) offers to import its
settings and apps. Unlike the installer's replace option, it doesn't copy paired devices or
the sign-in, so devices pair with Norishine as a new host.

## What the installer does

When Apollo or Vibepollo is installed, the installer asks to replace it (recommended):
its settings, apps and paired devices are copied to Norishine and it is uninstalled.
Every uninstall of Norishine (upgrades too) keeps a copy of its configuration in that
host's config folder, so reinstalling Apollo or Vibepollo carries the settings back.
Otherwise (and for silent installs) both stay, and Norishine uses port 48989. Only
Norishine's `bin` folder (`norishine.cmd`) goes on the system `PATH`, and the leftover
`PATH` entries of a replaced Vibepollo are removed. See
[other-hosts.ps1](https://github.com/Nori-Oppi/Norishine/blob/master/src_assets/windows/misc/migration/other-hosts.ps1). Shared drivers: an existing SudoVDA
device is kept (its driver is only updated in place when ours is newer), ViGEmBus is kept
when 1.17 or later, and uninstalling does not offer to remove either while Apollo or
Vibepollo is installed.

## Another host on the same ports

- Apollo, Vibepollo or Sunshine installed (again) while Norishine is: when another
  program listens on the default ports, or such a host's service is running, and no port
  is set, Norishine uses port 48989 for that run and shows it on its home page. Nothing
  is saved, so it is back on the default port once the other host is gone. Clients that
  added the host by address need `:48989` meanwhile. If both start at boot and Norishine
  is first, the other host is the one that can't stream.
- Apollo's and Vibepollo's uninstallers delete a `SunshineSvc` service. When replacing
  them, the installer saves any Sunshine service that isn't theirs (start type, account,
  dependencies, recovery actions) and puts it back, started again if it was running, if
  the uninstaller removed it. A service that ran under a user account comes back as
  LocalSystem: set the account again in Services.

## Known limits

- The web UI password: Norishine stores it with a stronger hash (converted at the first
  sign-in), which Apollo and Vibepollo can't read. The copy carried back to them leaves
  the account out, so they ask for a new one when their web UI is first opened.
- Going back to a Norishine build from before the state split (M4): paired devices and the
  web UI account are in `config\state\` and the old file is `sunshine_state.json.v0.bak`.
  Rename it to `sunshine_state.json` first.
- NVIDIA only: the global-profile undo file is `%ProgramData%\Sunshine\nvprefs_undo.json`
  for Sunshine, Apollo, Vibepollo and Norishine alike.
