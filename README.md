# Port Scanner

A simple port scanner I built in Python while learning networking fundamentals. You give it an IP address and a port range, and it tells you which ports are open and what service is running on them.

---

## Why I built this

I'm transitioning from the U.S. Air Force into IT support and wanted to get a better feel for how network connections actually work under the hood. Port scanning is something IT techs deal with constantly — whether you're troubleshooting connectivity or checking what services are running on a machine — so this felt like a practical place to start.

---

## What it does

- Takes a target IP and port range as input
- Checks each port using a TCP connection
- Prints whether each port is open or closed
- Shows the service name for open ports (ssh, http, ftp, etc.)
- Timestamps the start and end of the scan

---

## How to run it

You just need Python 3 — no installs required.

```bash
python port_scanner.py
```

Then follow the prompts:

```
Enter target IP address: 192.168.1.1
Enter port range (e.g., 20-30): 20-25
```

Sample output:

```
[*] Starting scan on 192.168.1.1 at 14:32:01
[-] Port 20 is closed on 192.168.1.1
[-] Port 21 is closed on 192.168.1.1
[+] Port 22 (ssh) is open on 192.168.1.1
[-] Port 23 is closed on 192.168.1.1
[*] Scan completed at 14:32:07
```

---

## What I want to add next

- Export results to a text or CSV file
- Speed it up with multithreading
- Add UDP scanning
- Let it take a hostname instead of just an IP

---

## Heads up

Only use this on networks and systems you own or have permission to test.

---

**Nicholas Nicasio** — Air Force vet transitioning into IT  
[LinkedIn](https://www.linkedin.com/in/nicholas-nicasio-ba27a3419)
