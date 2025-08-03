Welcome to the SafeBrowse wiki!


SafeBrowse is a Python-based security and web protection application developed as a learning project by a student developer. It is designed to block inappropriate websites, scan for malware and phishing files, and enhance PC safety. The tool features a simple Tkinter-based graphical interface and is currently in beta.


Disclaimer: SafeBrowse is intended for educational purposes only and should not be considered a replacement for professional antivirus or security solutions.


Overview
SafeBrowse provides basic protection against harmful websites and suspicious files. It works by modifying the system's hosts file to block access to adult or malicious domains and uses real-time file scanning to detect potential threats. The application also includes quarantine management, USB device monitoring, and planned integration with VirusTotal for cloud-based threat analysis.


Features
🚫 Website Blocker – Blocks adult, harmful, or hacked websites via the hosts file.

🔍 Real-time File Scanning – Uses Watchdog to monitor file changes and scan for threats.

💣 Quarantine System – Moves suspicious files to a hidden quarantine folder for review.

📦 USB Detection & Scanning – Automatically scans newly connected USB drives.

📄 Activity Logs – Keeps records of blocked websites and detected threats.

☁️ VirusTotal Hash Checking – (Planned) Compare file hashes against VirusTotal’s database.

🖥️ GUI – Built using Tkinter for easy user interaction.

📂 .exe Conversion – Bundled with PyInstaller for smooth Windows usage.

Technologies Used
Programming Language: Python 🐍

Libraries & Tools:

Tkinter (GUI)

Watchdog (real-time monitoring)

hashlib, os, shutil, datetime

VirusTotal API (planned)

PyInstaller (Windows executable packaging)

How to Use
Download the .7z file and extract it.

Run main.py or use the provided .exe version.

Control the app via the GUI:

Start/stop protection

View logs

Manage quarantine (restore/delete files)

Browse with increased safety.

Development Status
Current Version: Beta

Upcoming Features:

Real-time protection enhancements

Full VirusTotal API integration

Cloud-based threat scanning

See Also
Hosts file blocking

Real-time file monitoring

Python GUI development