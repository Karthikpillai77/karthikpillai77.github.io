---
title: "EJPT-Network Based Attacks CTF 1"
published: 2026-12-03
description: "EJPT-Network Based Attacks CTF 1"
tags: [CTF, Pentest, SMB, Pivoting]
category: CTF
---

Your post content here.

Hey everyone! Welcome back to the fourth post in my eJPT walkthrough series, where we tackle a perimeter host (target1.ine.local) and pivot into a hidden internal file server. In this first part, we'll uncover a non standard diagnostic service, bypass its source port firewall filter using ncat, and capture Flag 1.

**Objective for Task 1:**

> *"Get the perimeter host to release its diagnostic token. A diagnostic service is listening, but it only responds to connections that present themselves as low-numbered, well-known traffic (like DNS) rather than a random high-numbered source port."*

**Step 1: Full Port & Service Scan with Nmap**

Because a standard top-1,000 port scan wouldn't reveal custom high-numbered services, I ran a full all ports scan with version detection and default scripts against `target1.ine.local` (`192.232.88.3`):

nmap -sV -sC -p- target1.ine.local

**Flags Explained:**

- `-sV`: **Service Version Detection.** Identifies the exact software and version running on open ports.
- `-sC`: **Default Script Scan.** Runs safe built-in NSE scripts to grab banners and service details.
- `-p-`: **Scan All Ports.** Scans all **65,535** TCP ports instead of just the default top 1,000.

**Results:**

- **Port 22 (SSH):** OpenSSH 9.6p1 Ubuntu.
- **Port 139 & 445 (SMB / NetBIOS):** Samba `smbd 4.19.5-Ubuntu` (Workgroup: `ASHCROFT`).
- **Port 199 (SMUX):** Linux SNMP multiplexer.
- **Port 13337 (Unknown Service):** A custom service listening on a high port.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/09e04bbb-2124-4079-81f3-cb1db6549f8f.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/6129ee7b-5035-47b9-ace2-ca47793ca7cf.png)

**Reading the Fingerprint Clue**

Look closely at the service fingerprint string Nmap captured on **port 13337**:

> `NETDIAG: access denied (diagnostic channel expects mgmt source port)`

Normally, when your computer connects to a server, your operating system picks a random high numbered **ephemeral source port** (like `49152`–`65535`). However, this diagnostic service inspects the incoming connection's **source port** and drops anything that doesn't look like trusted management or infrastructure traffic such as **DNS (port 53)**.

**Step 2: Spoofing the Source Port with** `ncat`

`ncat`is a versatile networking utility for reading and writing data across TCP/UDP connections. Following the clue to present our connection as well-known DNS traffic (**port 53**), I connected to `target1.ine.local` on port `13337` while forcing my local source port to 53

ncat -p 53 target1.ine.local 13337

**Flags & Parameters Explained:**

- `-p 53`: **Source Port Specification.** Binds our local outgoing connection to **TCP port 53 (DNS)** instead of a random high port.
- `target1.ine.local 13337`: **Destination Host & Port.** Connects to the `NETDIAG` service listening on port `13337`.

**Step 3: Capturing Flag 1 & Finding the Next Clue**

As soon as `ncat` connected from source port `53`,the firewall/service accepted the connection and printed the diagnostic banner:

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/1a6c90e9-a3f7-493f-a005-19bc0b53cce8.png)

**Flag 1:** `Flag1_e83c7f72bf2447fcb4e2caab143a7854`

**Why Do We Use Port** `53` **and Port** `13337`**?**

In our command `ncat -p 53 target1.ine.local 13337`, each port matches a specific clue from our scan and the task prompt:

- **Why we use** `13337` **(Destination Port):** This is the **door on the target server** where the hidden `NETDIAG` diagnostic service is listening (which we uncovered during our Nmap scan). We have to connect to `13337` because that is where the service lives.
- **Why we use** `53` **(Source Port):** The task prompt gave us a direct clue: *"it only responds to connections that present themselves as low-numbered, well known traffic (like DNS) rather than a random high numbered source port."* Normally, your computer connects using a random high source port (like `52410`), which this service rejects. Because **DNS runs on port** `53`, adding `-p 53` forces our Kali machine to send its connection *from* port `53`—presenting our traffic just like DNS so the service accepts it and releases the token.

