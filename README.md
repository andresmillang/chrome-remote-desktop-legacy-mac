# Chrome Remote Desktop on Legacy macOS

Set up Chrome Remote Desktop on older Macs (macOS 12.x and earlier) when Chrome browser requires a newer macOS version.

## The Problem

- Chrome Remote Desktop requires Chrome or Firefox browser for setup
- Latest Chrome requires macOS 13.0+
- Older Macs can't install the latest Chrome
- System Preferences may refuse to grant Accessibility/Screen Recording permissions (shows prohibited icon)

## Solution

Use Firefox for setup and manually fix permissions if needed.

## Requirements

- macOS 10.13+ (High Sierra or later)
- Firefox browser
- Admin access (sudo)

## Step 1: Download and Install CRD Host

Download the installer directly (no Chrome needed):

```bash
curl -L -o /tmp/chromeremotedesktop.dmg "https://dl.google.com/chrome-remote-desktop/chromeremotedesktop.dmg"
hdiutil attach /tmp/chromeremotedesktop.dmg
sudo installer -pkg '/Volumes/Chrome Remote Desktop Host'*/Chrome\ Remote\ Desktop\ Host.pkg -target /
hdiutil detach '/Volumes/Chrome Remote Desktop Host'*
```

## Step 2: Configure via Firefox

1. Open Firefox and go to: https://remotedesktop.google.com/access
2. Click "Continue Anyway" if prompted about browser compatibility
3. Click "Remote Access" in the left sidebar
4. Click "Turn on" to set up this computer
5. Enter a name and PIN when prompted

## Step 3: Fix Permissions (If Needed)

If the host fails to start with "A required permission was not granted" error, manually grant permissions:

### Check Current Status

```bash
# Run the host manually to see the error
/Library/PrivilegedHelperTools/ChromeRemoteDesktopHost.app/Contents/MacOS/remoting_me2me_host_service --run-from-launchd
```

### Fix TCC Database

Grant Accessibility permission:
```bash
sudo sqlite3 '/Library/Application Support/com.apple.TCC/TCC.db' \
  "INSERT OR REPLACE INTO access (service, client, client_type, auth_value, auth_reason, auth_version, indirect_object_identifier) \
   VALUES ('kTCCServiceAccessibility', 'com.google.chromeremotedesktop.me2me-host', 0, 2, 0, 1, 'UNUSED');"
```

Grant Screen Recording permission:
```bash
sudo sqlite3 '/Library/Application Support/com.apple.TCC/TCC.db' \
  "INSERT OR REPLACE INTO access (service, client, client_type, auth_value, auth_reason, auth_version, indirect_object_identifier) \
   VALUES ('kTCCServiceScreenCapture', 'com.google.chromeremotedesktop.me2me-host', 0, 2, 0, 1, 'UNUSED');"
```

Restart TCC daemon to apply changes:
```bash
sudo pkill -9 tccd
```

### Start the Service

```bash
launchctl load /Library/LaunchAgents/org.chromium.chromoting.plist
```

Verify it's running:
```bash
launchctl print gui/$(id -u)/org.chromium.chromoting | grep state
# Should show: state = running
```

## Step 4: Configure Power Settings (For Remote Access)

Prevent sleep so the machine stays accessible:

```bash
# Never sleep, but turn off display after 10 minutes
sudo pmset -a sleep 0 displaysleep 10

# Enable network wake features
sudo pmset -a networkoversleep 1
sudo pmset -a womp 1
sudo pmset -a tcpkeepalive 1
```

Manually turn off display:
```bash
pmset displaysleepnow
```

## Troubleshooting

### Check if host is running
```bash
ps aux | grep remoting | grep -v grep
```

Should show 3 processes:
- `remoting_me2me_host_service`
- `remoting_me2me_host`
- `remoting_agent_process_broker`

### Check service status
```bash
launchctl print gui/$(id -u)/org.chromium.chromoting
```

### View current permissions
```bash
sqlite3 '/Library/Application Support/com.apple.TCC/TCC.db' \
  "SELECT service, client, auth_value FROM access WHERE client LIKE '%chrom%';"
```

Auth values: 0 = denied, 2 = allowed

### Restart the service
```bash
launchctl kickstart -k gui/$(id -u)/org.chromium.chromoting
```

### Complete reinstall

If all else fails, remove everything and start fresh:

```bash
# Stop services
launchctl bootout gui/$(id -u)/org.chromium.chromoting 2>/dev/null
sudo launchctl bootout system/org.chromium.chromoting.broker 2>/dev/null

# Remove files
sudo rm -rf /Library/PrivilegedHelperTools/ChromeRemoteDesktopHost.app
sudo rm -rf /Library/PrivilegedHelperTools/ChromeRemoteDesktopHost.bundle
sudo rm -f /Library/PrivilegedHelperTools/org.chromium.chromoting.*
sudo rm -f /Library/LaunchAgents/org.chromium.chromoting.plist
sudo rm -f /Library/LaunchDaemons/org.chromium.chromoting.broker.plist
sudo rm -rf "/Applications/Chrome Remote Desktop Host Uninstaller.app"

# Then reinstall from Step 1
```

## Tested On

- macOS 12.7.6 (Monterey) on iMac
- Chrome Remote Desktop Host version 151.0.7922

## Notes

- Wake-on-LAN does NOT work over the internet, only on local networks
- The `sleep 0` setting keeps the machine always on but the display turns off
- Firefox is fully supported for CRD setup despite the browser warning

## License

Public domain. Use at your own risk.
