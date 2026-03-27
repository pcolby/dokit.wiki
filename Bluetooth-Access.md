Sometimes you need to do a little work to grant `dokit` permission to access Bluetooth Low Energy ([BLE]) devices. This page offers some tips / suggestions on how.

## Linux

Most modern versions of [Qt], running on most modern Linux distros, do not require anything special ([Qt] can communicate with [BlueZ] over [D-Bus], for example). However, sometimes the user needs to be added to a special [BLE] access group, eg:

```bash
sudo usermod --append --groups bluetooth "${USER}"
```

## macOS

On macOS, [BLE] permissions are governed by the "Transparency, Consent, and Control" database (aka [`TCC.db`]). This can be manipulated via GUI or CLI.

> [!TIP]
> Because `dokit` is a CLI application, it's actually the host application / shell that needs the [BLE] access, not `dokit` itself. So since `dokit` is typically being run by [Terminal], it's actually [Terminal] that needs [BLE] access.

When you first run `dokit` (or any other application that requests [BLE] access) under [Terminal], macOS will prompt the user to decide whether or not to grant [BLE] access. However, the user has previously denied [BLE] access, then the user will need to manually grant access, even via the [GUI](#gui), or [CLI](#cli).

#### GUI

To manually enable (or disable) [Terminal] [BLE] access, click the [System Settings] icon in the Dock, or choose _Apple menu > System Settings_. Scroll down to (or search for) _Privacy and Security_, then scroll down to and click on _Bluetooth_.

<img width="827" height="582" alt="System Settings|Privacy and Security" src="https://github.com/user-attachments/assets/adfdddc7-36e8-4aca-9954-432fce66b5da" />

Find _Terminal_ in the list, and enable via the button.

<img width="827" height="582" alt="Privacy and Security|Bluetooth" src="https://github.com/user-attachments/assets/0a4a3ac2-163c-438d-9c3b-c620623ed521" />

#### CLI

You can check the current [BLE] permission for [Terminal] via:

```bash
sqlite3 "${HOME}/Library/Application Support/com.apple.TCC/TCC.db" \
  "SELECT auth_value FROM access
   WHERE client = 'com.apple.Terminal' AND service = 'kTCCServiceBluetoothAlways'"
```

If it return no rows, or `2`, then [BLE] access is granted. If it's `0`, then permission has been denied.

To grant [BLE] permissions (regardless of the current status), run:

```bash
sqlite3 "${HOME}/Library/Application Support/com.apple.TCC/TCC.db" \
  "INSERT or REPLACE INTO access
   ( service, client, client_type, auth_value, auth_reason, auth_version, flags )
   VALUES ( 'kTCCServiceBluetoothAlways', 'com.apple.Terminal', 0, 2, 3, 1, 0 )"
```

## Windows
_To do..._

[BLE]: https://en.wikipedia.org/wiki/Bluetooth_Low_Energy "Bluetooth Low Energy"
[BlueZ]: https://www.bluez.org/ "BlueZ - Official Linux Bluetooth protocol stack"
[D-Bus]: https://www.freedesktop.org/wiki/Software/dbus/ "D-Bus"
[Qt]: https://www.qt.io/development/qt-framework "Qt Framework"
[System Settings]: https://support.apple.com/en-au/guide/mac-help/mh15217/mac "System Settings on your Mac"
[`TCC.db`]: https://www.rainforestqa.com/blog/macos-tcc-db-deep-dive "A deep dive into macOS TCC.db"
[Terminal]: https://en.wikipedia.org/wiki/Terminal_(macOS) "Terminal (macOS)"