**Task 2: Interrogating the Host's Management Layer (SNMP Enumeration)**

**Objective for Task 2:**

> *"The perimeter host is monitored. Its management layer will answer questions once you address it correctly - but it will not respond to the obvious defaults. Recover the value it expects, then pull everything the management layer is willing to disclose. One of those disclosures is a token; another is the name of an account you will want later."*

**Connecting the Clue to SNMP**

When the prompt mentions the host's **"management layer"** and tells us that it *"is monitored"* and *"will not respond to the obvious defaults,"* that is a direct pointer to **SNMP (Simple Network Management Protocol)** which we also saw hinted in Task 1's banner (`mgmt: SNMP(v1) enabled on this host`).

**What is SNMP & Which Port Does It Use?**

- **What it is:** **SNMP** is a network protocol used to monitor and manage network devices, servers, and perimeter hosts (tracking uptime, system info, running processes and custom configurations).
- **Which port it uses:** SNMP runs over **UDP port 161**
- **What "obvious defaults" means:** SNMP uses a password like key called a **community string** to grant read access. Most administrators leave it set to the obvious default `public` (or `private`), so when a prompt warns that it won't answer obvious defaults, it means we need to brute force a custom community string.

**Step 1: Scanning UDP Port 161 with Nmap**

Because Nmap scans TCP ports by default, we explicitly enabled UDP scanning (`-sU`) against port `161`:

nmap -p161 -sV -sU target1.ine.local

**Flags Explained:**

- `-p161`: **Port 161.** Targets the standard SNMP port directly for a fast scan.
- `-sV`: **Service Version Detection.** Identifies the SNMP daemon running on the port.
- `-sU`: **UDP Scan.** Tells Nmap to send UDP packets instead of TCP packets.

**Results:**

- **161/udp open (**`snmp`**):** Confirmed `net-snmp` is running and reachable on the perimeter host.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/cee74702-1c9e-4930-9015-32f5c1ba0451.png)

**Step 2: Brute-Forcing the SNMP Community String**

To recover the non default community string the server expects, I ran Nmap's built in `snmp-brute` script against UDP port 161:

nmap -p161 -sV -sU --script=snmp-brute target1.ine.local

**Flags Explained:**

- `--script=snmp-brute`: **NSE Brute-Force Script.** Automatically tests common SNMP community strings against the target until it finds one that responds.

**Results:**

- **Valid Community String Found:** `mngt` (`mngt - Valid credentials`)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/e7115717-a31d-4f8e-be14-222aeaa139cf.png)

**Step 3: Pulling System & Custom Data with** `snmpwalk`

**What is** `snmpwalk`**?**

`snmpwalk` is a command line SNMP enumeration tool that queries a target device for a tree of information using **OIDs (Object Identifiers)** numeric addresses that point to specific system details (like hostname, OS version, or custom scripts).

**1\. Checking Standard System Information (**`1.3.6.1.2.1.1`**)**

First, I queried the standard `system` MIB tree using the community string `mngt`:

snmpwalk -v2c -c mngt target1.ine.local 1.3.6.1.2.1.1

**Flags Explained:**

- `-v2c`: **SNMP Version 2c.** Specifies the SNMP protocol version to use for the query.
- `-c mngt`: **Community String.** Passes our discovered community string (`mngt`) to authenticate the request.
- `1.3.6.1.2.1.1`: **System OID.** Pulls basic host metadata (confirming `BR-EDGE01`, `noc@ashcroft.local`, and `Datacenter Rack B-14, Ashcroft Logistics HQ`).

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/e9a332f9-31ce-4748-8ef5-fb99118df17b.png)

**2\. Querying Net-SNMP Extended Commands (**`1.3.6.1.4.1.8072.1.3.2`**)**

Often, administrators configure custom `extend` scripts in `net-snmp` that expose sensitive files or maintenance notes under the Net-SNMP enterprise OID (`1.3.6.1.4.1.8072.1.3.2`):

snmpwalk -v2c -c mngt target1.ine.local 1.3.6.1.4.1.8072.1.3.2

What We Found:

