PLAN.md - Complete Build Guide
Project Overview
EthernetReset — Automatic ethernet adapter reset when internet connectivity drops (Windows-only, ultra-lightweight).

Project Directory Structure


EthernetReset/
├── README.md
├── PLAN.md (this file)
├── LICENSE
├── .gitignore
├── src/
│   ├── ethernet-reset.ps1 (main script)
│   └── install.ps1 (setup automation)
├── docs/
│   ├── INSTALLATION.md
│   ├── TROUBLESHOOTING.md
│   └── CONFIGURATION.md
├── logs/
│   └── .gitkeep
└── .github/
    └── ISSUE_TEMPLATE/
        └── bug_report.md
Step 1: Create Local Project Folder
powershell


# Run as normal user (not admin yet)
New-Item -ItemType Directory -Path "C:\EthernetReset" -Force
New-Item -ItemType Directory -Path "C:\EthernetReset\src" -Force
New-Item -ItemType Directory -Path "C:\EthernetReset\docs" -Force
New-Item -ItemType Directory -Path "C:\EthernetReset\logs" -Force
Step 2: Create All Project Files
File 1: LICENSE
Path: C:\EthernetReset\LICENSE

Content:



MIT License

Copyright (c) 2026 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
File 2: .gitignore
Path: C:\EthernetReset\.gitignore

Content:



# Logs
logs/
*.log
*.txt

# Windows
Thumbs.db
.DS_Store

# IDE
.vscode/
.idea/

# System
*.tmp
*.bak
File 3: src/ethernet-reset.ps1 (Main Script)
Path: C:\EthernetReset\src\ethernet-reset.ps1

Content:

powershell


<#
.SYNOPSIS
    Automatically resets ethernet adapter when internet drops but connection remains.

.DESCRIPTION
    Monitors internet connectivity. If internet is unavailable while ethernet
    is physically connected, triggers an automatic ethernet adapter reset.
    Ignores WiFi connectivity issues.

.PARAMETER EthernetAdapter
    Name of the ethernet adapter to monitor (default: "Ethernet")

.PARAMETER DnsServer
    DNS server to ping for internet test (default: 8.8.8.8)

.PARAMETER PingTimeout
    Timeout in milliseconds for ping test (default: 1000)

.PARAMETER ResetDelay
    Seconds to wait between disable and re-enable (default: 3)

.PARAMETER LogPath
    Path to log file (default: C:\EthernetReset\logs\ethernet-reset.log)

.EXAMPLE
    & "C:\EthernetReset\src\ethernet-reset.ps1"

.NOTES
    Requires administrator privileges.
    Requires Windows 10+ or Windows Server 2016+.
#>

param(
    [string]$EthernetAdapter = "Ethernet",
    [string]$DnsServer = "8.8.8.8",
    [int]$PingTimeout = 1000,
    [int]$ResetDelay = 3,
    [string]$LogPath = "C:\EthernetReset\logs\ethernet-reset.log"
)

# ===== CONFIGURATION =====
$ErrorActionPreference = "SilentlyContinue"
$WarningPreference = "SilentlyContinue"

# ===== FUNCTIONS =====

