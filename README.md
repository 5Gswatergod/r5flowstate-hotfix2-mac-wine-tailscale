# 在 Apple Silicon Mac 用 Wine 架設 R5Flowstate Hotfix2，從 Windows 經 Tailscale 連線

**繁體中文** · [English](README.en.md)

這份教學用 Mac 跑 R5Flowstate 2.0 Hotfix2 專用伺服器，Windows 跑同版本的 S30 客戶端。Mac 用 Wine 和 Rosetta 執行 Windows x64 伺服器，無需 Windows 虛擬機。兩台電腦透過同一個 Tailscale 網路連線，遊戲埠是 **UDP 37015**。

2026 年 11 月 29 日在 Mac M3 Max、macOS 26.6.2、Wine Devel 11.21 上實測。Windows 在 20、60、120 Hz 都成功進射擊場，並實際移動角色。

## 1. 準備檔案與版本

| 位置 | 準備項目 |
|---|---|
| Mac | Apple Silicon、已登入 macOS 桌面、Tailscale、Rosetta、Wine Devel 11.21 與 `r5f-dedi-2.0-hotfix2.zip` |
| Windows | Tailscale、R5Flowstate Launcher 0.1.66、R5Flowstate 2.0（S30）客戶端，以及可正常登入的遊戲帳號 |
| 兩邊的遊戲版本 | `v3.0.1.28`，build `R5pc_r5-301_J28_CL11570498_FSv30_1_2026_09_16_17_18` |

Mac 可先預留約 15 GB 給壓縮檔、解壓後的伺服器、Wine 和日誌。Windows 的 S30 基礎內容約 35 GB，下載與暫存空間以 Launcher 畫面顯示為準。

