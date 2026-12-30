# Debloating an Android phone with ADB (Fedora)

This guide removes preinstalled apps (Google, Meta, Motorola bloat) from an Android phone without root, using ADB from a Fedora PC.

> **How it works:** `pm uninstall --user 0` removes an app **for your user only**. The original APK stays in the read-only system partition. That makes it safe and reversible: a factory reset brings everything back, or you can restore a single app with one command (see step 8).

---

## 1. Install ADB on Fedora

```bash
sudo dnf install -y android-tools
```

If `sudo` can't ask for a password (for example in a non-interactive shell), use `pkexec` instead. It opens a graphical password prompt:

```bash
pkexec dnf install -y android-tools
```

Check that it worked:

```bash
adb version
```

---

## 2. Turn on USB debugging on the phone

1. **Settings → About phone** → tap **Build number** 7 times to unlock Developer options.
2. **Settings → System → Developer options** → turn on **USB debugging**.
3. Plug the phone into the PC with a USB cable.

---

## 3. Connect and authorize

```bash
adb devices
```

The first time, the phone shows an **"Allow USB debugging?"** prompt. Accept it, ideally with "Always allow from this computer" checked. Run the command again and you should see:

```
List of devices attached
XXXXXXXXXX	device
```

If it says `unauthorized`, look for the prompt on the phone. If nothing shows up, try another cable or port, or switch the phone's USB mode to "File transfer".

---

## 4. List the installed packages

All packages:

```bash
adb shell pm list packages
```

Without the `package:` prefix, sorted:

```bash
adb shell pm list packages | sed 's/package://' | sort
```

Filter by vendor:

```bash
# Google
adb shell pm list packages | sed 's/package://' | grep -i google | sort

# Meta / Facebook
adb shell pm list packages | sed 's/package://' | grep -i -E 'facebook|meta' | sort

# Motorola / Lenovo
adb shell pm list packages | sed 's/package://' | grep -i -E 'motorola|lenovo|moto' | sort
```

Search for one app:

```bash
adb shell pm list packages | grep -i -E 'meet|tachyon'
```

Useful list flags:

| Flag | Shows |
|------|-------|
| `-3` | Only apps **you** installed (third-party) |
| `-s` | Only system apps |
| `-d` | Only disabled apps |
| `-u` | Also includes uninstalled apps (handy for finding ones to restore) |

```bash
adb shell pm list packages -3
```

> **Tip:** The package name doesn't always match the app name. For example, Google Meet is `com.google.android.apps.tachyon`, Meta Services is `com.facebook.services` and Meta App Installer is `com.facebook.system`. If you're unsure, search the package name online before you remove it.

---

## 5. Uninstall an app

```bash
adb shell pm uninstall --user 0 <package>
```

Example:

```bash
adb shell pm uninstall --user 0 com.google.android.apps.tachyon
```

`Success` means it's gone.

Check:

```bash
adb shell pm list packages | grep tachyon || echo "gone"
```

### Several at once

```bash
for p in com.facebook.services com.facebook.system; do
  printf '%s: ' "$p"
  adb shell pm uninstall --user 0 "$p"
done
```

---

## 6. If uninstalling fails, disable the app instead

Some packages refuse with errors like `DELETE_FAILED_INTERNAL_ERROR` or `package is non-disable`. Try disabling the app instead, which hides it and stops it from running:

```bash
adb shell pm disable-user --user 0 <package>
```

To turn it back on:

```bash
adb shell pm enable <package>
```

If you get `SecurityException: Cannot disable a protected package`, the manufacturer has locked that package and you can't remove it without root. The best you can do is turn off its notifications in Settings.

---

## 7. What I removed on this phone (Motorola)

### Google
```bash
adb shell pm uninstall --user 0 com.google.android.apps.tachyon        # Google Meet
adb shell pm uninstall --user 0 com.google.android.apps.youtube.music  # YouTube Music
```

### Meta
```bash
adb shell pm uninstall --user 0 com.facebook.services   # Meta Services
adb shell pm uninstall --user 0 com.facebook.system     # Meta App Installer
# com.facebook.appmanager (Meta App Manager) wasn't installed
```

### Motorola: ad and install bloat
```bash
adb shell pm uninstall --user 0 com.aura.oobe.motorola           # AppCloud (ironSource), pushes app installs
adb shell pm uninstall --user 0 com.dti.motorola                 # Digital Turbine, silent app installs
adb shell pm uninstall --user 0 com.motorola.appforecast         # App suggestions
adb shell pm uninstall --user 0 com.motorola.playautoinstallext  # Play auto-install
adb shell pm uninstall --user 0 com.motorola.brapps              # Regional app bundles
adb shell pm uninstall --user 0 com.motorola.smartfeed           # Home screen content feed
```

### Motorola: telemetry
```bash
adb shell pm uninstall --user 0 com.motorola.bug2go                      # Bug report uploader
adb shell pm uninstall --user 0 com.motorola.lifetimedata                # Usage stats
adb shell pm uninstall --user 0 com.motorola.android.nativedropboxagent  # Log collection
adb shell pm uninstall --user 0 com.motorola.wifi.motowifimetrics        # Wi-Fi telemetry
adb shell pm uninstall --user 0 com.motorola.bach.modemstats             # Modem stats
```

### Motorola: unused apps
```bash
adb shell pm uninstall --user 0 com.motorola.android.fmradio  # FM Radio
adb shell pm uninstall --user 0 com.motorola.demo             # Store demo mode
```

### Couldn't be removed (protected by Motorola)
- `com.motorola.paks`
- `com.motorola.paks.notification`

---

## 8. Restore an app you removed

```bash
adb shell cmd package install-existing <package>
```

Example:

```bash
adb shell cmd package install-existing com.google.android.apps.youtube.music
```

To see which apps were removed for your user (they're still on the system), compare these two lists:

```bash
adb shell pm list packages -u | sort > all.txt
adb shell pm list packages    | sort > installed.txt
comm -23 all.txt installed.txt
```

---

## ⚠️ Don't remove these

Removing these can break calls, updates or booting, and can even cause a **boot loop**:

- `com.google.android.gms` (Play Services), `com.google.android.gsf`, `com.android.vending` (Play Store)
- `com.google.android.webview`
- `com.google.android.inputmethod.latin` (keyboard), unless you have another one
- `com.google.android.dialer`, `com.google.android.contacts`, `com.google.android.apps.messaging`, unless you have replacements
- `com.google.android.permissioncontroller`, `packageinstaller`, `networkstack*`, `setupwizard`, `providers.*`
- `com.motorola.launcher3` (home screen), unless you have another launcher
- `com.motorola.ccc.ota` (system updates), `com.motorola.systemserver`, `thermalservice`, `sarcontrol`, `carrierconfig`, `msimsettings`, `setup`, `entitlement`
- Anything with `overlay` in the name

**Rule of thumb:** if you don't know what a package does, look it up before you remove it.
