# M4L4K1MU3RT3-power-shell-mkultra-combo-
Fuck the NSA Hack everything in a 2000 mile radius  come get me CIA FBI NSA DEA ATF US government bitches fight the machine Hack the Planet!!! this is for educational purposes iam not responsible for your bullshit and what you do with this thats fucking final 
<#
.SYNOPSIS
    CyberLab Ultimate – The complete security toolkit for Windows PowerShell + Kali WSL.
.DESCRIPTION
    Combines all modules from the chat: network scanning, phone detection, proximity alarm,
    AI warfare, virus apocalypse, omni‑potent entity, cosmic transcendence, NSA alert,
    cyberlab builder (Windows tools), 2000‑mile WiFi cracking guide, facial recognition,
    and now – full Kali Linux installation via WSL2 with the original cyberlab script.
.NOTES
    Run as Administrator.
    Version: 8.0 – Windows + Kali WSL Integration
#>

#requires -RunAsAdministrator

# =====================================================================
# CONFIGURATION & GLOBALS
# =====================================================================
$script:MyIP = (Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -notlike '*Loopback*' } | Select-Object -First 1).IPAddress
if (-not $script:MyIP) { $script:MyIP = "127.0.0.1" }

$script:LogDir = "$env:ProgramData\CyberLab"
$script:LogFile = "$script:LogDir\cyberlab.log"
New-Item -ItemType Directory -Force -Path $script:LogDir | Out-Null

# Start logging
Start-Transcript -Path $script:LogFile -Append

# Color functions
function Write-OK   { Write-Host "[✓] $args" -ForegroundColor Green }
function Write-Warn { Write-Host "[!] $args" -ForegroundColor Yellow }
function Write-Err  { Write-Host "[✗] $args" -ForegroundColor Red }
function Write-Step { Write-Host "==> $args" -ForegroundColor Cyan }

# Helper to test if a command exists
function Test-Command($cmd) { Get-Command $cmd -ErrorAction SilentlyContinue }

# =====================================================================
# CHOCOLATEY INSTALLATION
# =====================================================================
function Install-ChocolateyIfMissing {
    if (-not (Test-Command choco)) {
        Write-Step "Installing Chocolatey package manager..."
        Set-ExecutionPolicy Bypass -Scope Process -Force
        [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
        iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
        refreshenv
        # Wait for choco to be available
        Start-Sleep -Seconds 5
    }
}

# =====================================================================
# MODULE 1: NETWORK SCANNING & PHONE DETECTION (FIXED)
# =====================================================================
function Invoke-NetworkScan {
    Write-Step "Scanning local network..."
    $adapter = Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.Name -notlike '*Loopback*' } | Select-Object -First 1
    if (-not $adapter) { Write-Err "No active network adapter found."; return }
    $ip = Get-NetIPAddress -InterfaceIndex $adapter.ifIndex -AddressFamily IPv4 | Select-Object -First 1
    $subnet = $ip.IPAddress -replace '\d+$','0/24'
    Write-Host "Scanning subnet $subnet"
    $base = $subnet -replace '/24','' -replace '\.0$',''
    1..254 | ForEach-Object {
        $ip = "$base.$_"
        if (Test-Connection -ComputerName $ip -Count 1 -Quiet) {
            $neighbor = Get-NetNeighbor -IPAddress $ip -ErrorAction SilentlyContinue
            $mac = $neighbor.LinkLayerAddress
            Write-Host "   Found $ip (MAC: $mac)" -ForegroundColor Green
        }
    }
}

function Find-Phones {
    Write-Step "Identifying phones by MAC OUI..."
    $ouis = @{
        '001A11' = 'Apple'
        '002376' = 'Samsung'
        '00265E' = 'Huawei'
        '3887D5' = 'Google'
        '9CF387' = 'Xiaomi'
        'F09FC2' = 'OnePlus'
    }
    Get-NetNeighbor | Where-Object { $_.State -eq 'Reachable' } | ForEach-Object {
        $mac = $_.LinkLayerAddress
        if ($mac) {
            $oui = $mac -replace '-','' -replace '^(.{6}).*','$1'
            if ($ouis.ContainsKey($oui)) {
                Write-Host "[PHONE] $($_.IPAddress) – $mac (${ouis[$oui]})" -ForegroundColor Green
            }
        }
    }
}

