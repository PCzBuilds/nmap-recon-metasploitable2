Starting Nmap 7.95 ( https://nmap.org )# Nmap Reconnaissance — Metasploitable2

First reconnaissance scan against a purposely vulnerable target
(Metasploitable2), run from the host machine (Parrot OS) using nmap
directly — no exploitation framework involved at this stage.

## Command used

    sudo nmap -sV 192.168.x.x

`-sV` performs service/version detection in addition to basic port
discovery, interacting with each open port to identify the exact
software version running behind it.

## Full scan output

    Starting Nmap 7.95 ( https://nmap.org )
    Nmap scan report for 192.168.x.x
    Host is up (0.00085s latency).
    Not shown: 977 closed tcp ports (reset)
    PORT     STATE SERVICE     VERSION
    21/tcp   open  ftp         vsftpd 2.3.4
    22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
    23/tcp   open  telnet      Linux telnetd
    25/tcp   open  smtp        Postfix smtpd
    53/tcp   open  domain      ISC BIND 9.4.2
    80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
    111/tcp  open  rpcbind     2 (RPC #100000)
    139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
    445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
    512/tcp  open  exec        netkit-rsh rexecd
    513/tcp  open  login
    514/tcp  open  tcpwrapped
    1099/tcp open  java-rmi    GNU Classpath grmiregistry
    1524/tcp open  bindshell   Metasploitable root shell
    2049/tcp open  nfs         2-4 (RPC #100003)
    2121/tcp open  ftp         ProFTPD 1.3.1
    3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
    5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
    5900/tcp open  vnc         VNC (protocol 3.3)
    6000/tcp open  X11         (access denied)
    6667/tcp open  irc         UnrealIRCd
    8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
    8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
    MAC Address: 52:54:00:D8:3D:D2 (QEMU virtual NIC)
    Service Info: Hosts: metasploitable.localdomain, irc.Metasploitable.LAN;
    OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

## Notable findings

- **vsftpd 2.3.4 (port 21)** — this exact version was affected by a
  supply-chain compromise in 2011: the official source tarball was
  replaced on the distribution server with a version containing a
  deliberate backdoor (CVE-2011-2523), not a code bug.
- **Bindshell "Metasploitable root shell" (port 1524)** — nmap
  identified an already-open root shell, left exposed intentionally
  by the target for training purposes.
- **UnrealIRCd (port 6667)** — another historically documented
  backdoored distribution, conceptually similar to the vsftpd case.
- **MySQL 5.0 (port 3306)** — commonly configured with an
  unauthenticated root account on this target, a configuration
  weakness rather than a code vulnerability.
- **NFS (port 2049)**, combined with `rpcbind` (port 111) — potential
  for insecure export configuration (e.g. `no_root_squash`), which
  can allow unauthenticated remote root-level file access.
- **Telnet (port 23)** and the legacy `r`-commands (512/513/514) —
  transmit credentials and data unencrypted, trivially interceptable.

## Next steps

- Exploit the vsftpd 2.3.4 backdoor in a controlled way and document
  the process (Project 3).
- Investigate MySQL and NFS misconfigurations as a secondary path.
