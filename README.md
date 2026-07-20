# hacking-tools
These are 100 tools , this a tools manager to use it and you don't have to be a professional cyber securer to use these tools these tools are separated in soo many categories in cyber securety 
# 100 Tools Manager

A single bash script that gives you 100 cybersecurity tools organized into 10 categories. Type m + a number to jump directly to any tool. Auto-installs everything you need on first run.

No complex setup. No multiple commands. Just one script.

## Quick Start

sudo wget -O /usr/local/bin/i.sh https://raw.githubusercontent.com/Thechforge14/hacking-tools/main/i.sh
sudo chmod +x /usr/local/bin/i.sh
i.sh

Or download it, save it anywhere, and run:

chmod +x i.sh
./i.sh

The script will detect what tools are missing and ask if you want to install them. Say y and wait a few minutes. After that, just type i.sh whenever you want to open it.

## How to Use

You can navigate in two ways:

1. Pick a category by number:

  1 - Find stuff about the target
  2 - Check if the target is weak
  3 - Test websites and web apps
  4 - Break in and get access
  5 - Steal more stuff after breaking in
  6 - Crack passwords and logins
  7 - Hack WiFi and Bluetooth
  8 - Test phones and smart devices
  9 - Test cloud and containers
  10 - Recover deleted files and secrets

Type 1 for recon, 2 for vuln analysis, etc.

2. Jump directly to any tool with m+NUMBER:

m11  - Jump to nmap
m46  - Jump to Metasploit
m100 - Jump to foremost

Any number from 1 to 100 works.

## What's Inside

Category 1 - Find Stuff (tools 01-15): nmap, netcat, masscan, rustscan, dnsrecon, theHarvester, amass, subfinder, whois, dnsenum, fierce, dig, host, nbtscan, enum4linux

Category 2 - Check Weaknesses (tools 16-30): nikto, nuclei, wpscan, joomscan, wapiti, openvas, nessus, testssl, sslscan, log4j-scan, jexboss, droopescan, heartleech, cve-search, vulners

Category 3 - Test Websites (tools 31-45): sqlmap, gobuster, ffuf, dirb, dirsearch, wfuzz, xsstrike, xsser, commix, crlfuzz, sstimap, cmseek, wafw00f, feroxbuster, gospider

Category 4 - Break In (tools 46-60): metasploit, msfvenom, searchsploit, BeEF, evil-winrm, impacket, psexec, chisel, socat, shellter, veil, donut, ligolo, Empire, Covenant

Category 5 - Steal More (tools 61-70): mimikatz, bloodhound, winpeas, linpeas, seatbelt, chntpw, samdump2, rubeus, lazagne, creddump7

Category 6 - Crack Passwords (tools 71-80): hydra, hashcat, john, medusa, crowbar, patator, cewl, crunch, hashid, johnny

Category 7 - Hack WiFi (tools 81-87): aircrack-ng, wifite, reaver, bully, kismet, bettercap, bluetoothctl

Category 8 - Phones and IoT (tools 88-93): apktool, jadx, mobsf, frida, adb, binwalk

Category 9 - Cloud (tools 94-97): scoutsuite, prowler, trivy, kiterunner

Category 10 - Forensics (tools 98-100): steghide, zsteg, foremost

## Requirements

Kali Linux (recommended) or any Debian-based Linux. Internet connection for first-time install. Sudo access.

If you are not on Kali, the script will still install everything it can via apt. Some tools like rustscan, nuclei, and subfinder are installed from their official sources automatically.

## Tools That Are Wired Up

Currently about 25 tools have full interactive menus. The rest show a placeholder and can be wired up one at a time by requesting them.

## Notes

The script checks all tools on every launch. If anything is missing, it will ask to install. No flag files. No hidden state. Written entirely in bash. One file. No dependencies besides the tools themselves.

## License

MIT. Do whatever you want with it.