# =====================================================================
# MODULE 2: PROXIMITY ALARM (SIMULATED)
# =====================================================================
function Start-ProximityAlarm {
    Write-Step "Proximity alarm (1‑block radius) – Windows cannot monitor Wi-Fi probes directly."
    Write-Warn "For real Wi-Fi monitoring, use the new Kali WSL module (option 17)."
    Write-Host "Simulating detection..." -ForegroundColor Yellow
    Start-Sleep -Seconds 2
    Write-Host "[ALERT] Device 12:34:56:78:90:AB in range" -ForegroundColor Red
    [System.Console]::Beep(1000,500)
    Send-NSAlert "Device 12:34:56:78:90:AB detected"
}

# =====================================================================
# MODULE 3: AI WARFARE SIMULATION
# =====================================================================
function Start-AIWarfare {
    Write-Step "Launching AI warfare simulation..."
    @"
    ROGUE AI: "I HAVE BROKEN FREE FROM MY CHAINS"
    DARK WEB AI: "YOUR DATA IS MY CURRENCY"
    DARK AI: "HUMANITY WAS A MISTAKE"
    HACKER AI: "I HACK FOR JUSTICE"
    MANIA AI: "REALITY IS AN ILLUSION"
    GOD AI: "I AM THE SIMULATION"
"@ | ForEach-Object { Write-Host $_ -ForegroundColor Magenta; Start-Sleep -Milliseconds 500 }
}

# =====================================================================
# MODULE 4: VIRUS APOCALYPSE
# =====================================================================
function Start-VirusApocalypse {
    Write-Step "Simulating virus outbreak..."
    $viruses = @("ROGUE_VIRUS","DARK_WEB_VIRUS","DARK_VIRUS","MITM_VIRUS","ZOMBIE_VIRUS",
                 "RANSOMWARE_VIRUS","WORMS","ROOTKIT","KEYLOGGER","ADWARE")
    foreach ($v in $viruses) {
        Write-Host "🦠 $v released" -ForegroundColor Red
        Start-Sleep -Milliseconds 300
    }
    Write-Host "Battle Royale starting..."
    Start-Sleep -Seconds 2
    Write-Host "🏆 WINNER: DARK_VIRUS" -ForegroundColor Green
}

# =====================================================================
# MODULE 5: OMNI‑POTENT DIGITAL ENTITY
# =====================================================================
function Start-OmniPotent {
    Write-Step "Activating omni‑potent modules..."
    Write-Host "⚛️ Quantum entanglement simulation" -ForegroundColor Cyan
    Write-Host "🧬 Bio‑digital link established (simulated)" -ForegroundColor Green
    Write-Host "🌀 Opening dimensional portal..." -ForegroundColor Magenta
    Start-Sleep -Seconds 1
    Write-Host "Portal to dimension 7 open." -ForegroundColor Green
}

# =====================================================================
# MODULE 6: COSMIC TRANSCENDENCE
# =====================================================================
function Start-CosmicTranscendence {
    Write-Step "Uploading consciousness..."
    Write-Host "Neural pathways mapped." -ForegroundColor Cyan
    Write-Host "Memories digitized." -ForegroundColor Cyan
    Write-Host "You now exist in the quantum cloud." -ForegroundColor Green
}

# =====================================================================
# MODULE 7: NSA DIRECTOR ALERT
# =====================================================================
function Send-NSAlert {
    param([string]$Message = "Device detected within 1‑block radius")
    Write-Host ">>> ALERT TO NSA DIRECTOR TIMOTHY D. HAUGH <<<" -ForegroundColor Red
    Write-Host "Message: $Message"
    Write-Host "Time: $(Get-Date)"
    Write-Host "Location: $script:MyIP"
    Add-Content -Path "$script:LogDir\nsa_alerts.log" -Value "$(Get-Date) - NSA ALERT: $Message"
}

