# Windows Optimize and Repair Tool

Desktop application built with **PowerShell + WPF/XAML** featuring a modern dark-themed GUI with **92 optimizations across 13 tabs** for Windows 10/11 workstation hardening and maintenance.

## Features

### 13 Optimization Categories

| Tab | Description |
|-----|-------------|
| Limpeza | Temp files, prefetch, browser cache, Windows Update cache |
| Rede | DNS flush, Winsock reset, TCP/IP stack, ARP, Nagle Algorithm |
| Sistema | DISM, SFC, CHKDSK scheduling |
| Ghost Devices | Remove phantom USB, HDMI, Bluetooth entries |
| Energia | USB selective suspend, power management per device |
| Bluetooth/Wi-Fi | Coexistence settings, 2.4GHz interference reduction |
| Servicos | Disable unnecessary Windows services |
| Debloat | Remove bloatware, Copilot, OneDrive, telemetry |
| Privacidade | Telemetry, activity history, advertising ID |
| Visual | Performance mode, animations, transparency |
| Startup | Disable unnecessary startup programs |
| Storage | Disk cleanup, delivery optimization, error reports |
| Registry | Safe registry optimizations and cleanup |

### Application Features

- **Modern WPF/XAML GUI** - dark theme, rounded corners, blue accent
- **Per-tab Select/Deselect** - quickly toggle entire categories
- **Real-time Log** - green neon log panel with timestamps
- **Progress Bar** - visual feedback during execution
- **Auto Backup** - saves current service states before changes
- **Restore Point** - creates Windows restore point
- **EXE Conversion** - includes ps2exe converter script

## Quick Start

```powershell
git clone https://github.com/PatchWarden/windows-optimize-tool.git
cd windows-optimize-tool
# Double-click the launcher (auto-elevates to Admin)
.\Launcher.bat
```

## Project Structure

```
windows-optimize-tool/
├── WindowsOptimizeTool.ps1    # Main app (WPF GUI + all optimizations)
├── Launcher.bat               # Double-click launcher with auto-elevation
├── ConvertToEXE.bat           # Converts PS1 to standalone EXE
├── AutoStartCleanup.ps1       # Silent startup cleanup script
├── InstallAutoStart.bat       # Installs scheduled task for auto-cleanup
└── README.md
```

## Important Notes

- Always create a restore point before running
- Some changes require system restart
- Auto-backs up service states to C:\WinCleanOptimize_Logs\

## License

MIT - Henrique Domingues Silva
