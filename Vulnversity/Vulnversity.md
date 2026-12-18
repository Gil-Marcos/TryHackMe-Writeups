
# Vulnversity — TryHackMe Write-up

> **Platform:** TryHackMe  
> **Room:** Vulnversity  
> **Difficulty:** Easy  
> **Operating System:** Linux  
> **Status:** Completed  
> **Date:** 18 December 2026

## Overview

The objective of this assessment was to perform a penetration test against the Vulnversity target in an authorized TryHackMe lab.

The assessment covered reconnaissance, service enumeration, vulnerability analysis, initial access, and privilege escalation.

**Scope:** TryHackMe Vulnversity room only.  
**Target:** TryHackMe lab environment.

---

## 1. Reconnaissance

### Objective
Identify open ports, running services, and service versions.

### Tool
- Nmap

### Command

```bash
sudo nmap -sV -p- --open <TARGET_IP>
```

### Findings

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 3.0.5 |
| 22/tcp | Open | SSH | OpenSSH 8.2p1 |
| 139/tcp | Open | NetBIOS-SSN | Samba smbd 4 |
| 445/tcp | Open | NetBIOS-SSN | Samba smbd 4 |
| 3128/tcp | Open | HTTP Proxy | Squid 4.10 |
| 3333/tcp | Open | HTTP | Apache 2.4.41 |

### Analysis

The web application was running on port `3333`, rather than the standard HTTP ports.

This required targeting the non-standard port during subsequent web enumeration.

**Next step:** Enumerate the web application and identify accessible directories.

---

## 2. Web Enumeration

### Objective
Discover hidden directories and identify potential entry points.

### Tool
- Gobuster

### Command

```bash
gobuster dir -u http://<TARGET_IP>:3333 -w /usr/share/wordlists/dirbuster/directory-list-1.0.txt
```

### Discovered Directories

- `/images/`
- `/css/`
- `/js/`
- `/internal/`

### Analysis

The `/internal/` directory contained a file-upload form and an `/uploads/` subdirectory.

This functionality was selected for further investigation because file-upload features can introduce security risks when file types and server-side processing are not properly restricted.

**Next step:** Investigate the upload functionality.

---

## 3. File Upload Investigation

### Objective
Determine which file extensions were accepted by the upload form and whether uploaded files were processed securely.

### Tools
- Burp Suite Intruder
- Web Browser

### Findings

Testing identified `.phtml` as an accepted file extension.

Uploaded files appeared in the `/uploads/` directory.

A controlled PHP test file was used to determine whether the web server interpreted uploaded content as executable PHP.

### Vulnerability Identified

**Unrestricted File Upload**

The application accepted a server-side script file and the web server interpreted it when accessed.

This demonstrated a file-upload vulnerability with the potential for server-side code execution.

**Security Impact:** An attacker could potentially execute commands remotely through maliciously uploaded content.

---

## 4. Initial Access — PHP Reverse Shell

### Objective
Validate the impact of the upload vulnerability and obtain an interactive session in the authorized lab.

### Tools
- PHP Reverse Shell
- Netcat

### Exploitation Summary

A PHP reverse-shell script was saved using the accepted `.phtml` extension and uploaded through the web application.

With a Netcat listener running on the testing machine, accessing the uploaded file caused the target to establish a connection back to the listener.

### Result

An interactive remote shell was obtained with the privileges of the web-server account.

Further enumeration identified the user `bill` under `/home/`.

### User Flag Location

```text
/home/bill/user.txt
```

Initial access was successfully achieved, but the shell did not yet provide root privileges.

**Next step:** Local enumeration and privilege escalation.

---

## 5. Privilege Escalation

### Objective
Identify local misconfigurations that could allow the current user to obtain elevated privileges.

### Enumeration

The SUID permission bits were enumerated to identify executables running with the file owner's effective privileges.

### Command

```bash
find / -type f -perm -4000 -exec ls -lh {} \; 2>/dev/null
```

### Findings

The investigation identified several SUID executables:

- `/bin/systemctl`
- `/usr/bin/sudo`
- `/usr/bin/passwd`
- `/bin/su`

The `/bin/systemctl` binary was identified as a notable candidate because of its SUID configuration.

### Exploitation Technique

A temporary systemd service unit was created in `/tmp`.

The service was configured to execute a command with root privileges and establish a reverse connection to the listener in the controlled lab.

The service was subsequently enabled and started through the SUID-enabled `systemctl` binary.

### Result

The reverse connection provided an interactive shell with root privileges.

### Root Flag Location

```text
/root/root.txt
```

**Privilege escalation successful — root access obtained.**

---

## 6. Attack Path Summary

The complete attack path consisted of the following stages:

1. Scanned TCP ports and identified exposed services using Nmap.
2. Identified the web application running on port `3333`.
3. Discovered the `/internal/` directory using Gobuster.
4. Identified `.phtml` as an accepted upload extension.
5. Confirmed that uploaded PHP content was interpreted by the web server.
6. Obtained initial access through a PHP reverse shell.
7. Identified the misconfigured SUID `systemctl` binary.
8. Exploited the SUID configuration to obtain root privileges.

---

## 7. Lessons Learned

### Technical Knowledge Acquired

- **Network Reconnaissance:** Understanding how to identify exposed services and non-standard ports using Nmap.
- **Web Enumeration:** Discovering hidden directories and potential attack surfaces using Gobuster.
- **File Upload Vulnerabilities:** Understanding the risks associated with insufficient file validation and server-side execution.
- **Initial Access:** Learning how reverse shells can provide interactive remote access.
- **Linux Privilege Escalation:** Understanding SUID permissions and their potential security implications.
- **GTFOBins:** Learning how legitimate Unix binaries can be abused when improperly configured.

### Security Lessons

This challenge reinforced the importance of systematic enumeration and proper Linux permission management.

It also demonstrated how multiple security weaknesses can be chained together to compromise an entire system.

---

## 8. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network reconnaissance |
| Gobuster | Web directory enumeration |
| Burp Suite Intruder | File extension testing |
| Netcat | Reverse shell listener |
| GTFOBins | Linux privilege escalation research |
| Linux CLI | System enumeration and interaction |

---

## Conclusion

Vulnversity provided practical experience with a complete penetration-testing workflow, from reconnaissance and web enumeration to initial access and privilege escalation.

One of the most important lessons was understanding how an insecure file-upload mechanism and an improperly configured SUID binary could be chained to achieve complete system compromise.

This challenge represents another step in developing my practical penetration-testing skills and strengthening my understanding of Linux security.

---

**Disclaimer:** This write-up documents activity performed exclusively in the authorized TryHackMe Vulnversity training environment. It is intended for educational purposes.