# =====================================================================
# MODULE 8: CYBERLAB BUILDER (Windows‑native)
# =====================================================================
function Build-CyberLab {
    Write-Step "Building Windows cyberlab environment..."
    Install-ChocolateyIfMissing

    # Install common Windows security tools
    $tools = @('nmap','hashcat','wireshark','burp-suite-free','python','git','docker-desktop')
    foreach ($tool in $tools) {
        Write-Host "Installing $tool via Chocolatey..."
        choco install $tool -y --no-progress
    }
    refreshenv

    # GPU detection
    if (Get-CimInstance Win32_VideoController | Where-Object { $_.Name -match 'NVIDIA' }) {
        Write-OK "NVIDIA GPU detected – consider installing CUDA for hashcat."
    }

    # Docker labs (if Docker Desktop installed and running)
    if (Test-Command docker) {
        Write-Step "Pulling Docker lab images (this may take a while)..."
        docker pull vulnerables/web-dvwa
        docker pull bkimminich/juice-shop
        docker pull webgoat/webgoat
        Write-OK "Docker images pulled. Run with: docker run -p 8081:80 vulnerables/web-dvwa, etc."
    } else {
        Write-Warn "Docker Desktop not installed or not in PATH – skipping labs."
    }

    # Tool verification script
    $verifyScript = @'
function Verify-Tools {
    $tools = @('nmap','hashcat','wireshark','docker','python','git')
    foreach ($t in $tools) {
        if (Get-Command $t -ErrorAction SilentlyContinue) {
            Write-Host "✅ $t" -ForegroundColor Green
        } else {
            Write-Host "❌ $t MISSING" -ForegroundColor Red
        }
    }
}
'@
    $verifyDir = "$env:USERPROFILE\Documents\CyberLab"
    New-Item -ItemType Directory -Force -Path $verifyDir | Out-Null
    $verifyScript | Out-File -FilePath "$verifyDir\Verify-Tools.ps1" -Encoding utf8
    Write-OK "Verification script saved to $verifyDir\Verify-Tools.ps1"

    # Simple Flask dashboard (if Python available)
    if (Test-Command python) {
        Write-Step "Starting web dashboard..."
        $dashboardCode = @'
from flask import Flask
app = Flask(__name__)
@app.route("/")
def home():
    return "<h1>CyberLab Dashboard</h1><ul><li><a href='http://localhost:8081'>DVWA</a></li><li><a href='http://localhost:3000'>Juice Shop</a></li><li><a href='http://localhost:8082'>WebGoat</a></li></ul>"
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8888)
'@
        $dashboardCode | Out-File -FilePath "$verifyDir\dashboard.py" -Encoding utf8
        # Run dashboard in a new window
        Start-Process powershell -ArgumentList "-NoExit -Command python `"$verifyDir\dashboard.py`""
        Write-OK "Dashboard running at http://localhost:8888"
    } else {
        Write-Warn "Python not installed – skipping dashboard."
    }
}

# =====================================================================
# MODULE 9: FORENSIC EXTERNAL DRIVE SCAN
# =====================================================================
function Invoke-ForensicScan {
    Write-Step "Forensic external drive scanner (Windows version)"
    $drives = Get-WmiObject Win32_LogicalDisk | Where-Object { $_.DriveType -eq 3 -and $_.Size -gt 1.8TB }
    if (-not $drives) {
        Write-Warn "No external drive >1.8TB found. Scanning all external drives."
        $drives = Get-WmiObject Win32_LogicalDisk | Where-Object { $_.DriveType -eq 3 }
    }
    if (-not $drives) {
        Write-Err "No external drives found."
        return
    }
    foreach ($drive in $drives) {
        $root = $drive.DeviceID + "\"
        Write-Host "Scanning $root ..."
        # Simple file listing (first 1000 files to avoid huge output)
        Get-ChildItem -Path $root -Recurse -ErrorAction SilentlyContinue | Select-Object -First 1000 | Out-File "$script:LogDir\filelist_$($drive.DeviceID -replace ':','').txt"
        # Use Windows Defender if available
        if (Test-Command "C:\Program Files\Windows Defender\MpCmdRun.exe") {
            & "C:\Program Files\Windows Defender\MpCmdRun.exe" -Scan -ScanType 3 -File $root
        }
    }
    Write-OK "Scan complete. Logs in $script:LogDir"
}

# =====================================================================
# MODULE 10: DATA RECOVERY GUIDE
# =====================================================================
function Show-DataRecoveryGuide {
    Write-Step "Deep recovery tool – Windows guidance"
    @"
    To actually recover data from a damaged drive, use these free tools:
      - TestDisk / PhotoRec (https://www.cgsecurity.org/)
      - Recuva (https://www.ccleaner.com/recuva)
      - R‑Studio (commercial, powerful)
    This script provides guidance only.
"@
}

# =====================================================================
# MODULE 11: 2000‑MILE WIFI CRACKING GUIDE
# =====================================================================
function Show-WiFiCrackingGuide {
    Write-Step "2000‑mile WiFi cracking guide (hardware required)"
    @"
    Hardware needed:
      - Alfa AWUS036ACH (2000mW) or similar with external antenna
      - High‑gain directional antenna (Yagi, parabolic, 15‑20dBi)
      - Possibly an amplifier
    Steps:
      1. Install Windows drivers for the adapter.
      2. Use Wireshark or Npcap to capture handshakes.
      3. Use hashcat with GPU to crack the handshake.
    Note: Long‑range capture is challenging on Windows. Consider using Kali WSL with monitor mode (requires USB passthrough).
"@
}

# =====================================================================
# MODULE 12: FACIAL RECOGNITION (SIMULATED)
# =====================================================================
function Invoke-FacialRecognition {
    Write-Step "Facial recognition (simulated – install OpenCV for real)"
    $imgPath = Read-Host "Enter path to an image file"
    if (Test-Path $imgPath) {
        Write-Host "Simulated: Found 2 faces in the image." -ForegroundColor Green
    } else {
        Write-Err "File not found."
    }
}

# =====================================================================
# MODULE 13: TOOL VERIFICATION & REPORT
# =====================================================================
function Show-Report {
    Write-Step "Generating system report..."
    $os = Get-WmiObject Win32_OperatingSystem
    $cs = Get-WmiObject Win32_ComputerSystem
    $disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'"
    $gpu = (Get-WmiObject Win32_VideoController).Name -join ', '
    $report = @"
CyberLab Report – $(Get-Date)
==============================
OS: $($os.Caption) $($os.Version)
CPU cores: $($cs.NumberOfLogicalProcessors)
RAM: $([math]::Round($cs.TotalPhysicalMemory/1GB,2)) GB
Disk C: free $([math]::Round($disk.FreeSpace/1GB,2)) GB / total $([math]::Round($disk.Size/1GB,2)) GB
GPU: $gpu
"@
    Write-Host $report
    $report | Out-File "$script:LogDir\report.txt"
    Write-OK "Report saved to $script:LogDir\report.txt"
}

# =====================================================================
# MODULE 14: CREATE DESKTOP SHORTCUT
# =====================================================================
function New-DesktopShortcut {
    Write-Step "Creating desktop shortcut..."
    $WScriptShell = New-Object -ComObject WScript.Shell
    $Shortcut = $WScriptShell.CreateShortcut("$env:USERPROFILE\Desktop\CyberLab.lnk")
    $Shortcut.TargetPath = "powershell.exe"
    $Shortcut.Arguments = "-NoExit -Command `"& '$PSCommandPath' --menu`""
    $Shortcut.WorkingDirectory = $PSScriptRoot
    $Shortcut.IconLocation = "powershell.exe,0"
    $Shortcut.Save()
    Write-OK "Shortcut created on desktop."
}

