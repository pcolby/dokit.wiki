Sometimes you need to do a little work to grant dokit permission to access Bluetooth Low Energy (BLE) devices. This page offers some tips / suggestions on how.

## Linux

_To do..._

```bash
sudo usermod --append --groups bluetooth "${USER}"
```

## macOS

On macOS, BLE permissions are governed by the "Transparency, Consent, and Control" database (aka `TCC.db`). This can be manipulated via GUI or CLI.

#### GUI

#### CLI

_To do: add SQL examples and screeenshots here_


## Windows
_To do..._