1. Flag 2 Token (from /etc/snmp/.flag2): • Flag 2: Flag2_b1b09b42e7bf429d840988c55b8f900a

Service Account Clue for Later: • "MAINT: nightly backup runs as service account svc_backup (SMB + SSH on this host). Rotate pw quarterly."

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/8e8be53c-ab5d-48e8-b748-cf49e984f4cd.png)

Why Do We Use -v2c in snmpwalk?

snmpwalk requires you to specify which version of the SNMP protocol you want to speak using the -v flag.

There are three SNMP versions:

• SNMPv1 (-v1): The original version. It uses a plain text community string (mngt), but queries data slowly one item at a time.

• SNMPv2c (-v2c): An upgraded version that still uses the exact same community string (-c mngt), but adds bulk-retrieval (GetBulk) so snmpwalk can pull large trees of OIDs much faster.

• SNMPv3 (-v3): Uses encrypted usernames and passwords instead of a simple community string. How we knew to use -v2c:

1. In Task 1's diagnostic banner, we saw mgmt: SNMP(v1) enabled on this host, and snmp-brute recovered a single community string (mngt) which proves the server uses community-string authentication (v1/v2c) rather than v3 user accounts.
2. Since almost all modern net-snmp daemons supporting community strings accept v2c alongside v1 (and v2c is faster and supports 64-bit counters and extended MIB trees cleanly), -v2c is the standard default choice in penetration testing whenever you have a valid community string!

**Why Did We Use** `1.3.6.1.2.1.1` **and** `1.3.6.1.4.1.8072.1.3.2`**?**

In SNMP, information is organized like a massive upside down folder tree, and every folder has a numeric address called an **OID (Object Identifier)**. Instead of dumping thousands of network statistics, pentesters and CTF players target specific high value OIDs first:

- `1.3.6.1.2.1.1` **(The "System Info" Branch):**
  - **What it is:** The standard MIB-2 `system` branch present on almost every SNMP enabled device.
  - **Why we check it first:** It acts as a quick "sanity check" to confirm our community string (`mngt`) works, and immediately reveals basic host details like the OS version, hostname (`BR-EDGE01`), contact email (`noc@ashcroft.local`), and physical location.
- `1.3.6.1.4.1.8072.1.3.2` **(The Net-SNMP** `extend` **Script Branch):**
  - **What it is:** `8072` is the vendor number for **Net-SNMP** (the Linux SNMP daemon we saw in our Nmap scan: `net-snmp`), and `.1.3.2` (`nsExtendObjects`) is where custom administrator scripts live.
  - **Why it's a huge CTF target:** Linux admins frequently use the `extend` directive in `/etc/snmp/snmpd.conf` to run custom shell commands or expose status files over SNMP. In CTFs, whenever you see `net-snmp` on a Linux host, querying `1.3.6.1.4.1.8072.1.3.2` is one of the very first places to look because hidden flags, custom scripts and hardcoded credentials are often exposed right there!

*(Pro-Tip for Readers: Other common CTF OIDs to keep in your notes are* `1.3.6.1.2.1.25.4.2.1.2` *for running processes and* `1.3.6.1.2.1.25.4.2.1.5` *for process arguments which often leak plaintext passwords in command line flags!)*

**Task 3: Enumerating File Services Without Credentials (Anonymous SMB Access)**

**Objective for Task 3:**

> *"The perimeter host shares files. Some of what it shares is available to anyone who asks, with no authentication at all. Enumerate the file services, identify which of them will talk to an unauthenticated client, and read what was left in the open."*

**Connecting the Clue to SMB / Samba**

When the prompt mentions **"file services"** on our perimeter host (`192.232.88.3`), that points straight back to **Samba / SMB** on **TCP ports 139 and 445**, which we discovered during our initial Nmap scan.

And when it says some shares are available *"with no authentication at all,"* it is telling us to test for **null session (anonymous) access** using `smbclient` without providing a username or password.

**Step 1: Listing Available SMB Shares Anonymously**

To see what shares were hosted on `192.232.88.3` without logging in, I ran `smbclient` with the `-L` and `-N` flags:

smbclient -L //192.232.88.3 -N

**Flags Explained:**

- `-L`: **List Shares.** Queries the server for all available network shares.
- `-N`: **No Password.** Suppresses the password prompt to test anonymous (null session) access.