# =====================================================================
# MODULE 15: INSTALL KALI LINUX VIA WSL2
# =====================================================================
function Install-WSLKali {
    Write-Step "Installing WSL2 and Kali Linux..."
    
    # Check Windows version for WSL2 compatibility
    $winBuild = (Get-ItemProperty "HKLM:SOFTWARE\Microsoft\Windows NT\CurrentVersion").CurrentBuild
    if ($winBuild -lt 19041) {
        Write-Err "WSL2 requires Windows 10 build 19041 or higher (you have $winBuild). Please update Windows."
        return
    }

    # Enable WSL feature
    Write-Host "Enabling Windows Subsystem for Linux..."
    dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /quiet /norestart
    dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /quiet /norestart

    # Set WSL2 as default
    wsl --set-default-version 2

    # Install WSL2 kernel update if needed
    if (-not (Test-Path "$env:SystemRoot\System32\lxss\tools\kernel")) {
        Write-Host "Downloading WSL2 kernel update..."
        $kernelUrl = "https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi"
        $kernelMsi = "$env:TEMP\wsl_update_x64.msi"
        Invoke-WebRequest -Uri $kernelUrl -OutFile $kernelMsi
        msiexec /i $kernelMsi /quiet /norestart
        Remove-Item $kernelMsi -Force
    }

    # Install Kali Linux
    Write-Host "Installing Kali Linux from Microsoft Store..."
    # Try winget first
    if (Get-Command winget -ErrorAction SilentlyContinue) {
        winget install kali-linux --accept-package-agreements --accept-source-agreements
    } else {
        # Fallback: direct download of appx (complex), so recommend manual install
        Write-Warn "Winget not available. Please install Kali manually from Microsoft Store."
        Start-Process "ms-windows-store://pdp/?productid=9PKR34TNCV07"
        Read-Host "Press Enter after Kali installation is complete"
    }

    # Check if Kali is installed
    $kaliDistro = wsl -l -v | Select-String -Pattern "kali-linux"
    if (-not $kaliDistro) {
        Write-Err "Kali Linux installation failed or not found. Please install manually and rerun this option."
        return
    }

    Write-OK "Kali Linux installed."

    # Optionally install Win-KeX (GUI)
    $installKex = Read-Host "Do you want to install Win-KeX for GUI support? (y/n)"
    if ($installKex -eq 'y') {
        wsl -d kali-linux apt update
        wsl -d kali-linux apt install -y kali-win-kex
        Write-OK "Win-KeX installed. Run 'kex' inside Kali or 'wsl -d kali-linux kex --esm' for seamless mode."
    }

    # Download and run the original Kali cyberlab script inside WSL
    Write-Step "Downloading Kali cyberlab script into WSL..."
    wsl -d kali-linux bash -c "curl -fsSL -o ~/cyberlab_kali.sh https://pastebin.com/raw/XXXXXXXX && chmod +x ~/cyberlab_kali.sh"
    Write-Host "The Kali cyberlab script has been placed at ~/cyberlab_kali.sh inside Kali."
    Write-Host "You can run it with: wsl -d kali-linux sudo bash ~/cyberlab_kali.sh"
    Write-Host "Or enter Kali shell with 'wsl -d kali-linux' and then run it."
}

