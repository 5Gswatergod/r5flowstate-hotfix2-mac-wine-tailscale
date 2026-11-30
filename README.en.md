# Run R5Flowstate Hotfix2 on an Apple Silicon Mac with Wine and connect from Windows over Tailscale

[繁體中文](README.md) · **English**

This guide runs the R5Flowstate 2.0 Hotfix2 dedicated server on a Mac and the matching S30 client on Windows. The Mac runs the Windows x64 server with Wine and Rosetta, without a Windows VM. Both machines join the same Tailscale network and use **UDP 37015** for the game.

The setup was tested on November 29, 2026, on an M3 Max Mac with macOS 26.6.2 and Wine Devel 11.21. At 20, 60, and 120 Hz, the Windows client joined the Firing Range and moved the character in-game.

## 1. Get the files and match the versions

| Where | What you need |
|---|---|
| Mac | Apple Silicon, an active macOS desktop login, Tailscale, Rosetta, Wine Devel 11.21, and `r5f-dedi-2.0-hotfix2.zip` |
| Windows | Tailscale, R5Flowstate Launcher 0.1.66, the R5Flowstate 2.0 (S30) client, and a game account that can sign in |
| Game version on both machines | `v3.0.1.28`, build `R5pc_r5-301_J28_CL11570498_FSv30_1_2026_09_16_17_18` |

Allow about 15 GB on the Mac for the archive, extracted server, Wine, and logs. The base S30 content takes about 35 GB on Windows. Use the Launcher's estimate for download and temporary disk space.

