# MOVIN Quest Companion APK

**English** | [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/MOVIN3D/MOVIN-MetaQuest-APK?display_name=tag&label=latest)](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases/latest)

A Quest app that sends Meta Quest hand tracking and controller input to MOVIN Studio on a PC on the same Wi-Fi. It is not a store app, so it has to be installed once from a PC over USB.

**[⬇ Download MOVINQuestCompanion.apk (latest)](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases/latest/download/MOVINQuestCompanion.apk)** · [Older versions](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases)

---

## 1. Install

### 1) What you need

- **Headset**: Quest 2 / 3 / 3S / Pro
- **A USB-C cable that carries data** (charge-only cables won't work)
- **The Meta Horizon app on your phone**, signed in with the same Meta account as the Quest

### 2) Turn on Developer Mode (once)

To install apps from outside the store, the Quest needs Developer Mode. It is free, and it stays on once enabled.

1. In a web browser on your PC, sign in to the [Meta Horizon Developer Dashboard](https://developers.meta.com/horizon/manage/) with the same Meta account as the Quest.
2. **Create a team (organization)** on the dashboard. Any name works. If your company already has a team, you can ask its admin to invite you instead.
3. **Verify your account** under Verification on the dashboard, with either of these. The account must belong to someone 18 or older.
   - Confirm a phone number (SMS two-factor authentication)
   - Add a payment method (not PayPal)
4. In the **Meta Horizon app** on your phone, tap:
   - the **headset icon** in the bottom bar
   - **your headset** at the top
   - `Headset Settings`
   - `Developer Mode` → turn it **on**
5. Turn the Quest off and on again.

> If the app says Developer Mode can't be turned on, make sure steps 2 (team) and 3 (verification) are done. See [Meta's official guide](https://developers.meta.com/horizon/documentation/native/android/mobile-device-setup/) for details.

### 3) Install ADB on a PC

The PC you install from doesn't have to be the one that runs Studio.

**Windows** (run in PowerShell)

```powershell
winget install --id=Google.PlatformTools -e
```

When it finishes, open a new PowerShell window so that the `adb` command is found.

Without winget, download [Platform Tools](https://developer.android.com/tools/releases/platform-tools), unzip it to `C:\platform-tools`, and add that folder to PATH.

**Linux** (run in a terminal)

Ubuntu / Debian:

```bash
sudo apt install adb android-sdk-platform-tools-common
```

<details>
<summary>Other distributions (Fedora, Arch, ...)</summary>

Install ADB with the one command for your distribution.

Fedora:

```bash
sudo dnf install android-tools
```

Arch:

```bash
sudo pacman -S android-tools
```

</details>

Then allow USB access to the Quest. Run this on every distribution, Ubuntu included.

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2833", MODE="0666", TAG+="uaccess"' \
  | sudo tee /etc/udev/rules.d/51-meta-quest.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### 4) Connect the Quest to the PC

1. Connect the Quest to the PC with the USB-C cable.
2. Put the Quest on. In the `Allow USB debugging?` dialog, check `Always allow from this computer` and choose `Allow`.
3. Check on the PC. The Quest should be listed as `device`.

   ```bash
   adb devices
   ```

### 5) Install the APK

Open PowerShell (Windows) or a terminal (Linux), go to the folder where you downloaded the APK, and run the command below. Use the same command to update to a new version; the remembered PC and your settings are kept.

```bash
adb install -r MOVINQuestCompanion.apk
```

---

## 2. Use

1. **PC (MOVIN Studio)**: in the `Capture` tab, under `Tracking Options`, turn on `Hand Tracking` and set `Source` to `Quest`. From Studio 3.3.0, Studio uses the controllers while you hold them and switches back to hand tracking when you put them down.
   - In Studio 3.2.0 and earlier, select `Quest` under `Movin / Third-Party Glove` instead of `Source`.
2. **Same Wi-Fi**: connect the Quest and the PC to the same Wi-Fi.
3. **Launch the app**: on the Quest, `App Library` → dropdown in the top right → `Unknown Sources` → `MOVINQuestCompanion`. On first launch, allow the hand tracking permission.
4. **Connect**: the app finds MOVIN Studio on the same Wi-Fi and connects automatically.
   - If it finds the PC you used last, it connects right away.
   - If it finds only one PC, it connects after about 2 seconds.
   - If it finds several PCs, select yours in the list. The list shows up to 3 PCs.
   - If your PC isn't in the list, type its IP on the numpad below the list and select `Connect`. Automatic connection stops once you start typing.
   - To select a button, point the ray at it and press the **trigger** (controller) or **pinch** your thumb and index finger together (bare hand).
5. **Connected**: once connected, the panel hides and only `● Connected · your PC's name` stays at the bottom of your view. For the first 8 seconds, a second line shows how to open the panel. The app always runs in passthrough, so you can see your surroundings during motion capture (grayscale on Quest 2).
6. **Show / hide the panel**
   - Controller: the menu (≡) button on the left controller
   - Bare hand: turn your left palm toward your face and pinch (with the right hand this opens the Quest system menu)
   - Keep the panel closed during motion capture. While it's open, pressing the trigger with the ray on the panel presses a panel button instead of closing your hand in Studio.
7. **Disconnect or switch PC**: open the panel, point the ray at the `Hold to disconnect` button, and hold the trigger or pinch for **1.5 seconds**. It disconnects when the bar under the button fills. The hold is there so a trigger press during motion capture can't disconnect you by accident.
   - After you disconnect, the app doesn't reconnect automatically, so select a PC in the list. Automatic connection comes back when you restart the app.

> While the app is running, the Quest boundary (Guardian) is not shown, so hand tracking isn't interrupted during motion capture.

For instructions on using MOVIN Studio, see the GitBook guide: **MOVIN Studio Usage Guide → Hands → Quest**.

---

## 3. Troubleshooting

### Installing

| Symptom | Fix |
|---|---|
| `adb devices` lists nothing | Make sure the cable carries data; try another USB port |
| `unauthorized` | Reconnect the cable and allow USB debugging on the Quest again |
| (Windows) Yellow exclamation mark in Device Manager | Install the [Oculus ADB Driver](https://developers.meta.com/horizon/downloads/package/oculus-adb-drivers/) |
| (Linux) `no permissions` | Run the USB access commands under [Install ADB on a PC](#3-install-adb-on-a-pc), run `adb kill-server`, then reconnect the cable |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | `adb uninstall com.movin.questcompanion`, then install again |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE` | Free up storage on the Quest |

### Connecting

The dot in front of the status tells you what kind of state it is: blue means wait, yellow means something needs fixing. In a yellow state, `Choose another PC` takes you back to the PC list and numpad. If the app was connected earlier, the button becomes `Hold to choose another PC` and needs a 1.5-second hold.

| Message or symptom | Fix |
|---|---|
| `Waiting for Studio` (blue dot) | The PC was found, but Studio isn't taking Quest data yet. In Studio's `Capture` tab, turn on `Hand Tracking` and set `Source` to `Quest`; the app connects by itself. You also see this if you change `Source` or turn off `Hand Tracking` while connected. If it lasts more than 20 seconds, allow UDP 14044 through the PC firewall |
| `No reply from this PC` | See below the table |
| `Can't reach PC` | Public or guest Wi-Fi often blocks traffic between devices. Put both devices on a laptop or phone hotspot |
| `Different network` | Connect the Quest and the PC to the same Wi-Fi. If they already are, an IP from another location may be saved: check that Studio is in the `Capture` tab, then select `Choose another PC` and pick your PC in the list |
| `Connection lost` | Studio stopped replying and no longer answers discovery. Check the PC isn't asleep and Studio is running and in the `Capture` tab. The app reconnects by itself when Studio is back |
| `Network unavailable` | Check the Quest's Wi-Fi connection |
| `IPv6-only Wi-Fi` | Happens on some iPhone hotspots. Use a laptop hotspot or a router |
| The list only shows `Searching for MOVIN Studio...` | Check that Studio is in the `Capture` tab (it only answers there). If your PC still doesn't appear, type its IP |
| Connected to the wrong PC | Open the panel, disconnect with `Hold to disconnect`, and select your PC in the list. The app remembers it next time |

**`No reply from this PC`**: the IP you entered (or one saved from a previous location) doesn't respond, but another PC was found on the same Wi-Fi. The screen shows that PC's name.

- If that PC is yours: select `Choose another PC`, then pick that PC in the list.
- If it isn't: check that Studio on your PC is in the `Capture` tab.

Ports to open in a firewall: UDP 14044 (data) and 14045 (discovery). If you clicked `Cancel` instead of `Allow access` on the Windows Security Alert, re-allow MOVIN Studio under `Allow an app or feature through Windows Defender Firewall`.

### Using

| Symptom | Fix |
|---|---|
| No panel after connecting | Expected. Open it with the menu button or a left-hand pinch |
| With the panel open, pressing the trigger doesn't close the hand | A press that starts with the ray on the panel presses a panel button instead of reaching Studio (the panel shows `Controller input paused for UI`). Close the panel and press again |
| Red text `Hand tracking permission needed` | Turn on hand tracking in the Quest `Settings`, then restart the app |
| Hands briefly freeze and jump about every 10 seconds | Happens while the Wi-Fi page in the Quest `Settings` is open. Close it |

---

## 4. Uninstall

```bash
adb uninstall com.movin.questcompanion
```