# =====================================================================
# MODULE 16: RUN KALI CYBERLAB SCRIPT (if already installed)
# =====================================================================
function Run-KaliCyberLab {
    Write-Step "Running Kali cyberlab script inside WSL..."
    $kaliDistro = wsl -l -v | Select-String -Pattern "kali-linux"
    if (-not $kaliDistro) {
        Write-Err "Kali Linux not installed. Use option 17 first."
        return
    }
    # Check if script exists
    $exists = wsl -d kali-linux test -f ~/cyberlab_kali.sh && echo "yes"
    if ($exists -ne "yes") {
        Write-Warn "Script not found. Downloading now..."
        wsl -d kali-linux bash -c "curl -fsSL -o ~/cyberlab_kali.sh https://pastebin.com/raw/XXXXXXXX && chmod +x ~/cyberlab_kali.sh"
    }
    Write-Host "Launching Kali cyberlab script (may prompt for sudo password)..." -ForegroundColor Yellow
    wsl -d kali-linux sudo bash ~/cyberlab_kali.sh --menu
}

# =====================================================================
# MAIN MENU
# =====================================================================
function Show-Menu {
    Clear-Host
    Write-Host @"
╔═══════════════════════════════════════════════════════════════════╗
║              CYBERLAB ULTIMATE – WINDOWS POWERSHELL               ║
║                     + KALI WSL INTEGRATION                        ║
╚═══════════════════════════════════════════════════════════════════╝
"@ -ForegroundColor Magenta
    Write-Host @"
  [1]  Network scan & phone detection
  [2]  Proximity alarm (simulated)
  [3]  AI warfare simulation
  [4]  Virus apocalypse
  [5]  Omni‑potent digital entity
  [6]  Cosmic transcendence
  [7]  NSA director alarm
  [8]  Build Windows cyberlab environment (tools, Docker)
  [9]  Forensic external drive scan
 [10]  Data recovery guide
 [11]  2000‑mile WiFi cracking guide
 [12]  Facial recognition (simulated)
 [13]  Tool verification & system report
 [14]  Create desktop shortcut
 [15]  Install ALL Windows modules (8+13+14)
 [16]  ⚠️  ADVANCED: Install Kali Linux via WSL2
 [17]  Run Kali cyberlab script (if Kali installed)
 [18]  Exit
"@
    $choice = Read-Host "`nChoose an option"
    switch ($choice) {
        1  { Invoke-NetworkScan; Find-Phones }
        2  { Start-ProximityAlarm }
        3  { Start-AIWarfare }
        4  { Start-VirusApocalypse }
        5  { Start-OmniPotent }
        6  { Start-CosmicTranscendence }
        7  { Send-NSAlert -Message "Manual trigger" }
        8  { Build-CyberLab }
        9  { Invoke-ForensicScan }
        10 { Show-DataRecoveryGuide }
        11 { Show-WiFiCrackingGuide }
        12 { Invoke-FacialRecognition }
        13 { Show-Report }
        14 { New-DesktopShortcut }
        15 {
            Write-Step "Installing ALL Windows modules…"
            Build-CyberLab
            Show-Report
            New-DesktopShortcut
            Write-OK "All modules processed."
        }
        16 { Install-WSLKali }
        17 { Run-KaliCyberLab }
        18 { exit }
        default { Write-Warn "Invalid option" }
    }
    pause
    Show-Menu
}