**Results:**\
Along with the standard `IPC$` administrative share, the server listed two custom disk shares:

- `public` *(Comment: Public Staff Notices)* — Readable without a password.
- `backup` *(Comment: Backup Operators Only)* — Restricted to authenticated users (which connects right back to the `svc_backup` account we found in Task 2!).

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/a644f299-94c7-4df2-8eca-ba2236c092fe.png)

**Step 2: Connecting to the** `public` **Share & Downloading the File**

Next, I connected directly to the `public` share using anonymous access (`-N`), listed the files inside using `ls`, and downloaded `notice_to_staff.txt` with `get`:

smbclient //192.232.88.3/public -N\

Inside the interactive `smb: \>` prompt:

ls

get notice_to_staff.txt

exit

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/e3c0cf6c-fce4-462e-bb7a-708389a89de4.png)

**Step 3: Reading** `notice_to_staff.txt` **to Capture Flag 3**

Back on my Kali terminal, I read the downloaded file using `cat`:

What We Found:

1. Confirmation for Later: The notice confirmed that the restricted backup share requires credentialed access (Backup Operators: use the restricted 'backup' share), tying together our svc_backup clue from Task 2.
2. Flag 3 Token: • Flag 3: Flag3_4ca9a907cb71447d926d459b19fc6b2b

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/a9b3c85e-3ab1-4bb6-b9d3-afa5cc461a50.png)

**Task 4: Authenticating to the Restricted** `backup` **Share**

**Objective for Task 4:**

> *"Not everything on the host is public. One share is reserved for a specific account. Between what the management layer told you and what the file services confirm, you know who that account is - now find a way to authenticate as them and read the restricted material. It also tells you where to go next."*

**Connecting the Clues**

Putting together everything we uncovered in Tasks 2 and 3 gave us a clear target:

- **From Task 2 (SNMP):** We learned that nightly backups run under the service account `svc_backup` (`SMB + SSH on this host`).
- **From Task 3 (SMB):** We saw a restricted share named `backup` (`Backup Operators Only`).

Now we just needed to verify share permissions, enumerate local users, brute-force `svc_backup`'s password, and read what's inside `backup`.

**Step 1: Verifying Share Access Permissions with Nmap (**`smb-enum-shares`**)**

First, I used Nmap's `smb-enum-shares` script on ports `139` and `445` to confirm the exact access levels for anonymous/guest users across all shares:

nmap -p 139,445 --script smb-enum-shares 192.232.88.3

**Flags Explained:**

- `-p 139,445`: Scans only the NetBIOS (`139`) and SMB (`445`) ports.
- `--script smb-enum-shares`: Enumerates every SMB share along with its local server path, comment, and anonymous/current-user permissions.

**Results:**

- `\\192.232.88.3\public`: `Anonymous access: READ/WRITE`
- `\\192.232.88.3\backup`: `Anonymous access: <none>` — confirming valid credentials are strictly required.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b1eb23b6-e8f0-4fca-9bba-7b6793051d5c.png)

**Step 2: Enumerating Local Users via RID Cycling (**`enum4linux`**)**

Next, I ran `enum4linux` with RID cycling (`-r`) to confirm all valid local usernames on the machine:

enum4linux -r 192.232.88.3

**Results:**\
`enum4linux` listed four local account and specifically showed `svc_backup` as a valid SMB user under the Samba domain SID (`BR-EDGE01\svc_backup`):

- `ubuntu`
- `svc_netdiag`
- `smbpublic`
- `svc_backup`

I saved these four usernames into a file named `/root/uname.txt` so we could brute force them cleanly.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/c90031bd-f0b8-41b7-96d5-1996f95e7095.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/8f233cfd-f94d-490c-a746-5e8d6d304a25.png)

**Step 3: Brute-Forcing** `svc_backup`**'s Password with Hydra**

Using our username list (`/root/uname.txt`) and Metasploit's `unix_passwords.txt` wordlist, I ran **Hydra** against the SMB service:

hydra -L /root/uname.txt -P /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt target1.ine.local smb

**Flags Explained:**

