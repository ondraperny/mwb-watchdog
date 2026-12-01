# MWB Keepalive: technical details

Setup steps are in the [README](../README.md). MWB below means Mouse Without Borders.

## What the installer does

- compiles `mwb-keepalive.cs` into `%LOCALAPPDATA%\MWBKeepalive\MWBKeepalive.exe`, using the C# compiler that ships with Windows (.NET Framework 4.x), with the tray badge as its icon
- registers a scheduled task, **MWB Keepalive**, that starts it at logon and restarts it if it crashes (it falls back to the Startup folder if the task can't be created)
- adds a Start menu entry (`MWBKeepalive.exe --start`), which starts it or says it's already running
- registers it in Settings → Apps → Installed apps; Uninstall there runs `uninstall.ps1`, copied into the program folder
- makes the tray icon visible on the taskbar the first time
- prints this PC's name, IP and MAC address, and warns about PCs in the MWB layout that have no IP mapping

There is no automatic update: the installer builds whatever `mwb-keepalive.cs` is next to it. Running it again from a newer copy of the folder replaces the installed version, including *MWB Watchdog* (this program's name until version 1.1, whose log it keeps) and the older PowerShell-based version.

## From a terminal

| What | How |
|---|---|
| Current state | `"%LOCALAPPDATA%\MWBKeepalive\MWBKeepalive.exe" --status` |
| Reconnect now | `"%LOCALAPPDATA%\MWBKeepalive\MWBKeepalive.exe" --reconnect` |
| What it did | `%LOCALAPPDATA%\MWBKeepalive\keepalive.log` (only changes are logged) |
| Install or update without questions | `powershell -ExecutionPolicy Bypass -File files\install.ps1 -Yes` |
| Remove without the dialog | `powershell -File "%LOCALAPPDATA%\MWBKeepalive\uninstall.ps1" -Quiet` |

MWB Keepalive reads the list of PCs from MWB's settings, so when you add a PC, the existing PCs pick it up automatically.

## How it works

Every 2 seconds it looks at Windows' list of TCP connections for MWB's port and works out which PC each connection goes to: by the PC's IP mapping, by its name lookup (which also gives its IPv6 addresses), or by its network card's MAC address. If there's only one other PC, any MWB connection counts as that PC.

If a connection can't be matched to any PC, it leaves the PCs that have no connection of their own alone while that connection lasts, so it never resets a connection that may be working.

For each PC that is not connected:
1. It first gives MWB a few seconds to fix the drop itself, and leaves MWB alone while MWB is still dialing that PC.
2. It then knocks on that PC's MWB port. If there is no answer (the PC is off or asleep), it does nothing and knocks again 3 seconds later.
3. If the PC answers, it tells MWB to reconnect, which is the same thing the hotkey does.

MWB's reconnect resets all of its connections, so reconnects are rate-limited per PC: 15 s, 30 s, 60 s, 120 s, then 300 s if one doesn't stick. When this PC wakes from sleep, MWB Keepalive forces one reconnect, because MWB can wrongly believe its old connection is still alive.

It changes nothing in MWB's settings. It uses about 14 MB of memory (as shown in Task Manager) and about 0.1% of one CPU core.

## Tested (Windows 11)

- **Wi-Fi outage of several minutes** (PowerToys 0.100.2): MWB marked the link "Error" and did not retry. MWB Keepalive reconnected it 11 s after Wi-Fi returned.
- **Simulated sleep/wake** (0.100.2): MWB Keepalive forced a reconnect, and MWB was connected again 7 s later.
- **Manual reconnects** (hotkey or `--reconnect`): MWB Keepalive stays out of the way.
- **PowerToys 0.102.3101, with and without *Use Service*:** MWB connected over IPv6 although the PCs are mapped by IPv4; MWB Keepalive matched the connections to the right PC.

## PowerToys 0.102 and *Use Service*

PowerToys 0.102 stores the security key differently when *Use Service* is on, and doesn't convert a key saved by an older version. MWB then starts without a key and never connects (its service-side log says "Missing or unsupported encrypted pairing key prefix"). To fix it, on each PC: copy the security key, turn *Use Service* on, then under *Connect* enter the same key and the other PC's name. The same applies the other way round: after turning *Use Service* off, enter the key again. See [PowerToys issue #51971](https://github.com/microsoft/PowerToys/issues/51971).

## Limitations

- It relies on one PowerToys internal: the reconnect event the Reconnect hotkey uses. If a PowerToys update changes it, reconnects fail with an error in the log, and MWB behaves as it would without MWB Keepalive. (Up to version 1.1 it also asked MWB for its state over MWB's settings pipe; PowerToys 0.102 restricted that pipe to PowerToys Settings.)
- It can't see why a connection failed (for example a wrong security key), only that there is none.
- MWB's retry timings are hard-coded and can't be changed in its settings (checked in the PowerToys v0.100.2 source).
- Reconnecting isn't instant. MWB Keepalive waits about 5–10 seconds before stepping in, so MWB can fix quick drops itself. MWB's own reconnect then takes a few seconds; in testing it was about 8 s, mostly a slow name lookup through a VPN's DNS server.

## Making a release

The release zip is exactly the committed files (`.gitattributes` keeps CRLF line endings and leaves out git's own files). Bump the version in `mwb-keepalive.cs` (`AssemblyVersion`/`AssemblyFileVersion`) first, then:

```
git tag v1.1.0 && git push origin main v1.1.0
git archive --format=zip -o dist/MWB-Keepalive.zip v1.1.0
gh release create v1.1.0 dist/MWB-Keepalive.zip --title "MWB Keepalive 1.1.0" --notes "What changed"
```

The README links to `releases/latest/download/MWB-Keepalive.zip`, so it always serves the newest release.

## Credits

PowerToys and Mouse Without Borders are made by Microsoft and are open source (MIT license). MWB Keepalive talks to Mouse Without Borders through the same local channels PowerToys itself uses, worked out from the PowerToys source code. No PowerToys code is included.