function Test-AdminPrivileges {
    <#
    .SYNOPSIS
        Check if script is running with administrator privileges.
    #>
    $currentUser = [System.Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = New-Object System.Security.Principal.WindowsPrincipal($currentUser)
    return $principal.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Test-InternetConnectivity {
    <#
    .SYNOPSIS
        Single ping test to verify internet connectivity.
    .OUTPUTS
        Boolean: $true if internet is available, $false otherwise.
    #>
    try {
        $ping = New-Object System.Net.NetworkInformation.Ping
        $result = $ping.Send($DnsServer, $PingTimeout)
        
        if ($result.Status -eq "Success") {
            return $true
        }
        return $false
    }
    catch {
        return $false
    }
}

function Get-EthernetAdapterStatus {
    <#
    .SYNOPSIS
        Get current status of ethernet adapter.
    .OUTPUTS
        Custom object with Name, Status, and InterfaceDescription.
    #>
    $adapter = Get-NetAdapter -Name $EthernetAdapter -ErrorAction SilentlyContinue
    
    if ($null -eq $adapter) {
        Write-Log "ERROR: Ethernet adapter '$EthernetAdapter' not found."
        return $null
    }
    
    return $adapter
}

function Test-WiFiConnected {
    <#
    .SYNOPSIS
        Check if WiFi adapter is connected and has internet.
    .OUTPUTS
        Boolean: $true if WiFi is active and connected.
    #>
    try {
        $wifiAdapters = Get-NetAdapter -Physical | Where-Object { $_.InterfaceDescription -match "Wireless|Wi-Fi|802.11" }
        
        foreach ($wifi in $wifiAdapters) {
            if ($wifi.Status -eq "Up") {
                # Check if WiFi has internet
                $wifiProfile = Get-NetConnectionProfile | Where-Object { $_.InterfaceAlias -eq $wifi.Name }
                if ($null -ne $wifiProfile -and $wifiProfile.IPv4Connectivity -eq "Internet") {
                    return $true
                }
            }
        }
        return $false
    }
    catch {
        return $false
    }
}

function Reset-EthernetAdapter {
    <#
    .SYNOPSIS
        Disable and re-enable ethernet adapter.
    #>
    try {
        Write-Log "INFO: Disabling ethernet adapter '$EthernetAdapter'..."
        Disable-NetAdapter -Name $EthernetAdapter -Confirm:$false -WarningAction SilentlyContinue
        
        Start-Sleep -Seconds $ResetDelay
        
        Write-Log "INFO: Re-enabling ethernet adapter '$EthernetAdapter'..."
        Enable-NetAdapter -Name $EthernetAdapter -Confirm:$false -WarningAction SilentlyContinue
        
        Write-Log "SUCCESS: Ethernet adapter reset completed."
        return $true
    }
    catch {
        Write-Log "ERROR: Failed to reset adapter. Exception: $_"
        return $false
    }
}

function Write-Log {
    <#
    .SYNOPSIS
        Write message to log file with timestamp.
    #>
    param([string]$Message)
    
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $logMessage = "[$timestamp] $Message"
    
    try {
        Add-Content -Path $LogPath -Value $logMessage -ErrorAction SilentlyContinue
        Write-Host $logMessage
    }
    catch {
        Write-Host $logMessage
    }
}

# ===== MAIN LOGIC =====

function Main {
    # Check admin privileges
    if (-not (Test-AdminPrivileges)) {
        Write-Log "ERROR: This script requires administrator privileges. Please run as Administrator."
        exit 1
    }
    
    # Create log directory if it doesn't exist
    $logDir = Split-Path -Parent $LogPath
    if (-not (Test-Path $logDir)) {
        New-Item -ItemType Directory -Path $logDir -Force | Out-Null
    }
    
    Write-Log "--- EthernetReset Monitor Started ---"
    Write-Log "Monitoring: $EthernetAdapter | DNS: $DnsServer | Timeout: ${PingTimeout}ms"
    
    # Check internet connectivity
    $hasInternet = Test-InternetConnectivity
    Write-Log "Internet connectivity: $(if ($hasInternet) { 'Available' } else { 'Unavailable' })"
    
    if ($hasInternet) {
        Write-Log "Internet is available. No action needed."
        exit 0
    }
    
    # No internet, check ethernet adapter
    $adapter = Get-EthernetAdapterStatus
    if ($null -eq $adapter) {
        exit 1
    }
    
    Write-Log "Ethernet adapter status: $($adapter.Status)"
    
    # If ethernet is not connected, nothing to do
    if ($adapter.Status -ne "Up") {
        Write-Log "Ethernet adapter is not connected. No reset needed."
        exit 0
    }
    
    # Ethernet is connected but no internet
    # Check if WiFi is working before resetting
    $wifiConnected = Test-WiFiConnected
    
    if ($wifiConnected) {
        Write-Log "WiFi is active and has internet. Skipping ethernet reset."
        exit 0
    }
    
    # All conditions met: no internet, ethernet is up, WiFi is not connected
    Write-Log "Conditions met: Internet down, Ethernet up, WiFi inactive. Initiating reset..."
    
    $resetSuccess = Reset-EthernetAdapter
    
    if ($resetSuccess) {
        exit 0
    }
    else {
        exit 1
    }
}

# Run main function
Main
File 4: src/install.ps1 (Installer Script)
Path: C:\EthernetReset\src\install.ps1

Content:

powershell


<#
.SYNOPSIS
    Installer script to set up EthernetReset automatic monitoring.

.DESCRIPTION
    Creates Windows Task Scheduler task to run ethernet-reset.ps1 on network changes.
    Requires administrator privileges.

.PARAMETER EthernetAdapter
    Name of ethernet adapter to monitor (default: "Ethernet")

.PARAMETER CheckInterval
    Minutes between scheduled checks (default: 10)

.EXAMPLE
    powershell -ExecutionPolicy Bypass -File "C:\EthernetReset\src\install.ps1"

.NOTES
    Must be run as Administrator.
#>

param(
    [string]$EthernetAdapter = "Ethernet",
    [int]$CheckInterval = 10
)

# ===== CONFIGURATION =====
$ScriptPath = "C:\EthernetReset\src\ethernet-reset.ps1"
$TaskName = "EthernetReset"
$TaskFolder = "EthernetReset"
$LogDir = "C:\EthernetReset\logs"

# ===== FUNCTIONS =====

function Test-AdminPrivileges {
    $currentUser = [System.Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = New-Object System.Security.Principal.WindowsPrincipal($currentUser)
    return $principal.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Test-ScriptExists {
    if (Test-Path $ScriptPath) {
        Write-Host "✓ Script found: $ScriptPath" -ForegroundColor Green
        return $true
    }
    else {
        Write-Host "✗ Script not found: $ScriptPath" -ForegroundColor Red
        return $false
    }
}

function Create-LogDirectory {
    if (-not (Test-Path $LogDir)) {
        New-Item -ItemType Directory -Path $LogDir -Force | Out-Null
        Write-Host "✓ Created log directory: $LogDir" -ForegroundColor Green
    }
    else {
        Write-Host "✓ Log directory exists: $LogDir" -ForegroundColor Green
    }
}

function Remove-ExistingTask {
    try {
        $existingTask = Get-ScheduledTask -TaskName $TaskName -TaskPath "\$TaskFolder\" -ErrorAction SilentlyContinue
        if ($null -ne $existingTask) {
            Unregister-ScheduledTask -TaskName $TaskName -TaskPath "\$TaskFolder\" -Confirm:$false
            Write-Host "✓ Removed existing task: $TaskName" -ForegroundColor Green
            Start-Sleep -Seconds 1
        }
    }
    catch {
        Write-Host "Note: No existing task found." -ForegroundColor Yellow
    }
}

function Create-ScheduledTask {
    try {
        # Create task folder if it doesn't exist
        $taskFolderPath = "\$TaskFolder\"
        $rootFolder = Get-ScheduledTask -TaskPath "\" -ErrorAction SilentlyContinue
        
        if (-not (Get-ScheduledTask -TaskPath $taskFolderPath -ErrorAction SilentlyContinue)) {
            # Folder doesn't exist, create via COM object
            $taskService = New-Object -ComObject Schedule.Service
            $taskService.Connect()
            $rootFolder = $taskService.GetFolder("\")
            $newFolder = $rootFolder.CreateFolder($TaskFolder)
            Write-Host "✓ Created task folder: $TaskFolder" -ForegroundColor Green
        }
        
        # Create task action
        $action = New-ScheduledTaskAction `
            -Execute "powershell.exe" `
            -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$ScriptPath`""
        
        # Create trigger: Run at startup
        $triggerStartup = New-ScheduledTaskTrigger -AtStartup
        
        # Create trigger: Run on network change (every $CheckInterval minutes as fallback)
        $triggerInterval = New-ScheduledTaskTrigger `
            -Once `
            -At (Get-Date).AddMinutes(1) `
            -RepetitionInterval (New-TimeSpan -Minutes $CheckInterval) `
            -RepetitionDuration (New-TimeSpan -Days 365)
        
        # Create settings
        $settings = New-ScheduledTaskSettingsSet `
            -RunOnlyIfNetworkAvailable `
            -AllowStartIfOnBatteries:$false `
            -DontStopIfGoingOnBatteries:$false `
            -MultipleInstances "IgnoreNew" `
            -ExecutionTimeLimit (New-TimeSpan -Minutes 5)
        
        # Create principal (run with highest privileges, as SYSTEM)
        $principal = New-ScheduledTaskPrincipal `
            -UserId "SYSTEM" `
            -LogonType ServiceAccount `
            -RunLevel Highest
        
        # Register task with both triggers
        $task = Register-ScheduledTask `
            -TaskName $TaskName `
            -TaskPath $taskFolderPath `
            -Action $action `
            -Trigger @($triggerStartup, $triggerInterval) `
            -Settings $settings `
            -Principal $principal `
            -Force
        
        Write-Host "✓ Scheduled task created: $TaskName" -ForegroundColor Green
        Write-Host "  - Path: $taskFolderPath" -ForegroundColor Green
        Write-Host "  - Triggers: At Startup + Every $CheckInterval minutes" -ForegroundColor Green
        Write-Host "  - Run Level: Highest (Administrator)" -ForegroundColor Green
        
        return $true
    }
    catch {
        Write-Host "✗ Failed to create scheduled task: $_" -ForegroundColor Red
        return $false
    }
}

function Verify-Installation {
    try {
        $task = Get-ScheduledTask -TaskName $TaskName -TaskPath "\$TaskFolder\" -ErrorAction SilentlyContinue
        if ($null -ne $task) {
            Write-Host "✓ Task