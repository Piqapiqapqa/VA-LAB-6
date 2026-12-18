[README.md](https://github.com/user-attachments/files/36550062/README.md)# IKB21403 Vulnerability Analysis: Chapter 5 Enumeration Lab Report

|                |                                   |
| -------------- | --------------------------------- |
| **Name**       | Siti NurSyafiqah Binti Fadil      |
| **Student ID** | 52215125454                       |
| **Lab Group**  | L02-B02                           |
| **Challenges** | 1, 2, 5, 7, 9, 10, 11, 13, 16, 17 |

---

## 1. Lab Setup

| Machine | Role | IP address |
| --- | --- | --- |
| Kali Linux (VirtualBox) | Attacker (all challenges except 1) | 192.168.56.102 |
| Windows VM (VirtualBox) | Attacker (Challenge 1, nbtstat) | 192.168.56.105 |
| Metasploitable 2 (VirtualBox) | Victim | 192.168.56.104 (MAC 08:00:27:F2:07:A6) |

- **Network:** VirtualBox Host-only network (192.168.56.0/24), isolated from the real LAN.
- **Tools:** Nmap 7.991, netcat, ftp client, showmount (nfs-common), Windows nbtstat.
- **Method:** each challenge lists the objective, the command, the result, the risk and a mitigation, with a screenshot.

![Kali network configuration](images/setup-ip-a.png)

## 2. Summary of Results

| # | Challenge | Command | Key finding |
| --- | --- | --- | --- |
| 1 | NetBIOS Enumeration | nbtstat -A 192.168.56.104 | Hostname METASPLOITABLE, workgroup WORKGROUP, file server service <20> active |
| 2 | Fast Nmap Scan | nmap -n -F 192.168.56.104 | 18 open ports in the 100 most common |
| 5 | TTL OS Fingerprinting | ping -c 4 192.168.56.104 | TTL=64, so Linux/Unix |
| 7 | SMTP VRFY / EXPN | nc 192.168.56.104 25 | VRFY confirms root (252) EXPN not supported (502) |
| 9 | FTP Banner | nc -n 192.168.56.104 21 | vsFTPd 2.3.4 (known backdoor, CVE-2011-2523) |
| 10 | Anonymous FTP Login | ftp -n 192.168.56.104 | Anonymous login succeeds (230); listing is empty |
| 11 | SMB NSE Enumeration | nmap -n --script smb-os-discovery -p445 ... | Samba 3.0.20-Debian, metasploitable.localdomain |
| 13 | NFS Exports | showmount -e 192.168.56.104 | Root filesystem / exported to everyone (*) |
| 16 | Version Detection | nmap -sV -n 192.168.56.104 | 23 open ports with outdated, vulnerable versions |
| 17 | OS Detection | sudo nmap -O -n 192.168.56.104 | Linux kernel, but no exact OS match |

---

## Challenge 1: NetBIOS Enumeration

**Objective:** Enumerate NetBIOS names and services on the target to identify its hostname, workgroup, and whether file sharing is active.

**Tool and command** (elevated Command Prompt on the Windows VM):

```cmd
nbtstat -A 192.168.56.104
```

-A (capital) takes an IP address; -a takes a hostname. A prior ping to the target returned 4/4 replies, confirming reachability.

**Findings (NetBIOS Remote Machine Name Table):**

| Name | Type | Status | Meaning |
| --- | --- | --- | --- |
| METASPLOITABLE | <00> UNIQUE | Registered | NetBIOS hostname |
| METASPLOITABLE | <03> UNIQUE | Registered | Messenger service |
| METASPLOITABLE | <20> UNIQUE | Registered | **File Server service (SMB sharing active)** |
| \__MSBROWSE__ | <01> GROUP | Registered | Master browser / browse list |
| WORKGROUP | <00> GROUP | Registered | Workgroup name |
| WORKGROUP | <1D> UNIQUE | Registered | Master browser |
| WORKGROUP | <1E> GROUP | Registered | Browser election |

The MAC address field shows 00-00-00-00-00-00. The Samba name service does not return the adapter MAC in its reply. The real MAC, from Nmap, is 08:00:27:F2:07:A6 (Oracle VirtualBox virtual NIC).

![nbtstat output](images/ch01-nbtstat.png)

**Interpretation / security risk:**

- The NetBIOS name service answers unauthenticated queries and discloses the hostname (METASPLOITABLE), the workgroup (WORKGROUP), and that file sharing is enabled (<20>).
- The browser entries (__MSBROWSE__, <1D>, <1E>) reveal legacy Windows networking services that help further SMB enumeration (Challenge 11).
- An attacker can use this to build a target inventory before attacking SMB. The target runs Samba 3.x on ports 139/445.

**Mitigation:**

- Disable NetBIOS over TCP/IP where it is not needed.
- Block ports 137 to 139 and 445 with a firewall and allow only trusted hosts.
- Remove legacy WINS/NetBIOS infrastructure and use DNS for name resolution.

---

## Challenge 2: Fast Nmap Scan

**Objective:** Identify commonly open ports on the target using a fast scan.

**Command:**

```bash
nmap -n -F 192.168.56.104
```

-F scans the 100 most common ports. -n disables DNS resolution, which avoids an Nmap resolver crash in this lab network.

**Result:** The host is up (0.0011 s latency). 18 ports are open and 82 are closed. The scan took 0.13 seconds.

| Port | Service | Port | Service |
| --- | --- | --- | --- |
| 21 | ftp | 2049 | nfs |
| 22 | ssh | 2121 | ccproxy-ftp |
| 23 | telnet | 3306 | mysql |
| 25 | smtp | 5432 | postgresql |
| 53 | domain | 5900 | vnc |
| 80 | http | 6000 | X11 |
| 111 | rpcbind | 8009 | ajp13 |
| 139 | netbios-ssn | 513 | login |
| 445 | microsoft-ds | 514 | shell |

![Nmap fast scan](images/ch02-nmap-fast-scan.png)

The -sn scan above also shows the target MAC 08:00:27:F2:07:A6, which confirms the scan reached the Metasploitable VM directly.

**Analysis / risk:**

- 18 open ports on one host is a large attack surface.
- FTP (21), Telnet (23), login (513) and shell (514) send credentials and data unencrypted.
- SMB (139/445), NFS (2049) and rpcbind (111) allow further enumeration (Challenges 11 and 13).
- MySQL (3306) and PostgreSQL (5432) should not be reachable from the network.
- VNC (5900) and X11 (6000) can give remote desktop access if weakly protected.
- -F scans only the 100 most common ports, so other services are missed. The default 1000-port scan in Challenge 16 found 23 open ports, including 512, 1099, 1524, 6667 and 8180.

**Mitigation:** Disable unused services, restrict ports with a firewall, and replace FTP, Telnet and the r-services with SFTP and SSH.

---

## Challenge 5: TTL OS Fingerprinting

**Objective:** Guess the target's operating system family from the TTL value in ICMP replies.

**Command:**

```bash
ping -c 4 192.168.56.104
```

**Result:** 4 packets sent, 4 received, 0% loss, **TTL = 64**, average round-trip 3.198 ms.

![Ping showing TTL=64](images/ch05-ping-ttl-and-dns-crash.png)

**Interpretation:** By the lab's TTL table, 64 indicates **Linux/Unix**, which matches Metasploitable 2 (Ubuntu-based). TTL is only a hint, because the value can be changed and decreases by one at each router hop. A TTL of exactly 64 shows the target is on the same network segment with no hops in between.

**Mitigation:** TTL is not a strong control. Defenders can change the default TTL or filter ICMP, but this only slows basic fingerprinting.

---

## Challenge 7: SMTP VRFY / EXPN

**Objective:** Test whether the SMTP server discloses valid users through the VRFY and EXPN commands.

**Command (netcat on Kali):**

```bash
nc 192.168.56.104 25
```

Then, at the SMTP session: VRFY root, EXPN admin, QUIT.

**Findings:**

- Banner: 220 metasploitable.localdomain ESMTP Postfix (Ubuntu).
- VRFY root returned 252 2.0.0 root, so the server confirmed root as a valid local user.
- EXPN admin returned 502 5.5.2 Error: command not recognized, so EXPN is not supported.
- QUIT returned 221 2.0.0 Bye.

![SMTP VRFY and EXPN session](images/ch07-smtp-vrfy-expn.png)

**Interpretation / security risk:**

- VRFY lets an attacker confirm valid usernames without authentication, which supports brute-force and password-spraying attacks.
- Postfix answers VRFY for an existing user with 252 (not 250). The usual comparison is against an unknown user, which Postfix rejects with a 550 error. That difference is what makes the command usable for enumeration. A non-existent user was not tested in this lab.
- EXPN is disabled, which is the correct configuration.
- The banner leaks the mail server software and the hostname.

**Mitigation:**

- Disable VRFY in Postfix with disable_vrfy_command = yes.
- Keep EXPN unsupported.
- Use a generic SMTP banner (smtpd_banner).
- Restrict port 25 to trusted hosts and require authentication for relaying.

---

## Challenge 9: FTP Banner

**Objective:** Identify the FTP service and its version through banner grabbing.

**Command:**

```bash
nc -n 192.168.56.104 21
```

**Result:** The server replied immediately with 220 (vsFTPd 2.3.4), with no login needed. The service is vsFTPd, version **2.3.4**.

![FTP banner](images/ch09-ftp-banner.png)

**Interpretation / security risk:**

- A 220 code means "service ready". The server volunteers its software name and version to anyone who connects.
- Knowing the exact version lets an attacker look up known vulnerabilities.
- vsFTPd 2.3.4 is a known risky release. Copies downloaded from the project's site between 30 June and 3 July 2011 contained a backdoor (**CVE-2011-2523**) that opens a shell on port 6200. This lab step only identifies the version; no exploitation was attempted.

**Mitigation:** Upgrade to a current, trusted vsFTPd build, or replace FTP with SFTP. Hide or change the banner (ftpd_banner) and firewall port 21 from untrusted networks.

---

## Challenge 10: Anonymous FTP Login

**Objective:** Determine whether the FTP service permits anonymous authentication and what files are accessible.

**Commands:**

```bash
ftp -n 192.168.56.104
ftp> user anonymous anonymous
ftp> ls
ftp> dir
ftp> pwd
ftp> bye
```

**Findings:**

- The server asked for a password (331 Please specify the password.) and then accepted the login with 230 Login successful using the username anonymous and an arbitrary password.
- Both ls and dir completed (226 Directory send OK) but listed no files or directories, so the anonymous area is empty.
- pwd returned /, the root of the anonymous FTP area (the user's view, not the system root).
- Upload access was not tested.

![Anonymous FTP session](images/ch10-anonymous-ftp.png)

**Interpretation / security risk:**

- Anonymous access is enabled, so anyone on the network can log in without credentials.
- No data is exposed at the moment, but if files were placed in this area, anyone could read them. If anonymous upload were allowed, it could be abused to store malicious files.
- The same service runs vsFTPd 2.3.4, which has a known backdoor (CVE-2011-2523). This is a separate issue from anonymous access.

**Mitigation:**

- Disable anonymous login in vsftpd.conf (anonymous_enable=NO).
- Require authenticated users, ideally with TLS (ssl_enable=YES) to avoid cleartext credentials.
- Restrict users to their home directories (chroot_local_user=YES).
- Upgrade vsFTPd to a current version and firewall port 21 to trusted hosts.

---

## Challenge 11: SMB NSE Enumeration

**Objective:** Use Nmap NSE SMB scripts to identify the Samba version, hostname and workgroup, and enumerate SMB users.

**Commands:**

```bash
nmap -n --script smb-os-discovery -p445 192.168.56.104
nmap -n --script smb-enum-users -p445 192.168.56.104
```

**Findings:**

- Port 445 is open (microsoft-ds). The MAC is 08:00:27:F2:07:A6.
- `smb-os-discovery identified the OS as **Unix (Samba 3.0.20-Debian)**:
  - Computer name: metasploitable
  - Domain name: localdomain
  - FQDN: metasploitable.localdomain
  - System time: 2026-12-17T13:10:07-05:00
- smb-enum-users returned no users against this older Samba build.

![SMB NSE results](images/ch11-smb-nse-results.png)

**Interpretation / security risk:**

- SMB enumeration discloses the exact Samba version and host and domain naming without authentication.
- Samba 3.0.20 is an old release with known remote code execution flaws, for example **CVE-2007-2447** (the usermap_script username map flaw), which Metasploit can exploit. This is high risk.
- Although smb-enum-users returned nothing, user names can still be gathered by other means which supports password attacks.
- SMB (139/445) is a common initial access vector and should not be reachable from untrusted networks.

**Mitigation:**

- Upgrade Samba to a supported version and patch known CVEs.
- Disable guest and anonymous SMB access, require authentication and enable SMB signing.
- Restrict ports 139/445 to trusted hosts with firewall rules.
- Use strong, unique passwords and remove unused default accounts.

---

## Challenge 13: NFS Exports

**Objective:** Enumerate NFS exports on the target to identify shared filesystems and access restrictions.

**Command (showmount from nfs-common on Kali):**

```bash
showmount -e 192.168.56.104
```

**Findings:** The export list returned:

```text
/ *
```

The root filesystem / is exported to all hosts (*), with no IP or subnet restriction. NFS (2049) and rpcbind (111) were already seen as open in Challenges 2 and 16.

![showmount output](images/ch13-showmount.png)

**Interpretation / security risk:**

- Exporting / to * lets any host on the network mount the target's entire filesystem. This is a critical misconfiguration.
- Depending on the export options, an attacker could read or modify system files (for example /etc/shadow and SSH keys) and gain full control or persistence.
- No authentication or host restriction is enforced.

**Mitigation:**

- Restrict /etc/exports to specific trusted hosts or subnets, for example /export 192.168.56.0/24(ro,sync,root_squash).
- Never export /. Export only dedicated directories and use ro, root_squash    and all_squash.
- Use NFSv4 with Kerberos (sec=krb5p) where possible.
- Firewall ports 111 and 2049 to trusted hosts only, or disable NFS if it is not needed.

---

## Challenge 16: Version Detection

**Objective:** Identify the exact software versions running on the target's open ports, so known vulnerabilities can be matched to each service.

**Command:**

```bash
nmap -sV -n 192.168.56.104
```

-sV enables service and version detection. -n skips reverse DNS and avoids the resolver crash (the first attempt without -n crashed, see below).

**Findings:** 23 open ports (977 closed TCP ports not shown). Scan time 12.41 s.

| Port | Service | Version |
| --- | --- | --- |
| 21 | ftp | vsftpd 2.3.4 |
| 22 | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23 | telnet | Linux telnetd |
| 25 | smtp | Postfix smtpd |
| 53 | domain | ISC BIND 9.4.2 |
| 80 | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111 | rpcbind | 2 (RPC #100000) |
| 139 | netbios-ssn | Samba smbd 3.X to 4.X (workgroup: WORKGROUP) |
| 445 | netbios-ssn | Samba smbd 3.X to 4.X (workgroup: WORKGROUP) |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | not identified |
| 514 | shell | Netkit rshd |
| 1099 | java-rmi | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | nfs | 2-4 (RPC #100003) |
| 2121 | ftp | ProFTPD 1.3.1 |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 |
| 5432 | postgresql | PostgreSQL DB 8.3.0 to 8.3.7 |
| 5900 | vnc | VNC (protocol 3.3) |
| 6000 | X11 | access denied |
| 6667 | irc | UnrealIRCd |
| 8009 | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180 | http | Apache Tomcat/Coyote JSP engine 1.1 |

**Host info:** OS: Unix/Linux; MAC 08:00:27:F2:07:A6 (Oracle VirtualBox virtual NIC); hostnames metasploitable.localdomain and irc.Metasploitable.LAN.

First attempt (without -n), which crashed with the Nmap resolver assertion:

![nmap -sV crash without -n](images/ch16-nmap-sV-dns-crash.png)

Successful run with -n:

![nmap -sV -n results](images/ch16-nmap-sV-results.png)

**Interpretation / security risk:** Most of these services are old builds with publicly known vulnerabilities:

- **vsftpd 2.3.4 (21):** contains a backdoor (CVE-2011-2523); a username containing :) opens a shell on port 6200.
- **ProFTPD 1.3.1 (2121):** an old release with known vulnerabilities, and a second FTP daemon that should not be exposed.
- **OpenSSH 4.7p1 (22):** very old, with known vulnerabilities and weak ciphers.
- **Telnet (23) and r-services (512 to 514):** transmit credentials in cleartext and allow abuse of host-based trust.
- **Port 1524 (bindshell):** Nmap reports a root shell service listening directly.
- **Samba (139/445):** version 3.0.20 (Challenge 11) has known remote code execution flaws such as CVE-2007-2447.
- **Apache 2.2.8, Tomcat/Coyote 1.1, Java RMI (1099):** old versions with known remote code execution issues.
- **UnrealIRCd (6667):** Nmap did not report a version. Release 3.2.8.1 shipped with a backdoor (CVE-2010-2075), so the exact version should be confirmed.
- **MySQL 5.0.51a and PostgreSQL 8.3:** outdated databases that should not be network-exposed; default or weak credentials are possible.
- **NFS (2049) and rpcbind (111):** RPC enumeration can expose exported filesystems (Challenge 13).
- **VNC 3.3 (5900):** old protocol version with weak authentication. **X11 (6000):** reachable, but access was denied in this scan.
- **BIND 9.4.2:** old DNS server with known cache-poisoning and DoS issues.

Overall, the host has a very large attack surface and many services map directly to public exploits. Version detection is the step that turns "open ports" into "known exploitable software".

**Mitigation:**

- Patch or upgrade every service to a supported version.
- Remove unnecessary services entirely: Telnet, the r-services, the port 1524 bindshell, ProFTPD on 2121, Java RMI and IRC.
- Replace Telnet and FTP with SSH and SFTP, and enforce TLS.
- Require strong authentication on VNC, MySQL and PostgreSQL and set strong passwords.
- Restrict SMB, NFS, rpcbind and database ports to trusted hosts with firewall rules.
- Run periodic vulnerability scans and follow CVE advisories.

---

## Challenge 17: OS Detection

**Objective:** Attempt to identify the target's operating system through TCP/IP stack fingerprinting.

**Command** (run as root for raw packet access):

```bash
sudo nmap -O -n 192.168.56.104
```

**Findings:**

- Target 192.168.56.104, 977 closed TCP ports, MAC 08:00:27:F2:07:A6 (Oracle VirtualBox virtual NIC). Network distance: 1 hop (same host-only subnet).
- Nmap captured a TCP/IP fingerprint but reported **"No exact OS matches for host"**.
- The version scan (Challenge 16) shows Unix/Linux (cpe:/o:linux:linux_kernel), and the services (vsFTPd 2.3.4, OpenSSH 4.7p1 Debian 8ubuntu1, Apache 2.2.8 (Ubuntu), Samba 3.x, MySQL 5.0.51a-3ubuntu5) are consistent with an old Ubuntu/Debian-based Linux system which matches Metasploitable 2.

![nmap -O output](images/ch17-nmap-O.png)

**Interpretation / security risk:**

- OS fingerprinting lets an attacker identify the kernel or OS family and match kernel and userland exploits.
- Even when -O cannot name the exact OS, the service banners already disclose Linux/Ubuntu and exact package versions, so the reconnaissance value is similar.
- The host answers raw TCP probes, which shows it is directly reachable and not filtered.

**Mitigation:**

- Keep the OS and kernel patched.
- Hide or reduce banners where possible (for example Apache ServerTokens Prod and ServerSignature Off). This only slows reconnaissance and is not a real control.
- Use a firewall or IPS to restrict who can reach the host and drop unnecessary probe traffic.

---

## Troubleshooting Notes

1. **Network mode:** The first scans were run with Kali on VirtualBox NAT (10.0.2.15), which relayed traffic through the host and gave misleading results (TTL=255, "filtered" ports, no MAC address). Adding a Host-only adapter to Kali (192.168.56.102) gave direct access: TTL=64, closed ports reported as closed, and the target MAC visible.
2. **Nmap resolver crash:** Without -n, Nmap 7.991 aborted with `massdns.cc: Assertion new_reqs.empty() failed on -sn, -F, -sV and the SMB scripts (screenshots in Challenges 5, 11 and 16). Adding -n (no DNS resolution) fixed this without changing the scan results.

![Early scans crashing without -n](images/ch05-ping-ttl-and-dns-crash.png)

![SMB scripts crashing without -n](images/ch11-smb-nse-dns-crash.png)

## Overall Conclusion

Enumeration of the Metasploitable 2 host showed a large attack surface that grows more serious with each step:

1. Port and version scans found 23 open services, many of them outdated and linked to known exploits.
2. Unauthenticated services leaked information: NetBIOS names, the Samba version, SMTP user checks, the FTP version, and anonymous FTP access.
3. NFS exported the whole root filesystem to every host.

The main fixes are to patch or remove legacy services, replace cleartext protocols with encrypted ones, restrict access with firewalls, and remove unneeded exports and anonymous access.
