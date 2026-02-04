# 🔍 ProcWatch

A powerful, cross-platform system process monitoring tool with both GUI and TUI interfaces. Monitor your system's performance, track running processes, and manage system resources with ease.

## ✨ Features

- **Real-time System Monitoring**
  - CPU usage and frequency tracking
  - Memory utilization metrics
  - Disk usage statistics
  - Network activity (sent/received data)
  - System uptime monitoring
  - Battery status (for laptops)

- **Process Management**
  - View all running processes with detailed information
  - Sort processes by PID, name, CPU usage, memory, disk I/O, or network connections
  - Kill/terminate processes directly from the interface
  - Monitor per-process CPU and memory consumption

- **Two Interface Options**
  - **GUI Version** (`ProcWatch.py`) - Modern PyQt6-based graphical interface
  - **TUI Version** (`ProcWatchNanoV2.4.py`) - Terminal-based interface using Textual with rich formatting

## 📋 Requirements

- Python 3.7 or higher
- Operating System: Windows, Linux, or macOS

### Dependencies

**For GUI Version:**
```bash
pip install pyqt6 psutil
```

**For TUI Version:**
```bash
pip install textual rich psutil
```

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sahirulhassan/ProcWatch.git
   cd ProcWatch
   ```

2. **Install dependencies:**
   
   For GUI version:
   ```bash
   pip install pyqt6 psutil
   ```
   
   For TUI version:
   ```bash
   pip install textual rich psutil
   ```

## 💻 Usage

### GUI Version (Recommended for Desktop)

Run the PyQt6-based graphical interface:

```bash
python ProcWatch.py
```

**Features:**
- Clean, modern graphical interface
- Point-and-click process management
- Auto-refresh every 10 seconds
- Easy process termination with confirmation dialogs

### TUI Version (Terminal Interface)

Run the terminal-based interface:

```bash
python ProcWatchNanoV2.4.py
```

**Features:**
- Runs in your terminal with rich formatting
- Keyboard shortcuts for sorting processes:
  - Press `1` - Sort by PID
  - Press `2` - Sort by Name
  - Press `3` - Sort by Status
  - Press `4` - Sort by CPU Usage (default)
  - Press `5` - Sort by Memory
  - Press `6` - Sort by Disk I/O
  - Press `7` - Sort by Network Connections
- Color-coded metrics for easy visualization
- Auto-refresh every 8 seconds
- Shows top 50 processes

## 📊 System Metrics Displayed

Both versions display comprehensive system information:

- **Username** - Current logged-in user
- **Uptime** - How long the system has been running
- **CPU Cores** - Physical and logical core count
- **CPU Frequency** - Current and maximum frequency
- **CPU Usage** - Current CPU utilization percentage
- **Memory Usage** - RAM utilization percentage
- **Disk Usage** - Storage space used
- **Battery Status** - Battery percentage (if available)
- **Network Activity** - Data sent and received
- **Total Processes** - Number of running processes
- **Network Connections** - Active network connections

## 🛠️ Process Information

Each process displays:

- **PID** - Process ID
- **Name** - Process name
- **Status** - Current status (running, sleeping, etc.)
- **CPU %** - CPU usage percentage
- **Memory** - Memory consumption in MB
- **Disk I/O** - Disk read operations in MB
- **Connections** - Number of network connections

## 📝 Notes

- **Permissions:** Some processes may require elevated privileges (administrator/root) to view or terminate.
- **Platform-specific:** Disk usage defaults to "C:/" on Windows. For Linux/macOS, modify the disk path in the code:
  - In `ProcWatch.py` (line 29) and `ProcWatchNanoV2.4.py` (line 31)
  - Change `"C:/"` to `"/"` for Unix-based systems
- **Auto-refresh:** GUI version refreshes every 10 seconds, TUI version every 8 seconds.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/sahirulhassan/ProcWatch/issues).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sahirul Hassan**

- GitHub: [@sahirulhassan](https://github.com/sahirulhassan)

## 🙏 Acknowledgments

- Built with [PyQt6](https://www.riverbankcomputing.com/software/pyqt/) for the GUI version
- Built with [Textual](https://github.com/Textualize/textual) for the TUI version
- System information provided by [psutil](https://github.com/giampaolo/psutil)

---

⭐ If you find this project useful, please consider giving it a star!