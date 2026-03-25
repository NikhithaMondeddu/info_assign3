# info_assign3
# CyberScan – Web Application Vulnerability Scanner

##  Project Overview:

CyberScan is a web-based vulnerability scanning and risk evaluation system developed as part of Assignment 3. It integrates network scanning, vulnerability detection, risk scoring, visualization, and automated email alerts into a single dashboard.

The system scans test web applications, identifies security weaknesses, assigns severity levels, and provides actionable insights through an interactive dashboard.

---

## Features

###  Vulnerability Scanner

* Detects multiple vulnerability types:

  * Missing Security Headers
  * Server Disclosure
  * HTTP (No HTTPS)
  * Open Admin Panels
  * SQL Injection (basic check)
* Uses Nmap for network scanning
* Integrates VirusTotal API for threat intelligence
* Handles invalid/unreachable targets gracefully

---

###  Risk Evaluation Dashboard

* Built using Streamlit
* Displays:

  * Total hosts, open ports, services, risk score
  * Severity classification (Critical, High, Medium, Low, Informational)
* Interactive visualizations:

  * Severity distribution (pie chart)
  * Risk per host (bar chart)
  * Services exposure chart
* Sidebar navigation for:

  * Dashboard
  * Scan Data
  * Charts
  * Threat Intelligence
  * Alerts

---

### Email Alert System

* Automatically triggers after scan
* Sends alerts only for **High and Critical vulnerabilities**
* HTML-formatted email includes:

  * Target URL
  * Scan timestamp
  * Overall risk score
  * Table of vulnerabilities (name, severity, score)
  * Recommended actions
  * Disclaimer

---

## Technologies Used

* Python
* Streamlit
* Nmap
* Plotly
* Pandas
* Requests
* SMTP (Gmail)
* Cloudflare Tunnel (for deployment)

---

## Setup Instructions

###  Install Dependencies

pip install streamlit plotly pandas requests

Install Nmap:
sudo apt install nmap

---

### Set Environment Variables / Secrets

* VT_API_KEY
* GMAIL_SENDER
* GMAIL_PASSWORD
* GMAIL_RECIPIENT
* SCAN_TARGETS

---

### Run the Application


streamlit run dashboard.py


---

###  To Run in Google Colab

* Install cloudflared
* Start Streamlit server
* Use tunnel URL to access dashboard

---

Scan only authorized or lab environments such as:

* testasp.vulnweb.com
* testphp.vulnweb.com

---

This project was developed with assistance from AI tools (ChatGPT) for:

* UI improvements
* Code structuring
* Debugging guidance


