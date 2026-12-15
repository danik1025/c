# CROCUS: enable key-only SSH access for the admin Mac.
# Run in an elevated PowerShell:
#   irm http://<mac-ip>:8000/s.ps1 | iex
# Safe to run more than once.

$me = [Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
if (-not $me.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Write-Host 'ERROR: open PowerShell as Administrator and run the command again.' -ForegroundColor Red
    return
}

$ErrorActionPreference = 'Stop'
$pub = 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOi3MxojCRU8Lj2tBnGj9tEdtVpkgumtYliBvhHTMwp5 crocus-admin'

# 1. OpenSSH Server
$cap = Get-WindowsCapability -Online -Name 'OpenSSH.Server*'
if ($cap.State -ne 'Installed') {
    Write-Host 'Installing OpenSSH Server (needs internet, can take a few minutes)...'
    Add-WindowsCapability -Online -Name $cap.Name | Out-Null
}
Set-Service sshd -StartupType Automatic
Start-Service sshd

# 2. Firewall: port 22 on every network profile
if (-not (Get-NetFirewallRule -Name 'CROCUS-SSH' -ErrorAction SilentlyContinue)) {
    New-NetFirewallRule -Name 'CROCUS-SSH' -DisplayName 'CROCUS SSH (22)' `
        -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow -Profile Any | Out-Null
}

# 3. Public key for administrators (SIDs, so it works on any Windows language)
$keys = Join-Path $env:ProgramData 'ssh\administrators_authorized_keys'
if (-not (Test-Path $keys) -or -not (Select-String -Path $keys -SimpleMatch $pub -Quiet)) {
    Add-Content -Path $keys -Value $pub -Encoding ascii
}
icacls $keys /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F' | Out-Null

# 4. Keys only, no password logins over SSH
$cfg = Join-Path $env:ProgramData 'ssh\sshd_config'
(Get-Content $cfg) -replace '^\s*#?\s*PasswordAuthentication\s+.*$', 'PasswordAuthentication no' |
    Set-Content $cfg -Encoding ascii

# 5. PowerShell as the default SSH shell
New-Item -Path 'HKLM:\SOFTWARE\OpenSSH' -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SOFTWARE\OpenSSH' -Name DefaultShell -PropertyType String -Force `
    -Value 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe' | Out-Null

Restart-Service sshd

# 6. What to send back
$ips = Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object { $_.IPAddress -notlike '127.*' -and $_.IPAddress -notlike '169.254.*' } |
    ForEach-Object { $_.IPAddress }
Write-Host ''
Write-Host '=== DONE. Send these three lines ===' -ForegroundColor Green
Write-Host ("PC:   " + $env:COMPUTERNAME)
Write-Host ("User: " + $env:USERNAME)
Write-Host ("IP:   " + ($ips -join ', '))
