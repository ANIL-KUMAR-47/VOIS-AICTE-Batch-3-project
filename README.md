# 🔍 Multi-threaded Network Port Scanner with GUI (Python)

## 📌 Project Overview

This project is a **Network Port Scanner** developed using Python with a simple and user-friendly **Tkinter GUI**.
It scans a target system to identify **open ports** and the services running on them.

The scanner uses **multi-threading** to perform fast and efficient scanning.

---

## 🎯 Features

* Scan any IP address or hostname
* Custom port range selection
* Multi-threaded scanning for faster results
* Displays open ports with service names
* Real-time progress tracking
* Stop scan option
* Save results to a file
* Simple GUI using Tkinter

---

## 🛠️ Technologies Used

* Python
* Tkinter (GUI)
* Socket Programming
* Threading

---

## ⚙️ How It Works

1. User enters target IP/hostname and port range.
2. Program resolves the hostname to IP.
3. Multiple threads scan ports simultaneously.
4. If a port is open, it is displayed with service name.
5. Results are shown in GUI and can be saved.

---

## ▶️ How to Run the Project

### Step 1: Install Python

Make sure Python is installed:

```bash
python --version
```

### Step 2: Save the Code

Save the file as:

```bash
port_scanner.py
```

### Step 3: Run the Program

```bash
python port_scanner.py
```

---

## 🧪 Example Input

* Target: `scanme.nmap.org`
* Start Port: `1`
* End Port: `1000`

---

## 📊 Output

* Displays open ports like:

```
[+] Port 80 (HTTP) is open
[+] Port 22 (SSH) is open
```

---

## ⚠️ Disclaimer

This tool is intended for **educational purposes only**.
Do not scan unauthorized systems. Always ensure you have permission before scanning any network.

---

## 🚀 Future Enhancements

* Add UDP port scanning
* Improve GUI design
* Export results in CSV format
* Add vulnerability detection
* Add IP range scanning

---

## 👨‍💻 Author

**Anil Kumar**

-------------