On Windows, download `R5FlowstateSetup.exe` from the release page. Open the Launcher, choose **R5F 2.0**, and install it in its own game directory. Note the full path to the folder containing `r5apex_dx12.exe`. Season 21 can stay installed alongside it. The S21 client timed out in the Hotfix2 test, so use the S30 build listed above. [Launcher 0.1.66 release](https://github.com/R5Flowstate/launcher/releases/tag/launcher-v0.1.66) · [R5Flowstate 2.0 and Season 21 release notes](https://github.com/R5Flowstate/launcher/releases/tag/launcher-v0.1.65)

Copy `r5f-dedi-2.0-hotfix2.zip` into the Mac's Downloads folder. Use an external drive, an existing file share, or SSH as described in the next section.

## 2. Set up Tailscale

1. Install and sign in to Tailscale on both machines. Check that they are connected to the same tailnet. [Tailscale downloads](https://tailscale.com/download)
2. Find the **Mac's Tailscale IPv4 address** in the Mac's Tailscale menu or on the Machines page in the admin console. If the Tailscale CLI is installed on the Mac, you can also run `tailscale ip -4`. Keep this `100.x.x.x` address handy and enter the same value on both machines when prompted. [Tailscale CLI reference](https://tailscale.com/docs/reference/tailscale-cli)
3. Check that Windows can reach the Mac. Once `tailscale ping` returns a `pong`, use an actual game connection to verify UDP 37015.

   ```powershell
   $MacIp = (Read-Host 'Enter the Mac Tailscale IPv4 address').Trim()
   tailscale status
   tailscale ping $MacIp
   Find-NetRoute -RemoteIPAddress $MacIp | Select-Object InterfaceAlias, DestinationPrefix
   ```

   `Find-NetRoute` should show `Tailscale` under `InterfaceAlias`. A `tailscale ping` response can show either a direct or a relayed connection. [Tailscale CLI reference](https://tailscale.com/docs/reference/tailscale-cli)

If your tailnet has a custom access policy, ask the administrator to allow **UDP 37015** from Windows to the Mac. The game connects privately over the tailnet, so router port forwarding is unnecessary. [Tailscale access rules](https://tailscale.com/docs/features/access-control/grants)

If the ZIP is still on Windows and you have already set up and verified SSH remote login on the Mac, run this in the same PowerShell window. Enter the ZIP's full path and the Mac account name when prompted. The file will go into that account's Downloads folder.

```powershell
$ZipPath = (Read-Host 'Enter the full path to the Hotfix2 ZIP').Trim().Trim('"')
$MacUser = (Read-Host 'Enter the local macOS account name').Trim()
scp.exe $ZipPath "${MacUser}@${MacIp}:Downloads/"
```

## 3. Install Rosetta and Wine and extract Hotfix2 on the Mac

Run the Mac commands under a user account that is logged in to the macOS desktop. If you do not have Rosetta yet, run the command below in Terminal and follow the prompts. [Apple's Rosetta instructions](https://support.apple.com/en-us/102527)

```sh
softwareupdate --install-rosetta
```

Set up a directory for the server. This guide uses `~/Games/R5Flowstate-Server` under the current Mac account's home directory. You can set `R5F_ROOT` to another location. Enter the Tailscale IPv4 address from the previous section. Run this block again when starting a new Terminal session to set the variables.

```sh
export R5F_ROOT="$HOME/Games/R5Flowstate-Server"
printf 'Enter the Mac Tailscale IPv4 address (100.x.x.x)\n'
IFS= read -r R5F_MAC_IP
export R5F_MAC_IP
mkdir -p "$R5F_ROOT/wine" "$R5F_ROOT/server"
```

Download the tested x86_64 Wine Devel 11.21 release, verify its SHA-256, and extract it. [Wine Devel 11.21 for macOS](https://github.com/Gcenx/macOS_Wine_builds/releases/tag/11.21)

```sh
wine_archive="$R5F_ROOT/wine-devel-11.21-osx64.tar.xz"
curl -fL --retry 3 \
  'https://github.com/Gcenx/macOS_Wine_builds/releases/download/11.21/wine-devel-11.21-osx64.tar.xz' \
  -o "$wine_archive" && \
printf '%s  %s\n' '9909b486657e10ab66c7279371ae1f990345b596b3b1b3a0cf21f28af24fa0ce' "$wine_archive" | \
  /usr/bin/shasum -a 256 -c - && \
/usr/bin/tar -xJf "$wine_archive" -C "$R5F_ROOT/wine"
```

Verify the Hotfix2 ZIP before extracting it. The command below reads it from the current account's Downloads folder. If yours is elsewhere, set `dedi_archive` to the ZIP's full path. This SHA-256 matched on the original Windows file and the Mac copy used in the test.

```sh
dedi_archive="$HOME/Downloads/r5f-dedi-2.0-hotfix2.zip"
printf '%s  %s\n' '3d686fcc5f6ab7a93c8e52837246e5f256d87e987d7eeee9e221994b7e97e3db' "$dedi_archive" | \
  /usr/bin/shasum -a 256 -c - && \
/usr/bin/ditto -x -k "$dedi_archive" "$R5F_ROOT/server"
```

Check that the first command prints `wine-11.21`, that `ls` finds `r5apex_ds.exe`, and that the last two lines match the build and version in section 1.

```sh
"$R5F_ROOT/wine/Wine Devel.app/Contents/Resources/wine/bin/wine" --version
ls -l "$R5F_ROOT/server/r5apex_ds.exe"
cat "$R5F_ROOT/server/build.txt" "$R5F_ROOT/server/gameversion.txt"
```

## 4. Create the Mac launch scripts

Paste the next two blocks into **Mac Terminal** in order. The first script calls the Wine executable from the server directory and uses a dedicated `WINEPREFIX`. Set both `+net_public_adr` and `+hostip` to the Mac's Tailscale IPv4 address, and use the same address in the Windows `connect` command. This fixed a connection authentication failure in the test, where the server had used its loopback address.

```sh
cat > "$R5F_ROOT/run-playable.sh" <<'SH'
#!/bin/sh
set -eu

root=$(CDPATH= cd -P "$(/usr/bin/dirname "$0")" && /bin/pwd)
rate=$1
mac_ip=$2

case "$rate" in
  20) set -- +bridge_netmode 0 ;;
  60|120) set -- +bridge_netmode 1 +bridge_tickrate "$rate" ;;
  *) exit 64 ;;
esac

cd "$root/server"
wine="$root/wine/Wine Devel.app/Contents/Resources/wine/bin/wine"
export WINEPREFIX="$root/gui-prefix"
export WINEDEBUG=fixme-all
export WINEDLLOVERRIDES='mscoree,mshtml='

exec "$wine" ./r5apex_ds.exe -dedicated -port 37015 -maxplayers 60 \
  +sv_allowSendTableTransmitToClients 1 +stringtable_compress 1 "$@" \
  +spire_host_visibility 0 +net_public_adr "$mac_ip" +hostip "$mac_ip" \
  +sdk_pak_load_flowstate 0 +timeout_during_load 600 \
  +launchplaylist survival_firingrange +map mp_rr_canyonlands_staging_mu1
SH
```

The second script loads the job in the logged-in user's macOS GUI session. This is the launch method used in testing. To run it over an existing SSH connection, first sign in to the Mac desktop as the same user, then run the script under that account. [Apple's guide to per-user launch agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)

```sh
cat > "$R5F_ROOT/launch-playable.sh" <<'SH'
#!/bin/sh
set -eu

root=$(CDPATH= cd -P "$(/usr/bin/dirname "$0")" && /bin/pwd)
label=local.r5flowstate.hotfix2
domain="gui/$(/usr/bin/id -u)"

if [ "$#" -ne 2 ]; then
  printf 'Run sh launch-playable.sh 20|60|120 MAC_TAILSCALE_IPV4\n' >&2
  exit 64
fi

rate=$1
mac_ip=$2
case "$rate" in
  20|60|120) ;;
  *) printf 'Use a tick rate of 20, 60, or 120.\n' >&2; exit 64 ;;
esac

if ! printf '%s\n' "$mac_ip" | /usr/bin/awk -F '[.]' '
  NF == 4 && $0 ~ /^[0-9.]+$/ && $1 == 100 && $2 >= 64 && $2 <= 127 &&
    $3 != "" && $3 <= 255 && $4 != "" && $4 <= 255 { valid = 1 }
  END { exit !(NR == 1 && valid) }
'; then
  printf 'Enter the Mac Tailscale IPv4 address.\n' >&2
  exit 64
fi

if ! test -x "$root/wine/Wine Devel.app/Contents/Resources/wine/bin/wine" ||
   ! test -f "$root/server/r5apex_ds.exe"; then
  printf 'Extract Wine and the Hotfix2 server first.\n' >&2
  exit 66
fi

if ! /bin/launchctl print "$domain" >/dev/null 2>&1; then
  printf 'Sign in to the Mac desktop with this account first.\n' >&2
  exit 69
fi

if /bin/launchctl print "$domain/$label" >/dev/null 2>&1; then
  printf 'The job is already loaded. Use the stop command in this guide first.\n' >&2
  exit 69
fi

if /usr/sbin/lsof -nP -iUDP:37015; then
  printf 'UDP 37015 is already in use. Check which process owns it.\n' >&2
  exit 69
fi

/bin/sh -n "$root/run-playable.sh"
xml_root=$(printf '%s' "$root" | /usr/bin/sed -e 's/&/\&amp;/g' -e 's/</\&lt;/g' -e 's/>/\&gt;/g')
plist="$root/playable-$rate.plist"

cat > "$plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
  <key>Label</key><string>$label</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>$xml_root/run-playable.sh</string>
    <string>$rate</string>
    <string>$mac_ip</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>StandardOutPath</key><string>$xml_root/playable-$rate.stdout.log</string>
  <key>StandardErrorPath</key><string>$xml_root/playable-$rate.stderr.log</string>
</dict>
</plist>
PLIST

/usr/bin/plutil -lint "$plist"
/bin/launchctl bootstrap "$domain" "$plist"
SH
```

## 5. Start the Mac server at 20 Hz

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 20 "$R5F_MAC_IP"
```

Give the server a few tens of seconds. Check that `launchctl` reports the job as `running` and that `lsof` shows `r5apex_ds` using UDP 37015. Creating the Wine prefix and loading the first map can take longer.

```sh
/bin/launchctl print "gui/$(id -u)/local.r5flowstate.hotfix2"
/usr/sbin/lsof -nP -iUDP:37015
```

## 6. Connect from Windows and test character movement

Check that the Launcher has installed the S30 client and platform content. If you need to sign in, complete the normal sign-in on Windows, then close the game. Paste the entire block into **Windows PowerShell**. Enter the full game path from the Launcher and the Mac's Tailscale IPv4 address. Start with `$Rate = 20`.

```powershell
$ErrorActionPreference = 'Stop'
$GameRoot = (Read-Host 'Enter the full path to the S30 game folder').Trim().Trim('"')
$MacIp = (Read-Host 'Enter the Mac Tailscale IPv4 address').Trim()
$Rate = 20

if ($Rate -notin @(20, 60, 120)) { throw 'Use a tick rate of 20, 60, or 120.' }

$state = Get-Content -LiteralPath (Join-Path $GameRoot 'INSTALL_STATE.json') -Raw | ConvertFrom-Json
if ($state.client_ready -ne $true -or $state.platform_ready -ne $true) {
    throw 'Finish installing the R5F 2.0 client and platform content in the Launcher.'
}

$build = (Get-Content -LiteralPath (Join-Path $GameRoot 'build.txt') -TotalCount 1).Trim()
$version = (Get-Content -LiteralPath (Join-Path $GameRoot 'gameversion.txt') -TotalCount 1).Trim()
if ($build -ne 'R5pc_r5-301_J28_CL11570498_FSv30_1_2026_09_16_17_18' -or $version -ne 'v3.0.1.28') {
    throw "The client reports $version / $build. Install the S30 build that matches this Hotfix2 server."
}

$client = Join-Path $GameRoot 'r5apex_dx12.exe'
if (-not (Test-Path -LiteralPath $client -PathType Leaf) -or
    -not (Test-Path -LiteralPath (Join-Path $GameRoot 'client_s30.dll') -PathType Leaf)) {
    throw 'The S30 DX12 client files used in this guide were not found.'
}
if (Get-Process -Name r5apex,r5apex_dx12 -ErrorAction SilentlyContinue) {
    throw 'Close the existing game window before running this block.'
}

$clientFlags = @(
    '-nodiscord', '-allowmultiple', '-novid', '-hd_textures', '0',
    '+timeout_during_load', '600', '-language', 'english', '+miles_language', 'english',
    '+cl_local_match_tickrate', [string]$Rate, '-windowed', '-width', '1280', '-height', '720',
    '+connect', "${MacIp}:37015"
)
Start-Process -FilePath $client -WorkingDirectory $GameRoot -ArgumentList $clientFlags
```

Wait for the first-person view and the player HUD. The first load took about one to two minutes in testing. Hold **W** for roughly three seconds and check that the character walks from spawn toward the exit. You can also use **A** and **D** to strafe. Confirm that the character's position actually changes. The 60 and 120 Hz tests used a physical keyboard on Windows.

In **Mac Terminal**, check the latest server log for `[TICK-HEALTH]`. Look for `1 client(s)` and compare the measured ticks/s with the target. The FPS displayed in the game HUD is the Windows rendering frame rate. Use the Mac log for the server tick rate.

```sh
logs="$R5F_ROOT/server/platform/logs/server"
latest=$(/bin/ls -t "$logs" | /usr/bin/head -n 1)
/usr/bin/grep -aF '[TICK-HEALTH]' "$logs/$latest/warning.log" | /usr/bin/tail -n 10
```

## 7. Test 60 Hz, then 120 Hz

For each change, exit the game on Windows, then stop the previous server job on the Mac. When `lsof` returns no output, the port is free.

```sh
/bin/launchctl bootout "gui/$(id -u)/local.r5flowstate.hotfix2"
/usr/sbin/lsof -nP -iUDP:37015
```

Start the 60 Hz server and wait for it to listen on UDP 37015 again. Back on Windows, set `$Rate` to `60` in section 6 and rerun the entire block. Join, move the character, and check `[TICK-HEALTH]` on the Mac.

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 60 "$R5F_MAC_IP"
```

After the 60 Hz test, exit the game, stop the Mac job, and confirm the port is free. Start the 120 Hz server, set the Windows `$Rate` to `120`, then reconnect, move the character, and check the log.

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 120 "$R5F_MAC_IP"
```

| Target | Mac server flags | Firing Range result on Windows | Mac samples with one player |
|---|---|---|---|
| 20 Hz | `+bridge_netmode 0` | Joined, moved forward, and strafed | 20.0–20.1 ticks/s |
| 60 Hz | `+bridge_netmode 1 +bridge_tickrate 60` | Joined and walked from spawn toward the exit | 59.8–60.0 ticks/s |
| 120 Hz | `+bridge_netmode 1 +bridge_tickrate 120` | Joined and walked out of the spawn tunnel into the outdoor range | 114.4–120.1 ticks/s |

At 120 Hz, one 10-second sample dropped to 114.4 ticks/s before recovering to about 120. The results cover short, single-player Firing Range sessions. Multiplayer capacity and sustained load are still unverified.

## 8. Troubleshooting and daily operation

| Symptom | What to check |
|---|---|
| Wine cannot be found or exits immediately | Run `--version` with the full path from section 3 and check Wine and Rosetta. The script uses `Contents/Resources/wine/bin/wine` so the dedicated server receives the launch arguments. |
| `launchctl` cannot find the GUI domain | Log in to the Mac desktop and run the script as that account. Launching Wine directly from an SSH-only session crashed in testing. The GUI job from section 4 started successfully. |
| UDP 37015 is already in use | Use `lsof` to identify the process. If it belongs to the previous server job, stop that job with `bootout` and wait for the port to clear. |
| Tailscale returns `pong` but the game times out | Check that the Mac is listening on UDP 37015, the tailnet policy allows game traffic, the macOS firewall allows incoming connections for Wine, and the builds match. [Apple's macOS firewall guide](https://support.apple.com/en-us/guide/mac-help/mh34041/mac) |
| Server authentication fails or the log shows a loopback address | Make sure `+hostip`, `+net_public_adr`, and Windows `+connect` all use the same Mac Tailscale IPv4 address. If the address changes, restart the Mac server with the new address and reconnect. |
| The map stalls or the client disconnects during loading | Check the logs on both machines. Confirm Windows receives the map selected on the server and the Mac `warning.log` shows a connected player. Allow one to two minutes for the first load. |

Check the Mac launch output for the selected tick rate. This example uses 120 Hz.

```sh
tail -n 60 "$R5F_ROOT/playable-120.stdout.log" "$R5F_ROOT/playable-120.stderr.log"
```

The Windows client log is under `platform\logs\client_s30` in the game directory. Run the following to look for `CONNACCEPT` and the Firing Range or lobby map name.

```powershell
$log = Get-ChildItem -LiteralPath (Join-Path $GameRoot 'platform\logs\client_s30') -Filter '*.log' -File |
    Sort-Object CreationTime -Descending | Select-Object -First 1
if ($log) {
    Select-String -LiteralPath $log.FullName -Pattern 'CONNACCEPT|mp_rr_canyonlands_staging_mu1|mp_lobby|timed out' |
        Select-Object -Last 15
}
```

Keep the Mac awake and logged in while playing. Use the `bootout` command in section 7 to stop the server. After logging out or restarting the Mac, log in to the desktop and use the command in section 5 with the tick rate you want.

## 9. Dedicated server lobby and map changes

The Mac can keep serving the selected game mode and map. Both `start_server.bat` and `start_server_120hz.bat` shipped in the Hotfix2 ZIP start with `survival_dev` on `mp_lobby`. Here `mp_lobby` is the engine map name.

With this Hotfix2 build, **Return to Lobby** disconnects the Windows client from the remote server and takes it back to its own menu. The map picker under **Play** or **Create** in that lobby starts a local match on Windows. The server operator controls the map on the Mac. See section 10 for live map changes within the same game mode. [Official R5Flowstate hosting guide](https://r5flowstate.org/host/)

To use the lobby settings shipped with Hotfix2, stop the Mac job as described in section 7. Open `$R5F_ROOT/run-playable.sh` and replace the last line of its launch command with the flags below. Start the server again at the desired tick rate. You can also use that line to choose a compatible playlist and map for the next startup.

```sh
  +launchplaylist survival_dev +map mp_lobby
```

A separate lobby test ran at 20 Hz. Windows connected over Tailscale, received `mp_lobby` as the server map, and loaded the lobby assets. The Mac recorded one player and 20.0 ticks/s in a 10-second sample. The description of leaving and selecting maps is based on the UI scripts shipped with Hotfix2. The movement tests at all three rates were run in the Firing Range.

## 10. Change maps live from the server console

While the Mac dedicated server is running, `changelevel` can switch to a map supported by the current playlist. The test used `fs_1v1`, starting in the Firing Range. To reproduce that setup, use these flags on the last line of the launch command in `run-playable.sh` from section 4. Start the server at 120 Hz and use `$Rate = 120` to connect from Windows.

```sh
  +launchplaylist fs_1v1 +map mp_rr_canyonlands_staging_mu1
```

Once the player has joined, run the command below in the **game server console on the Mac**. The standalone Hotfix2 server creates a Wine console named `R5F Server`. You can also send the command through Hotfix2's hosted console input if you already have it connected.

```text
changelevel mp_rr_freedm_skulltown
```

Wait for Windows to load Skull Town, then move the character to verify that gameplay continues. Use `lsof` before and after the change and compare the UDP port and PID for `r5apex_ds`. The command below uses this guide's default port.

```sh
/usr/sbin/lsof -nP -iUDP:37015
```

The live test ran on November 30, 2026, on Apple Silicon with Wine Devel 11.21. The command went to the dedicated server through Hotfix2's hosted console input. **The Mac's `r5apex_ds` PID and UDP port stayed the same.** The same Windows client automatically loaded Skull Town from the Firing Range, and the player moved in the waiting area without reconnecting manually. The Mac recorded one player and 120.0 ticks/s after the switch. This was a one-player test at 120 Hz within the `fs_1v1` playlist.
