# CROCUS: enable key-only SSH access for the admin Mac.
# Run in an elevated PowerShell:
#   irm danik1025.github.io/c | iex
# On Windows 8.1 and older, first run:
#   [Net.ServicePointManager]::SecurityProtocol='Tls12'
# Safe to run more than once.

$src = 'https://danik1025.github.io/c/'
$pub = 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOi3MxojCRU8Lj2tBnGj9tEdtVpkgumtYliBvhHTMwp5 crocus-admin'

$me = [Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
if (-not $me.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Write-Host 'ERROR: open PowerShell as Administrator and run the command again.' -ForegroundColor Red
    return
}

# Old Windows defaults to TLS 1.0; GitHub needs 1.2
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor 3072

# 32-bit PowerShell on 64-bit Windows: start over in the native one
if ([Environment]::Is64BitOperatingSystem -and -not [Environment]::Is64BitProcess) {
    Write-Host 'Switching to 64-bit PowerShell...'
    $native = Join-Path $env:windir 'sysnative\WindowsPowerShell\v1.0\powershell.exe'
    & $native -NoProfile -ExecutionPolicy Bypass -Command "[Net.ServicePointManager]::SecurityProtocol = 3072; iex (New-Object Net.WebClient).DownloadString('$src')"
    return
}

$ErrorActionPreference = 'Stop'

# 1. OpenSSH Server
if (-not (Get-Service sshd -ErrorAction SilentlyContinue)) {
    $cap = $null
    if (Get-Command Get-WindowsCapability -ErrorAction SilentlyContinue) {
        $cap = Get-WindowsCapability -Online -Name 'OpenSSH.Server*' -ErrorAction SilentlyContinue
    }
    if ($cap) {
        # Windows 10 1809+ / 11: built-in optional feature
        Write-Host 'Installing OpenSSH Server (needs internet, can take a few minutes)...'
        Add-WindowsCapability -Online -Name $cap.Name | Out-Null
    } else {
        # Older Windows: Microsoft's standalone build from github.com/PowerShell/Win32-OpenSSH
        $arch = if ([Environment]::Is64BitOperatingSystem) { 'Win64' } else { 'Win32' }
        $zip = Join-Path $env:TEMP "OpenSSH-$arch.zip"
        $dest = Join-Path $env:ProgramFiles 'OpenSSH'
        Write-Host "Old Windows detected. Downloading OpenSSH-$arch from Microsoft's GitHub..."
        (New-Object Net.WebClient).DownloadFile("https://github.com/PowerShell/Win32-OpenSSH/releases/latest/download/OpenSSH-$arch.zip", $zip)
        Add-Type -AssemblyName System.IO.Compression.FileSystem
        $tmp = Join-Path $env:TEMP 'OpenSSH-extract'
        if (Test-Path $tmp) { Remove-Item $tmp -Recurse -Force }
        [IO.Compression.ZipFile]::ExtractToDirectory($zip, $tmp)
        if (-not (Test-Path $dest)) { New-Item -ItemType Directory -Path $dest | Out-Null }
        Copy-Item (Join-Path $tmp "OpenSSH-$arch\*") $dest -Recurse -Force
        & powershell.exe -NoProfile -ExecutionPolicy Bypass -File (Join-Path $dest 'install-sshd.ps1')
        Remove-Item $zip, $tmp -Recurse -Force -ErrorAction SilentlyContinue
    }
}
Set-Service sshd -StartupType Automatic
Start-Service sshd

# 2. Firewall: port 22 on every network profile
& netsh advfirewall firewall delete rule name='CROCUS SSH (22)' | Out-Null
& netsh advfirewall firewall add rule name='CROCUS SSH (22)' dir=in action=allow protocol=TCP localport=22 | Out-Null

# 3. Public key for administrators (SIDs, so it works on any Windows language)
$keys = Join-Path $env:ProgramData 'ssh\administrators_authorized_keys'
if (-not (Test-Path $keys) -or -not (Select-String -Path $keys -SimpleMatch $pub -Quiet)) {
    Add-Content -Path $keys -Value $pub -Encoding ascii
}
& icacls $keys /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F' | Out-Null

# 4. Keys only, no password logins over SSH
$cfg = Join-Path $env:ProgramData 'ssh\sshd_config'
(Get-Content $cfg) -replace '^\s*#?\s*PasswordAuthentication\s+.*$', 'PasswordAuthentication no' |
    Set-Content $cfg -Encoding ascii

# 5. PowerShell as the default SSH shell
if (-not (Test-Path 'HKLM:\SOFTWARE\OpenSSH')) { New-Item -Path 'HKLM:\SOFTWARE\OpenSSH' | Out-Null }
New-ItemProperty -Path 'HKLM:\SOFTWARE\OpenSSH' -Name DefaultShell -PropertyType String -Force `
    -Value 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe' | Out-Null

Restart-Service sshd

# 6. What to send back
$ips = [Net.Dns]::GetHostAddresses($env:COMPUTERNAME) |
    Where-Object { $_.AddressFamily -eq 'InterNetwork' -and $_.ToString() -notlike '169.254.*' } |
    ForEach-Object { $_.ToString() }
$os = Get-WmiObject Win32_OperatingSystem
Write-Host ''
Write-Host '=== DONE. Send these lines ===' -ForegroundColor Green
Write-Host ("PC:   " + $env:COMPUTERNAME)
Write-Host ("User: " + $env:USERNAME)
Write-Host ("IP:   " + ($ips -join ', '))
Write-Host ("OS:   " + $os.Caption + ' ' + $os.Version + ' / PS ' + $PSVersionTable.PSVersion)

# 7. Tailscale (Windows 10 and newer only)
$ErrorActionPreference = 'Continue'
if ([int]($os.Version.Split('.')[0]) -lt 10) {
    Write-Host ''
    Write-Host 'Tailscale skipped: it needs Windows 10 or newer.' -ForegroundColor Yellow
    return
}
$ts = Join-Path $env:ProgramFiles 'Tailscale\tailscale.exe'
if (-not (Test-Path $ts)) {
    $a = switch ($env:PROCESSOR_ARCHITECTURE) { 'ARM64' { 'arm64' } 'x86' { 'x86' } default { 'amd64' } }
    $msi = Join-Path $env:TEMP 'tailscale-setup.msi'
    Write-Host ''
    Write-Host 'Installing Tailscale...'
    (New-Object Net.WebClient).DownloadFile("https://pkgs.tailscale.com/stable/tailscale-setup-latest-$a.msi", $msi)
    Start-Process msiexec.exe -ArgumentList '/i', "`"$msi`"", '/quiet', '/norestart' -Wait
    Remove-Item $msi -Force -ErrorAction SilentlyContinue
    Start-Sleep -Seconds 5
}
if (-not (Test-Path $ts)) {
    Write-Host 'ERROR: Tailscale did not install. SSH part above is still done.' -ForegroundColor Red
    return
}
Write-Host ''
Write-Host '=== TAILSCALE: scan the QR code or open the link below, sign in, approve ===' -ForegroundColor Green
& $ts up --unattended --advertise-tags=tag:crocus --qr
Write-Host ''
Write-Host ("Tailscale IP: " + ((& $ts ip -4) -join ', '))