- `-L /root/uname.txt`: Tests the four enumerated usernames.
- `-P <wordlist>`: Tests common passwords from `unix_passwords.txt`.
- `smb`: Targets the SMB service on port `445`.

**Brute-Force Results:**\
Hydra quickly cracked the password for `svc_backup`:

- **Valid Credentials:** `svc_backup : chocolate`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/ce04ab1b-5cfc-4ba1-bff7-400905dcffb8.png)

**Step 4: Accessing the** `backup` **Share & Capturing Flag 4**

With `svc_backup:chocolate`in hand, I authenticated to the restricted `backup` share using `smbclient`:

smbclient //192.232.88.3/backup -U 'svc_backup'

Inside the `smb: \>` prompt, I listed the directory contents (`ls`) and downloaded `backup_notes.txt` (`get`):

ls

get backup_notes.txt

exit

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b1ff6f38-ebc7-49ae-b9c7-cfed627f683b.png)

cat backup_notes.txt

What We Found:

1. Flag 4 Token: • Flag 4: Flag4_104270f1332345579f9b2664d717a375
2. Pivoting Instructions for Task 5:

Internal targets reached from this host during nightly jobs: FILE02 target2.ine.local

Note: FILE02 only accepts file share connections originating FROM this host (BR-EDGE01). Direct access from anywhere else is refused. Maintenance is performed by hopping through this host (svc_backup has SSH here).

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/e146b588-6acf-4922-a6ab-79c43d87b191.png)

**Task 5: Pivoting to the Internal File Server (**`target2.ine.local`**)**

**Objective for Task 5:**

> *"There is a second server that you cannot reach from where you are standing. However, the internal server trusts your foothold on the perimeter host. Use that foothold to route into the internal server, enumerate what it offers, and read the token held on the share that needs no credentials. Adding to the complexity, the file server may not be accessible by its hostname, you may need to find its IP on the network."*

Before jumping into pivoting, let's connect the exact trail of breadcrumbs that led us here:

1. Task 2 (SNMP): Revealed the maintenance note: "nightly backup runs as service account svc_backup (SMB + SSH on this host)."
2. Task 4 (SMB Brute-Force & backup_notes.txt): Cracked svc_backup's password (chocolate) and found the exact instructions inside backup_notes.txt:

"Note: FILE02 only accepts file share connections originating FROM this host (BR-EDGE01). Direct access from anywhere else is refused. Maintenance is performed by hopping through this host (`svc_backup` has SSH here)."

This told us two critical things:

- We can log directly into `target1.ine.local` over SSH as

  `svc_backup:chocolate`.
- Because `target2.ine.local` (`FILE02`) sits on an isolated internal subnet and only trusts traffic coming from `target1.ine.local`, we need to **pivot** through `target1.ine.local` using an SSH SOCKS proxy!

**Step 1: Logging Into** `target1.ine.local` **via SSH & Discovering the Internal Network**

First, I logged into the perimeter host via SSH using `svc_backup` and the password `chocolate`:

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/8ba324e0-dfe4-4796-b7ff-0926c5f0716c.png)

Once inside `target1`, I checked its network interfaces (`ip a`) and routing table (`ip route`) to see which internal networks it was connected to:

ip a

ip route

**What We Found:**

- `eth0` **(**`192.192.10.3/24`**):** The external/perimeter network interface facing our Kali machine.
- `eth1` **(**`192.243.48.2/24`**):** A second network interface connected to an internal subnet (`192.243.48.0/24`) that our Kali machine cannot reach directly!

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b2be5908-91c3-488b-8419-56b428094d2d.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b79a518c-3454-4938-b705-55a745e2e3e1.png)

**Resolving** `target2.ine.local`**'s Internal IP Address**

Since the prompt warned that `target2.ine.local` might not resolve by hostname from our Kali machine, I resolved its IP directly from inside `target1` using `getent hosts`:

getent hosts target2.ine.local

**Result:**

`target2.ine.local` **IP Address:** `192.243.48.3`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/6fe40b99-aa64-4dac-a6a8-b9b94df287b6.png)

**Step 2: Setting Up an SSH SOCKS Proxy & Configuring** `proxychains`

**What is SSH Dynamic Port Forwarding (**`ssh -D`**)?**