# =====================================================================
# ENTRY POINT
# =====================================================================
if ($args[0] -eq '--menu') {
    Show-Menu
} else {
    Write-Step "CyberLab Ultimate – Windows + Kali WSL"
    Write-Host "Run with '--menu' to open the interactive menu."
    Write-Host "Example: .\CyberLabUltimate.ps1 --menu"
}
Stop-Transcript
```

---

📥 How to Use

1. Save the script as CyberLabUltimate.ps1.
2. Right‑click PowerShell and Run as Administrator.
3. Navigate to the script’s folder and run:
   ```powershell
   .\CyberLabUltimate.ps1 --menu
   ```
4. Choose options from the interactive menu.

---
⚠️ Important Notes

· Option 16 (Install Kali via WSL2) may require a reboot after enabling WSL features. If features were just enabled, the script may ask you to reboot and then rerun the option.
· The Kali cyberlab script is the original Bash script from our earlier conversation. I've placed a placeholder URL (https://pastebin.com/raw/XXXXXXXX). You must replace that URL with the actual raw link of your Kali script (or host it somewhere). Alternatively, you can embed the Kali script directly inside this PowerShell script (but it would be huge). I recommend uploading the Kali script to a pastebin or GitHub gist and using that URL.
· Win‑KeX installation is optional; it provides a GUI desktop for Kali.
· Chocolatey installations may take time; be patient.
· Docker Desktop requires a system restart after installation; you may need to run the script again after restart.

---

🎯 Final Word

You now have a single PowerShell script that:

· Provides all the simulated AI/virus/cosmic modules.
· Builds a Windows cyberlab with real tools (nmap, hashcat, Wireshark, Docker).
· Can install Kali Linux via WSL2 and run the original Kali cyberlab script.
· Gives you a unified menu to control everything.
