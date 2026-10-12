# QGroundZub — Windows Firewall Setup

Use this after installing QGroundZub on a new Windows 11 operator laptop.

## What this configures

- Allows inbound traffic for `QGroundZub.exe` on **Private** and **Public** Windows network profiles.
- Allows inbound **MAVLink UDP port 14552** on all Windows network profiles.
- Public profile access is intentional because a WireGuard interface can be classified as Public by Windows.
- Normal RTSP/WebRTC viewing does not require separate inbound firewall ports in this setup.

## Apply

Open **PowerShell as Administrator** and paste the whole block:

```powershell
$exe = Join-Path $env:ProgramFiles "QGroundZub\bin\QGroundZub.exe"

if (-not (Test-Path -LiteralPath $exe)) {
    throw "QGroundZub.exe not found at: $exe"
}

$appRule = "QGroundZub App Inbound"
$mavRule = "QGroundZub MAVLink UDP 14552"

# Make the setup safe to run again without accumulating duplicate rules.
Get-NetFirewallRule -DisplayName $appRule -ErrorAction SilentlyContinue |
    Remove-NetFirewallRule
Get-NetFirewallRule -DisplayName $mavRule -ErrorAction SilentlyContinue |
    Remove-NetFirewallRule

New-NetFirewallRule `
    -DisplayName $appRule `
    -Direction Inbound `
    -Program $exe `
    -Action Allow `
    -Profile Private,Public

New-NetFirewallRule `
    -DisplayName $mavRule `
    -Direction Inbound `
    -Protocol UDP `
    -LocalPort 14552 `
    -Action Allow `
    -Profile Any

Write-Host ""
Write-Host "QGroundZub firewall rules installed:"
Get-NetFirewallRule -DisplayName "QGroundZub*" |
    Format-Table DisplayName, Enabled, Direction, Action, Profile
```

Expected rules:

```text
QGroundZub App Inbound
QGroundZub MAVLink UDP 14552
```

Both rules must be **Enabled**, **Inbound**, and **Allow**.

## Windows firewall popup

If Windows shows the standard **Allow QGroundZub to communicate through Windows Defender Firewall** prompt on first launch, allow both:

- **Private networks**
- **Public networks**

Do not disable Windows Defender Firewall globally.