Using `ssh -D 1080`, SSH creates a local **SOCKS5 proxy** on port `1080` of our Kali machine. Any tool we route through `127.0.0.1:1080` will have its network traffic tunneled securely through `target1.ine.local`making our packets appear to `192.243.48.3` as if they originated directly from `target1`!

On my Kali machine, I opened a SOCKS tunnel on port `1080`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/f002d073-d3dd-4e51-ab76-e5b3a7dbe535.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/205ea603-1958-41ed-95ee-03bf4402a88d.png)

**Configuring** `/etc/proxychains4.conf`

Next, I opened a new terminal tab on Kali and edited `/etc/proxychains4.conf` so `proxychains` knows to forward our commands through our local SOCKS5 proxy:

nano /etc/proxychains4.conf

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b076605d-0ce3-4388-86e2-edf302dd537b.png)

Inside the configuration file, I made sure:

1. dynamic_chain is uncommented (and strict_chain is commented out with #).
2. Under \[ProxyList\] at the bottom, socks5 127.0.0.1 1080 is added

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/ab304377-ffe4-4b83-825d-a424c7ba1a3e.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/5aac8e00-1c46-4af8-b169-79837708253c.png)

**Step 3: Enumerating the Internal File Server (**`192.243.48.3`**) via** `proxychains`

Now, by simply putting `proxychains` in front of `smbclient`, we can enumerate shares on the hidden internal server (`192.243.48.3`) right from our Kali terminal:

proxychains smbclient -L //192.243.48.3/ -N

**Results:**

- `dropbox` *(Comment: Internal Dropbox)* — Accessible without credentials!
- `sql-backups` *(Comment: SQL Backups (Restricted))* — Restricted share.
- `IPC$` — Default administrative share.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/b66f0d0b-129a-426e-8b2c-0e44cee7f95c.png)

\
**Step 4: Accessing** `dropbox` **& Downloading** `README.txt`

Finally, I connected to the unauthenticated `dropbox` share through `proxychains`, listed its contents (`LS`), and downloaded `README.txt` (`get`):

proxychains smbclient [//192.243.48.3/dropbox](//192.243.48.3/dropbox) -N

Inside the `smb: \>` prompt:

ls

get README.txt

exit

Reading `README.txt` locally with `cat README.txt` revealed the final token (**Flag 5**) on the internal file server!

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/36c7c1d7-9564-4bd8-9191-c85eaf548fdd.png)

What We Found:

1. Flag 5 Token: • Flag 5: Flag5_a930c02537514aaabe0da48022a82545
2. Bonus Credentials for the Restricted Share (sql-backups):

restricted share : sql-backups

account : db_admin

password : Sql!Backup2024

**Task 6: Breaking Into the Restricted Database Share (**`sql-backups`**)**

**Objective for Task 6:**

> *"The internal server keeps its database exports behind a credentialed share. The credentials for it are closer than you think - you passed them on the way in. Authenticate to the restricted share and recover the final token."*

**Connecting the Clue**

As the prompt hinted, we already passed the credentials on the way in—right inside `README.txt` from the guest-readable `dropbox` share in Task 5:

- **Restricted Share:** `sql-backups`
- **Username:** `db_admin`
- **Password:** `Sql!Backup2024`

**Step 1: Authenticating to** `sql-backups` **via** `proxychains`

Because `192.243.48.3` (`FILE02`) only accepts connections tunneled through our perimeter pivot host (`target1.ine.local`), I kept our `ssh -D 1080` SOCKS proxy running and connected to the `sql-backups` share using `proxychains` and `smbclient`:

proxychains smbclient [//192.243.48.3/sql-backups](//192.243.48.3/sql-backups) -U db_admin

**Step 2: Downloading** `db_export.txt` **& Capturing Flag 6**

Once authenticated to the `smb: \>` prompt, I listed the share contents (`ls`), downloaded `db_export.txt` (`get`), and exited the session (`exit`):

ls

get db_export.txt

exit

This revealed the sixth and final token (**Flag 6**):

- **Flag 6:** `Flag6_d5c00922ff664c4ea293f69bcb9efbc2`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/ce20694c-3370-4c92-ba9c-54f53bde646a.png)

Thanks for following along with this fourth eJPT walkthrough...

---
