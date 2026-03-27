Sometimes you need to do a little work to grant `dokit` permission to access Bluetooth Low Energy (BLE) devices. This page offers some tips / suggestions on how.

## Linux

Most modern versions of Qt, running on most modern Linux distros, do not require anything special (Qt libraries can communicate with BlueZ over DBus, for example). However, sometimes the user needs to be added to a special BLE access group, eg:

```bash
sudo usermod --append --groups bluetooth "${USER}"
```

## macOS

On macOS, BLE permissions are governed by the "Transparency, Consent, and Control" database (aka `TCC.db`). This can be manipulated via GUI or CLI.

> [!TIP]
> Because `dokit` is a CLI application, it's actually the host application / shell that needs the BLE access, not `dokit` itself. So since `dokit` is typically being run by [Terminal], it's actually [Terminal] that needs BLE access.

#### GUI

_To do: add screenshots_

#### CLI

_To do: add `sqlite` examples_

## Windows
_To do..._

[Terminal]: https://en.wikipedia.org/wiki/Terminal_(macOS) "Terminal (macOS)"