Windows 從發行頁下載 `R5FlowstateSetup.exe`，開啟 Launcher 後選 **R5F 2.0** 安裝至獨立的遊戲目錄。記下 Launcher 選定的完整遊戲路徑，後續需要填入含有 `r5apex_dx12.exe` 的資料夾。若已有 Season 21，可以讓兩版並存。S21 客戶端在這次 Hotfix2 測試中連線逾時，請用符合上表 build 的 S30。 [Launcher 0.1.66 發行頁](https://github.com/R5Flowstate/launcher/releases/tag/launcher-v0.1.66) · [R5Flowstate 2.0 與 Season 21 發行說明](https://github.com/R5Flowstate/launcher/releases/tag/launcher-v0.1.65)

把 `r5f-dedi-2.0-hotfix2.zip` 複製到 Mac 的「下載項目」。可用外接磁碟、既有的檔案分享，或依下一節用 SSH 傳輸。

## 2. 設定 Tailscale

1. 在 Mac 和 Windows 都安裝並登入 Tailscale，確認兩台裝置在同一個 Tailnet 且已連線。 [Tailscale 官方下載](https://tailscale.com/download)
2. 在 Mac 的 Tailscale 選單或管理頁的 Machines 找出 **Mac 的 Tailscale IPv4**。若 Mac 已裝好 Tailscale CLI，也可執行 `tailscale ip -4`。記下這個 `100.x.x.x` 位址，後續 Mac 和 Windows 都要填入同一個值。 [Tailscale CLI 文件](https://tailscale.com/docs/reference/tailscale-cli)
3. 在 Windows PowerShell 確認能找到 Mac。`tailscale ping` 有 `pong` 後，再用實際遊戲連線驗證 UDP 37015。

   ```powershell
   $MacIp = (Read-Host '輸入 Mac 的 Tailscale IPv4').Trim()
   tailscale status
   tailscale ping $MacIp
   Find-NetRoute -RemoteIPAddress $MacIp | Select-Object InterfaceAlias, DestinationPrefix
   ```

   `Find-NetRoute` 的 `InterfaceAlias` 應顯示 `Tailscale`。`tailscale ping` 可能顯示直連或經中繼的路徑。 [Tailscale CLI 文件](https://tailscale.com/docs/reference/tailscale-cli)

如果 Tailnet 有自訂存取政策，讓管理員允許 Windows 到 Mac 的 **UDP 37015**。這套設定透過 Tailnet 私下連線，路由器無需轉發遊戲埠。 [Tailscale 存取規則](https://tailscale.com/docs/features/access-control/grants)

若檔案還在 Windows，且 Mac 已設定並驗證 SSH 遠端登入，可在同一個 PowerShell 視窗執行以下指令。依提示輸入 ZIP 的完整路徑和 Mac 本機帳號，檔案會放到該帳號的「下載項目」。

```powershell
$ZipPath = (Read-Host '輸入 Hotfix2 ZIP 的完整路徑').Trim().Trim('"')
$MacUser = (Read-Host '輸入 Mac 的本機帳號名稱').Trim()
scp.exe $ZipPath "${MacUser}@${MacIp}:Downloads/"
```

## 3. 在 Mac 安裝 Rosetta、Wine，解壓 Hotfix2

以下 Mac 指令在已登入 macOS 桌面的使用者帳號中執行。若尚未安裝 Rosetta，在 Mac 終端機執行下面的指令，依畫面提示完成安裝。 [Apple 的 Rosetta 安裝說明](https://support.apple.com/zh-tw/102527)

```sh
softwareupdate --install-rosetta
```

建立專用目錄。以下用目前 Mac 帳號家目錄下的 `~/Games/R5Flowstate-Server`，也可將 `R5F_ROOT` 改成自己選擇的路徑。依提示輸入上節查到的 Tailscale IPv4。另開終端機時，可再執行這段來設定變數。

```sh
export R5F_ROOT="$HOME/Games/R5Flowstate-Server"
printf '輸入 Mac 的 Tailscale IPv4（100.x.x.x）\n'
IFS= read -r R5F_MAC_IP
export R5F_MAC_IP
mkdir -p "$R5F_ROOT/wine" "$R5F_ROOT/server"
```

下載實測的 x86_64 Wine Devel 11.21，核對發行檔的 SHA-256 後解壓。 [Wine Devel 11.21 的 macOS 發行頁](https://github.com/Gcenx/macOS_Wine_builds/releases/tag/11.21)

```sh
wine_archive="$R5F_ROOT/wine-devel-11.21-osx64.tar.xz"
curl -fL --retry 3 \
  'https://github.com/Gcenx/macOS_Wine_builds/releases/download/11.21/wine-devel-11.21-osx64.tar.xz' \
  -o "$wine_archive" && \
printf '%s  %s\n' '9909b486657e10ab66c7279371ae1f990345b596b3b1b3a0cf21f28af24fa0ce' "$wine_archive" | \
  /usr/bin/shasum -a 256 -c - && \
/usr/bin/tar -xJf "$wine_archive" -C "$R5F_ROOT/wine"
```

接著核對 Hotfix2 ZIP 再解壓。以下從目前 Mac 帳號的「下載項目」讀取。若 ZIP 存在別的資料夾，將 `dedi_archive` 改成該檔案的完整路徑。這個 SHA-256 是本次 Windows 原檔與 Mac 副本比對的結果。

```sh
dedi_archive="$HOME/Downloads/r5f-dedi-2.0-hotfix2.zip"
printf '%s  %s\n' '3d686fcc5f6ab7a93c8e52837246e5f256d87e987d7eeee9e221994b7e97e3db' "$dedi_archive" | \
  /usr/bin/shasum -a 256 -c - && \
/usr/bin/ditto -x -k "$dedi_archive" "$R5F_ROOT/server"
```

確認這三項輸出。第一行應是 `wine-11.21`，`ls` 應找到 `r5apex_ds.exe`，最後印出的 build 和版本應與第一節相同。

```sh
"$R5F_ROOT/wine/Wine Devel.app/Contents/Resources/wine/bin/wine" --version
ls -l "$R5F_ROOT/server/r5apex_ds.exe"
cat "$R5F_ROOT/server/build.txt" "$R5F_ROOT/server/gameversion.txt"
```

## 4. 建立 Mac 啟動腳本

把以下兩段依序貼到 **Mac 終端機**。第一個腳本在伺服器根目錄呼叫 Wine 的實際執行檔，使用專用的 `WINEPREFIX`。`+net_public_adr` 和 `+hostip` 都填 Mac 的 Tailscale IPv4，Windows 的 `connect` 也用同一個位址。這組設定解決了實測中伺服器用 loopback 位址驗證遊戲連線的問題。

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

第二個腳本將工作載入登入使用者的 macOS GUI session。這是實測成功的啟動方式。若稍後要從已設定好的 SSH 遠端操作，先讓同一個 Mac 帳號登入桌面，再用該帳號執行腳本。 [Apple 的 per-user launch agent 說明](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)

```sh
cat > "$R5F_ROOT/launch-playable.sh" <<'SH'
#!/bin/sh
set -eu

root=$(CDPATH= cd -P "$(/usr/bin/dirname "$0")" && /bin/pwd)
label=local.r5flowstate.hotfix2
domain="gui/$(/usr/bin/id -u)"

if [ "$#" -ne 2 ]; then
  printf '用法：sh launch-playable.sh 20|60|120 MAC_TAILSCALE_IPV4\n' >&2
  exit 64
fi

rate=$1
mac_ip=$2
case "$rate" in
  20|60|120) ;;
  *) printf 'Tickrate 請填 20、60 或 120。\n' >&2; exit 64 ;;
esac

if ! printf '%s\n' "$mac_ip" | /usr/bin/awk -F '[.]' '
  NF == 4 && $0 ~ /^[0-9.]+$/ && $1 == 100 && $2 >= 64 && $2 <= 127 &&
    $3 != "" && $3 <= 255 && $4 != "" && $4 <= 255 { valid = 1 }
  END { exit !(NR == 1 && valid) }
'; then
  printf '請填入 Mac 的 Tailscale IPv4。\n' >&2
  exit 64
fi

if ! test -x "$root/wine/Wine Devel.app/Contents/Resources/wine/bin/wine" ||
   ! test -f "$root/server/r5apex_ds.exe"; then
  printf '請先完成 Wine 和 Hotfix2 的解壓。\n' >&2
  exit 66
fi

if ! /bin/launchctl print "$domain" >/dev/null 2>&1; then
  printf '請先用目前的 Mac 帳號登入桌面。\n' >&2
  exit 69
fi

if /bin/launchctl print "$domain/$label" >/dev/null 2>&1; then
  printf '服務已載入，請先用教學的停止指令卸載目前的檔位。\n' >&2
  exit 69
fi

if /usr/sbin/lsof -nP -iUDP:37015; then
  printf 'UDP 37015 已有程序使用，請先確認是哪一個服務。\n' >&2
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

## 5. 先在 Mac 啟動 20 Hz

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 20 "$R5F_MAC_IP"
```

等幾十秒後，確認 `launchctl` 裡服務是 `running`，且 `lsof` 有 `r5apex_ds` 正在使用 UDP 37015。第一次建立 Wine prefix 或載入地圖可能多花一些時間。

```sh
/bin/launchctl print "gui/$(id -u)/local.r5flowstate.hotfix2"
/usr/sbin/lsof -nP -iUDP:37015
```

## 6. 從 Windows 連線並操作角色

確認 Launcher 已裝完 S30 客戶端和平台資源。若需要登入，先在 Windows 完成正常登入流程，再退出遊戲視窗。將下面整段貼到 **Windows PowerShell**，依提示輸入 Launcher 的完整遊戲路徑和 Mac 的 Tailscale IPv4。第一輪用 `$Rate = 20`。

```powershell
$ErrorActionPreference = 'Stop'
$GameRoot = (Read-Host '輸入 S30 遊戲資料夾的完整路徑').Trim().Trim('"')
$MacIp = (Read-Host '輸入 Mac 的 Tailscale IPv4').Trim()
$Rate = 20

if ($Rate -notin @(20, 60, 120)) { throw 'Tickrate 請填 20、60 或 120。' }

$state = Get-Content -LiteralPath (Join-Path $GameRoot 'INSTALL_STATE.json') -Raw | ConvertFrom-Json
if ($state.client_ready -ne $true -or $state.platform_ready -ne $true) {
    throw '請先在 Launcher 完成 R5F 2.0 客戶端與平台資源安裝。'
}

$build = (Get-Content -LiteralPath (Join-Path $GameRoot 'build.txt') -TotalCount 1).Trim()
$version = (Get-Content -LiteralPath (Join-Path $GameRoot 'gameversion.txt') -TotalCount 1).Trim()
if ($build -ne 'R5pc_r5-301_J28_CL11570498_FSv30_1_2026_09_16_17_18' -or $version -ne 'v3.0.1.28') {
    throw "客戶端是 $version / $build，請裝與本文 Hotfix2 相符的 S30 build。"
}

$client = Join-Path $GameRoot 'r5apex_dx12.exe'
if (-not (Test-Path -LiteralPath $client -PathType Leaf) -or
    -not (Test-Path -LiteralPath (Join-Path $GameRoot 'client_s30.dll') -PathType Leaf)) {
    throw '找不到實測使用的 S30 DX12 客戶端檔案。'
}
if (Get-Process -Name r5apex,r5apex_dx12 -ErrorAction SilentlyContinue) {
    throw '請先正常關閉現有的遊戲視窗，再執行此段指令。'
}

$clientFlags = @(
    '-nodiscord', '-allowmultiple', '-novid', '-hd_textures', '0',
    '+timeout_during_load', '600', '-language', 'tchinese', '+miles_language', 'english',
    '+cl_local_match_tickrate', [string]$Rate, '-windowed', '-width', '1280', '-height', '720',
    '+connect', "${MacIp}:37015"
)
Start-Process -FilePath $client -WorkingDirectory $GameRoot -ArgumentList $clientFlags
```

等第一人稱畫面和角色 HUD 出現。第一次載入實測用了約一到兩分鐘。按住 **W** 約三秒，確認角色從重生點往出口走，也可用 **A／D** 側移。以角色位置確實改變作為操作驗收。60 和 120 Hz 的實測由 Windows 實體鍵盤完成。

同時回到 **Mac 終端機**，從最新伺服器日誌查看 `[TICK-HEALTH]`。確認紀錄包含 `1 client(s)`，以及該檔位的目標和實際 ticks/s。遊戲 HUD 裡的 FPS 是 Windows 的繪圖畫格率，伺服器的實際 tickrate 以 Mac 這份紀錄為準。

```sh
logs="$R5F_ROOT/server/platform/logs/server"
latest=$(/bin/ls -t "$logs" | /usr/bin/head -n 1)
/usr/bin/grep -aF '[TICK-HEALTH]' "$logs/$latest/warning.log" | /usr/bin/tail -n 10
```

## 7. 依序切到 60、120 Hz

每次切檔先退出 Windows 遊戲，再在 Mac 停掉上一檔。`lsof` 沒有輸出表示埠已釋放，可以啟動下一檔。

```sh
/bin/launchctl bootout "gui/$(id -u)/local.r5flowstate.hotfix2"
/usr/sbin/lsof -nP -iUDP:37015
```

先啟動 60 Hz，等 Mac 再次監聽 UDP 37015。回到 Windows，把第 6 節的 `$Rate` 改成 `60`，整段再跑一次。進場後實際移動，再查 Mac 的 `[TICK-HEALTH]`。

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 60 "$R5F_MAC_IP"
```

完成 60 Hz 後，照同樣的方式退出遊戲、停止 Mac 服務並確認埠釋放。啟動 120 Hz，把 Windows 的 `$Rate` 改成 `120`，重新連線、移動、查日誌。

```sh
/bin/sh "$R5F_ROOT/launch-playable.sh" 120 "$R5F_MAC_IP"
```

| 檔位 | Mac 伺服器啟動參數 | Windows 射擊場實測 | Mac 有 1 位玩家時的取樣 |
|---|---|---|---|
| 20 Hz | `+bridge_netmode 0` | 進場，能前進及側移 | 20.0–20.1 ticks/s |
| 60 Hz | `+bridge_netmode 1 +bridge_tickrate 60` | 進場，能從重生點走向出口 | 59.8–60.0 ticks/s |
| 120 Hz | `+bridge_netmode 1 +bridge_tickrate 120` | 進場，能走出重生通道到戶外靶場 | 114.4–120.1 ticks/s |

120 Hz 有一個 10 秒區間掉到 114.4 ticks/s，之後回到約 120。以上涵蓋單人射擊場短測，多人與長時間負載仍待驗證。

## 8. 排錯與日常啟停

| 症狀 | 檢查方式 |
|---|---|
| Wine 找不到或啟動後立即退出 | 用第 3 節的完整路徑執行 `--version`，核對 Wine 與 Rosetta。腳本走 `Contents/Resources/wine/bin/wine`，可將遊戲參數完整傳給伺服器。 |
| `launchctl` 顯示找不到 GUI domain | 在 Mac 實際登入桌面，並用該使用者帳號執行。從純 SSH session 直接呼叫 Wine 在這次測試曾發生崩潰，改用第 4 節的 GUI 工作可正常啟動。 |
| UDP 37015 已被佔用 | 用 `lsof` 辨認程序。若是上一檔，用對應服務的 `bootout` 停止，等埠釋放再啟動。 |
| Tailscale 有 `pong`，遊戲卻逾時 | 依序確認 Mac UDP 37015 正在監聽、Tailnet 政策允許遊戲流量、macOS 防火牆允許該 Wine 應用的傳入連線，以及兩端 build 一致。 [Apple 的 macOS 防火牆說明](https://support.apple.com/zh-tw/guide/mac-help/mh34041/mac) |
| 伺服器顯示驗證失敗或日誌出現 loopback 位址 | 核對 `+hostip`、`+net_public_adr`、Windows `+connect` 三處使用同一個 Mac Tailscale IPv4。若位址已改變，用新位址重啟 Mac 服務並重連。 |
| 地圖載入卡住或出現斷線 | 檢查兩端日誌，確認 Windows 收到伺服器指定的地圖，且 Mac `warning.log` 有玩家連線。第一次載入先保留一到兩分鐘。 |

可依檔位查看 Mac 啟動輸出，下面以 120 Hz 為例。

```sh
tail -n 60 "$R5F_ROOT/playable-120.stdout.log" "$R5F_ROOT/playable-120.stderr.log"
```

Windows 的 client log 位於遊戲根目錄下的 `platform\logs\client_s30`。用下面的指令找最近一次有沒有收到 `CONNACCEPT`，並檢查射擊場或大廳的地圖名稱。

```powershell
$log = Get-ChildItem -LiteralPath (Join-Path $GameRoot 'platform\logs\client_s30') -Filter '*.log' -File |
    Sort-Object CreationTime -Descending | Select-Object -First 1
if ($log) {
    Select-String -LiteralPath $log.FullName -Pattern 'CONNACCEPT|mp_rr_canyonlands_staging_mu1|mp_lobby|timed out' |
        Select-Object -Last 15
}
```

遊玩期間讓 Mac 保持登入和醒著。需要停服時執行第 7 節的 `bootout`。Mac 登出或重新開機後，登入桌面，再按第 5 節的方式啟動想要的檔位。

## 9. 專用伺服器的大廳與換圖

Mac 可以常駐提供指定的遊戲模式和地圖。Hotfix2 ZIP 附的 `start_server.bat` 與 `start_server_120hz.bat` 都用 `survival_dev` 搭配 `mp_lobby` 啟動。`mp_lobby` 是引擎地圖名稱。

在這版 Hotfix2，按「返回大廳」會讓 Windows 客戶端離開遠端伺服器，回到自己的選單。Windows 大廳的 **Play／Create** 選圖會在 Windows 本機開一場對戰。Mac 專用服的地圖由伺服器管理員控制。同一個遊戲模式的即時換圖方式見第 10 節。 [R5Flowstate 官方架服說明](https://r5flowstate.org/host/)

要使用 Hotfix2 附帶的大廳設定，先依第 7 節停服。開啟 `$R5F_ROOT/run-playable.sh`，把啟動命令的最後一行換成下面這組參數，再啟動所選的 tickrate。也可以用這一行為下次啟動指定相容的 playlist 與地圖。

```sh
  +launchplaylist survival_dev +map mp_lobby
```

這組大廳參數另以 20 Hz 實測。Windows 經 Tailscale 連線後收到 `mp_lobby` 的地圖資訊並載入大廳資源。Mac 的 10 秒取樣記錄 1 位玩家與 20.0 ticks/s。上述離場與選圖行為依 Hotfix2 附帶的 UI 腳本確認。前文三個檔位的角色移動驗證是在射擊場完成。

## 10. 用伺服器控制台即時換圖

Mac 專用服正在執行時，可以用 `changelevel` 切換到目前 playlist 支援的地圖。實測用 `fs_1v1`，起始地圖是射擊場。要重現這個組合，在第 4 節的 `run-playable.sh` 啟動命令最後一行設定以下參數，以 120 Hz 啟動，並稍後用 `$Rate = 120` 從 Windows 連入。

```sh
  +launchplaylist fs_1v1 +map mp_rr_canyonlands_staging_mu1
```

玩家進場後，在 **Mac 上的遊戲伺服器控制台**送出下面的命令。獨立啟動的 Hotfix2 會建立名為 `R5F Server` 的 Wine 控制台。若已接上 Hotfix2 的 hosted console 輸入，也能透過該控制台送出指令。

```text
changelevel mp_rr_freedm_skulltown
```

等 Windows 載入 Skull Town，再移動角色確認能繼續遊玩。可在換圖前後查看 `lsof`，比對 `r5apex_ds` 所在的 UDP 埠及 PID。以下沿用教學的預設埠。

```sh
/usr/sbin/lsof -nP -iUDP:37015
```

2026 年 11 月 30 日在 Apple Silicon Mac 的 Wine Devel 11.21 上實測。指令透過 Hotfix2 的 hosted console 輸入送到專用服。**Mac 的 `r5apex_ds` PID 與 UDP 埠前後相同**。Windows 同一個客戶端自動從射擊場載入 Skull Town，玩家實際在等待區移動，無需手動重連。換圖後 Mac 記錄 1 位玩家及 120.0 ticks/s。這次驗證涵蓋 120 Hz、`fs_1v1` 同一 playlist 下的單人換圖。
