# Ultimate Network Security Testing Tool

An **all-in-one Python-based Network Security Testing & Vulnerability Assessment Framework** developed for **authorized security testing, academic research, and defensive security analysis**.

This project integrates **network scanning, service detection, CVE vulnerability identification, GUI operation, web dashboard visualization, IDS evasion (educational), and forensic reporting** into a single unified platform.
---

## Developer Information

- **Name:** Avinash Kumar  
- **College:** Babu Banarasi Das (BBD) University, Lucknow  
- **Degree:** B.Tech (Computer Science)  
- **Domain:** Cyber Security / Network Security  

---

##  Key Features

1. Host Discovery (ICMP Ping Scan)
2. Multithreaded Port Scanning
3. Service & Version Detection
4. Nmap Integration
5. CVE Vulnerability Detection (NVD Database)
6. IDS Evasion Techniques (Educational / Defensive)
7. GUI Interface (Tkinter)
8. Web Dashboard (Flask + Chart.js)
9. Forensic PDF Report Generation
10. JSON Scan Reports
11. Windows Executable (.exe) Support

---

## Project Architecture
Ultimate-Network-Security-Tool/
│
├── ultimate_security_tool.py
├── scan_report.json
├── Forensic_Report.pdf
├── README.md
├── requirements.txt
│
├── web_dashboard/
│ ├── app.py
│ └── templates/
│ └── index.html
│
└── screenshots/
├── gui.png
├── dashboard.png
├── scan_output.png
└── pdf_report.png


---

##  Technologies Used

- Python 3
- Scapy – Packet crafting & network scanning
- Nmap – Advanced network discovery & service detection
- Flask – Web-based dashboard
- Tkinter – Desktop GUI
- Chart.js – Data visualization
- ReportLab – Forensic PDF report generation
- Requests – CVE data retrieval (NVD)

---

##  Installation & Setup

### 🔹 Prerequisites
- Python 3.x
- Nmap installed on the system
- Administrator / sudo privileges

```bash
pip install scapy python-nmap flask requests reportlab


Linux:

sudo apt install nmap

##  How to Run the Tool

🔸 CLI Mode
python ultimate_security_tool.py

🔸 GUI Mode

Choose GUI Mode when prompted.

🔸 Web Dashboard
cd web_dashboard
python app.py


Open browser:

http://127.0.0.1:5000

>>  Output Files

scan_report.json – Structured scan results

Forensic_Report.pdf – Professional forensic-style security report

Flask Dashboard – Real-time scan visualization

## IDS Evasion (Educational Use Only)

Implemented techniques:

Randomized scan delays

SYN-based scanning concepts

⚠️ These techniques are included strictly for educational and defensive research purposes.
