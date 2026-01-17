# xwifi

A tiny WiFi CLI wrapper around NetworkManager (`nmcli`).

## Requirements

- NetworkManager + `nmcli`
- `sudo` permission for `nmcli` operations

## Security

- This tool stores WiFi credentials in `~/.wifi_credentials`.
- That file contains passwords in plain text and is intentionally **not** tracked by git.
- Treat `~/.wifi_credentials` as sensitive.

## Install

```bash
# from repo root
chmod +x bin/wifi bin/wifion bin/wifioff

# install to your PATH
install -Dm755 bin/wifi "$HOME/.local/bin/wifi"
install -Dm755 bin/wifion "$HOME/.local/bin/wifion"
install -Dm755 bin/wifioff "$HOME/.local/bin/wifioff"
```

## Uninstall

```bash
rm -f "$HOME/.local/bin/wifi" "$HOME/.local/bin/wifion" "$HOME/.local/bin/wifioff"
```

If you also want to remove saved credentials:

```bash
rm -f "$HOME/.wifi_credentials"
```

## Usage

- `wifion`: turn on WiFi and auto-connect to saved networks
- `wifioff`: turn off WiFi
- `wifi`: manage saved WiFi profiles

```bash
wifi --help
wifi login <ssid> <password> [alias]
wifi login -u <ssid> <username> <password> [alias]
wifi list
wifi connect <alias>
wifi del <alias>
```

## How it works

- Uses `nmcli` to create and bring up a connection profile named by your chosen alias.
- Auto-detects the WiFi device (first `TYPE=wifi` device in `nmcli dev status`).

## Credential storage format

Credentials are stored in `~/.wifi_credentials` as bash associative arrays (sourced by the scripts), similar to:

```bash
declare -A WIFI_SSID WIFI_USER WIFI_PASS WIFI_TYPE

WIFI_SSID[home]="MyHomeWiFi"
WIFI_PASS[home]="mypassword"
WIFI_TYPE[home]="psk"

WIFI_SSID[school]="CampusWiFi"
WIFI_USER[school]="student123"
WIFI_PASS[school]="mypassword"
WIFI_TYPE[school]="enterprise"
```

## Troubleshooting

### "Error: No WiFi device found"

- Ensure NetworkManager is running.
- Ensure your WiFi adapter is present and not blocked.
- Check `nmcli dev status` to see if a `TYPE=wifi` device exists.

### It keeps asking for sudo

This tool calls `sudo nmcli ...`. If you want passwordless usage, you can configure sudoers for `nmcli`, but do so carefully.

### Enterprise WiFi specifics

Enterprise mode uses `wpa-eap` with `PEAP` + `MSCHAPv2`.
If your network requires a different EAP method, you may need to adapt the script.

## Notes

- Credentials are stored in `~/.wifi_credentials` (this file is intentionally not tracked by git).
- The script auto-detects the WiFi device via `nmcli`.

