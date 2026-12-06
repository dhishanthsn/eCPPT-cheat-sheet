<!-- Synced from Notion: all_in_one_windows. Last edited: unknown -->

# all\_in\_one\_windows — Windows eCPPT Notes

<blockquote>
Windows commands, security concepts and host-enumeration notes.

<b>Format:</b> command → detailed walkthrough. Explain the process, expected output, interpretation, next step and troubleshooting path. Keep the wording beginner-friendly and point-to-point; use more lines whenever needed.

<b>Lab rule:</b> Use only systems you own or are authorised to test. Prefer read-only checks. Take a VM snapshot before configuration changes.

The original module order is retained. Explanations, decision flows and troubleshooting paths have been expanded; use the Operator Playbook first, then follow the relevant module.
</blockquote>

## 1. Windows fundamentals

| Term | Simple meaning |
| --- | --- |
| Kernel mode | Core Windows code that manages hardware, memory and processes |
| User mode | Where normal applications and most services run |
| Service Control Manager (SCM) | Starts, stops and manages Windows services |
| NTFS | Windows filesystem with permissions, ownership and auditing |
| Registry | Database for Windows and application configuration |
| LSASS | Process responsible for important local security and authentication functions |
| UAC | Helps control when an application receives administrative rights |
| Access token | Stores a process/user identity, groups, privileges and integrity level |
| ACL / ACE | ACL is the permission list; an ACE is one allow/deny entry |
| Inheritance | Permissions passed from a parent object to child files/folders |
| Effective access | What an identity can actually do after group membership and ACL rules are applied |
| PowerShell | Shell that passes objects through its pipeline |
| CMD | Command Prompt; its pipelines mainly pass text |

### Important Windows paths

| Path | What to look for |
| --- | --- |
| <code>C:\Windows\System32</code> | Core Windows binaries, services and libraries |
| <code>C:\Windows\SysWOW64</code> | 32-bit system components on 64-bit Windows |
| <code>C:\Program Files</code> | Common 64-bit application location |
| <code>C:\Program Files (x86)</code> | Common 32-bit application location |
| <code>C:\ProgramData</code> | Shared application data and configuration |
| <code>%APPDATA%</code> / <code>%LOCALAPPDATA%</code> | Per-user application data |
| <code>%TEMP%</code> | Temporary files; inspect context and permissions |
| <code>C:\Windows\System32\Tasks</code> | Scheduled-task definition files |

## 2. CMD quick reference

| Command | What it does |
| --- | --- |
| <code>whoami</code> | Shows the current account |
| <code>whoami /all</code> | Shows account, SID, groups, privileges and integrity information |
| <code>whoami /user</code> | Shows the current user's SID |
| <code>whoami /groups</code> | Lists group memberships |
| <code>whoami /priv</code> | Lists privileges in the current token |
| <code>hostname</code> | Shows the computer name |
| <code>ver</code> | Shows the Windows version string |
| <code>systeminfo</code> | Shows OS, build, hardware and hotfix information |
| <code>set</code> | Lists environment variables |
| <code>dir /a</code> | Lists files, including hidden and system entries |
| <code>ipconfig /all</code> | Shows IP, DNS, DHCP and adapter details |
| <code>route print</code> | Displays the routing table |
| <code>arp -a</code> | Displays the local ARP cache |
| <code>netstat -ano</code> | Shows connections, listening ports and owning PIDs |
| <code>tasklist /v</code> | Lists processes with detailed information |
| <code>tasklist /svc</code> | Maps processes to hosted services |
| <code>sc.exe query state= all</code> | Lists Windows services and their states |
| <code>sc.exe qc Spooler</code> | Shows the Spooler service configuration |
| <code>net user</code> | Lists local user accounts |
| <code>net localgroup</code> | Lists local groups |
| <code>net localgroup Administrators</code> | Shows local Administrators group members |
| <code>schtasks /query /fo LIST /v</code> | Lists scheduled tasks with detailed properties |
| <code>icacls C:\Lab</code> | Displays NTFS permissions on the specified path |
| <code>reg query "HKLM\SOFTWARE"</code> | Reads registry keys and values |
| <code>cmdkey /list</code> | Lists saved credential target names, not plaintext passwords |

<b>CMD output operators</b>

| Operator | Meaning |
| --- | --- |
| <code>></code> | Writes output to a file, replacing existing content |
| <code>>></code> | Appends output to a file |
| <code>2></code> | Redirects error output |
| <code>&&</code> | Runs the next command only if the previous command succeeds |
| <code>&#124;&#124;</code> (double-pipe) | Runs the next command only if the previous command fails |
| <code>&</code> | Runs commands sequentially regardless of success |

Example evidence capture:

```shell
whoami /all > identity.txt
systeminfo > system.txt
ipconfig /all > network.txt
tasklist /svc > processes-services.txt
```

<b>What does it do?</b> Runs a baseline host-enumeration set and saves identity, operating-system, network and process/service output to separate text files. Store the output securely because it contains host details.

Each command saves its output to a separate text file.

## 3. PowerShell quick reference

### Learn the shell

| Command | What it does |
| --- | --- |
| <code>$PSVersionTable</code> | Shows PowerShell edition and version |
| <code>Get-Command Get-Process</code> | Finds command details and available parameters |
| <code>Get-Help Get-Process -Examples</code> | Shows usage examples |
| <code>Get-Process \| Get-Member</code> | Shows properties and methods returned by a command |
| <code>Get-Alias</code> | Lists command aliases |
| <code>Get-ExecutionPolicy -List</code> | Shows execution-policy settings by scope |

PowerShell commands usually follow <code>Verb-Noun -Parameter Value</code>.

<b>Compatibility note — LocalAccounts:</b> <code>Get-LocalUser</code>, <code>Get-LocalGroup</code> and <code>Get-LocalGroupMember</code> belong to the Microsoft.PowerShell.LocalAccounts module. The module is included with Windows PowerShell 5.1 on supported 64-bit Windows systems, but Microsoft’s cmdlet-version table does not list it as a built-in PowerShell 7 module. If you use <code>pwsh</code> and these commands are missing, switch to 64-bit Windows PowerShell 5.1 for this task or use CMD/CIM-based inventory; do not assume the cmdlet is universally available.

### Common enumeration commands

| Command | What it does |
| --- | --- |
| <code>Get-ComputerInfo</code> | Shows broad OS and hardware information |
| <code>Get-CimInstance Win32_OperatingSystem</code> | Reads OS version, build and boot information |
| <code>Get-CimInstance Win32_ComputerSystem</code> | Shows computer and domain details |
| <code>Get-LocalUser</code> | Lists local user accounts |
| <code>Get-LocalGroup</code> | Lists local groups |
| <code>Get-LocalGroupMember -Group Administrators</code> | Lists local Administrators members |
| <code>Get-Process</code> | Lists running processes |
| <code>Get-Service</code> | Lists Windows services |
| <code>Get-NetIPConfiguration</code> | Shows network interface configuration |
| <code>Get-NetTCPConnection</code> | Shows TCP connections and listening sockets |
| <code>Get-NetRoute</code> | Shows network routes |
| <code>Get-Acl -LiteralPath 'C:\Lab'</code> | Reads file/directory permissions |
| <code>Get-ItemProperty 'HKLM:\SOFTWARE\Example'</code> | Reads registry values |
| <code>Get-ScheduledTask</code> | Lists scheduled tasks |
| <code>Get-WinEvent -LogName System -MaxEvents 20</code> | Reads recent System log events |
| <code>Get-HotFix</code> | Lists hotfix records exposed by this cmdlet |

### Pipeline example

```powershell
Get-Process |
    Where-Object { $_.CPU -gt 10 } |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

<b>What does it do?</b> Filters process objects, sorts by CPU time and displays the top ten. The CPU property is cumulative processor time, not a live CPU percentage.

- <code>Where-Object</code> — keeps objects matching the condition.
- <code>Sort-Object</code> — sorts the results by CPU use.
- <code>Select-Object</code> — displays only the chosen fields and first 10 results.

Use <code>Format-Table</code> or <code>Format-List</code> only for display at the end of a pipeline. Use <code>Export-Csv</code> to save structured results.

## 4. Identity, tokens and permissions

- <b>Security principal:</b> a user, group, computer or service identity Windows can authorise.
- <b>SID:</b> the unique identifier Windows uses for a security principal.
- <b>Access token:</b> identity, group SIDs, privileges and integrity context attached to a process.
- <b>UAC:</b> controls elevation prompts and filtered/elevated administrator tokens.
- <b>Integrity level:</b> trust level of a process (Low, Medium, High or System).
- <b>ACL:</b> permission list attached to a securable object.
- <b>ACE:</b> one permission entry inside an ACL.
- <b>Inheritance:</b> permissions passed from a parent object to child objects.
- <b>Effective access:</b> actual rights after group membership, allow/deny entries and inheritance are considered.

### Integrity levels

| Level | Typical context |
| --- | --- |
| System | Core Windows services and SYSTEM processes |
| High | Elevated administrator process |
| Medium | Standard user or non-elevated administrator process |
| Low | Restricted or sandboxed process |
| Untrusted | Highly restricted process |

### Privileges to recognise

| Privilege | Why it matters |
| --- | --- |
| <code>SeImpersonatePrivilege</code> | May allow impersonation of an authenticated client in specific conditions |
| <code>SeAssignPrimaryTokenPrivilege</code> | Allows assigning a primary token in defined contexts |
| <code>SeBackupPrivilege</code> | Supports backup-style file access |
| <code>SeRestorePrivilege</code> | Supports restore operations and certain ownership/permission changes |
| <code>SeDebugPrivilege</code> | Can allow debugging other processes, subject to protection boundaries |
| <code>SeTakeOwnershipPrivilege</code> | Allows taking ownership of securable objects |
| <code>SeLoadDriverPrivilege</code> | Allows loading drivers; highly sensitive |

<b>Important:</b> A privilege listed by <code>whoami /priv</code> is not automatically enabled or exploitable. Check the token, enabled state, process context and prerequisites.

## 5. First host-enumeration checks

Run these after authorised access. Record hostname, account, timestamp and relevant output.

### A. Confirm identity

| Command | What it tells you |
| --- | --- |
| <code>whoami /all</code> | Current identity, groups, privileges and integrity |
| <code>hostname</code> | Hostname |
| <code>echo %USERDOMAIN%</code> | Current logon domain |
| <code>echo %LOGONSERVER%</code> | Logon server used for the session |

```powershell
[PSCustomObject]@{
    Computer   = $env:COMPUTERNAME
    Identity   = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
    Domain     = $env:USERDOMAIN
    PowerShell = $PSVersionTable.PSVersion.ToString()
}
```

<b>What does it do?</b> Collects the computer name, current Windows identity, logon domain and PowerShell version in one structured object.

Shows host, current identity, domain and PowerShell version in one object.

### B. Identify OS and patch context

| Command | What it does |
| --- | --- |
| <code>systeminfo</code> | Shows OS, build, architecture and system details |
| <code>Get-CimInstance Win32_OperatingSystem</code> | Reads OS caption, version, build and boot time |
| <code>Get-HotFix</code> | Lists hotfix records exposed by Windows |

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture, LastBootUpTime
```

<b>What does it do?</b> Reads the Windows operating-system caption, version, build, architecture and last boot time for patch-context review.

Shows OS version and build so you can check whether an advisory applies.

WMIC may be unavailable on current Windows versions; prefer CIM (<code>Get-CimInstance</code>).

### C. Check network and domain context

| Command | What it does |
| --- | --- |
| <code>ipconfig /all</code> | Shows IP, gateway, DNS and adapter configuration |
| <code>route print</code> | Shows routes available to the host |
| <code>arp -a</code> | Shows recently resolved local network neighbours |
| <code>netstat -ano</code> | Shows connections and owning process IDs |
| <code>nltest /dsgetdc:%USERDNSDOMAIN%</code> | Finds a domain controller (domain environment required) |
| <code>Get-NetIPConfiguration</code> | Shows adapter and IP configuration |
| <code>Get-NetTCPConnection</code> | Shows TCP connection state and endpoints |
| <code>Get-DnsClientServerAddress</code> | Shows configured DNS servers |

### D. Review processes and services

| Command | What it does |
| --- | --- |
| <code>tasklist /v</code> | Lists processes with detailed information |
| <code>tasklist /svc</code> | Shows services hosted by each process |
| <code>sc.exe qc Spooler</code> | Shows the Spooler service configuration |
| <code>Get-CimInstance Win32_Process</code> | Shows process ID, parent PID, path and command line |
| <code>Get-CimInstance Win32_Service</code> | Shows service state, startup mode, account and executable path |

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine

Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName, PathName
```

<b>What does it do?</b> Lists processes and services with executable paths and command lines to support host and service enumeration.

Helps identify unusual processes, parent-child relationships and services running under privileged accounts.

## 6. Windows privilege-escalation checks

A finding needs a complete chain:

<b>Current user → weak permission/configuration → privileged process that uses it → valid trigger/prerequisites → impact.</b>

| Area | What to check |
| --- | --- |
| Service permissions | Can the current user change the service, executable, dependency or parent directory? |
| Unquoted service path | Is the path unquoted, does it contain spaces, and is a candidate directory writable? |
| Scheduled task | Who runs it, what does it execute, when does it run, and who can modify the task or target? |
| File/directory ACL | Can the user modify a file or parent directory used by a privileged process? |
| Registry permissions | Can the user change a value consumed by a privileged component? |
| AlwaysInstallElevated | Are both machine and user policy values enabled? |
| Token privileges | Is the privilege enabled and are its required conditions present? |
| DLL search order | Does a privileged application search a directory the user can modify? |
| PATH resolution | Does a privileged process search a user-writable directory for an executable? |
| Patch level | Does the exact OS build, architecture and component match a known vulnerability? |
| Credentials | Are secrets exposed through unsafe storage or permissions? Never extract or reuse real credentials. |

### A. Services

```shell
sc.exe query state= all
sc.exe qc Spooler
sc.exe sdshow Spooler
```

<b>What does it do?</b> Queries service state, configuration and security descriptor information for the selected service. Review permissions before making changes.

- <code>sc.exe query</code> — lists service state.
- <code>sc.exe qc</code> — shows service account, binary path and startup configuration.
- <code>sc.exe sdshow</code> — displays the service security descriptor (SDDL).

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartMode, StartName, PathName

$service = Get-CimInstance Win32_Service -Filter "Name='Spooler'"
$service | Select-Object Name, StartName, State, StartMode, PathName
Get-Acl -LiteralPath 'C:\Windows\System32\spoolsv.exe' |
    Format-List Owner, AccessToString
icacls 'C:\Windows\System32\spoolsv.exe'
```

<b>What does it do?</b> Lists services and inspects a selected service's configuration and security descriptor; it does not prove that a service is exploitable.

Shows service configuration and ACL on the example binary. Confirm the actual executable path before checking it.

### B. Unquoted service paths

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.PathName -and
        $_.PathName -notmatch '^\s*"' -and
        $_.PathName -match '\s'
    } |
    Select-Object Name, StartName, StartMode, PathName
```

<b>What does it do?</b> Finds service paths that appear unquoted and contain spaces. A candidate becomes a finding only if path resolution and write permissions create a valid escalation chain.

Finds service paths that are unquoted and contain spaces; this is a lead, not proof of vulnerability.

### C. Scheduled tasks

```shell
schtasks /query /fo LIST /v
```

<b>What does it do?</b> Lists scheduled tasks in verbose form so you can review their triggers, actions, principals and run context.

Lists scheduled tasks with actions, triggers and run-as information.

```powershell
Get-ScheduledTask |
    Select-Object TaskPath, TaskName, State

Get-ScheduledTask | ForEach-Object {
    $task = $_
    [PSCustomObject]@{
        TaskPath  = $task.TaskPath
        TaskName  = $task.TaskName
        State     = $task.State
        Principal = $task.Principal.UserId
        RunLevel  = $task.Principal.RunLevel
        Actions   = ($task.Actions | ForEach-Object {
            "$($_.Execute) $($_.Arguments)"
        }) -join '; '
    }
} | Format-Table -Wrap
```

<b>What does it do?</b> Enumerates scheduled-task actions and related metadata for review; task state alone does not establish risk.

Shows task identity, run level and action. Check task permissions and the executable/parent-directory ACL separately.

### D. File and directory permissions

```shell
icacls C:\Lab
icacls C:\Lab\sample.exe
icacls "C:\Program Files\Example"
```

<b>What does it do?</b> Displays NTFS ACLs on selected lab paths. Check both the file and parent-directory permissions.

Displays NTFS permissions for each path.

```powershell
Get-Acl -LiteralPath 'C:\Lab' |
    Format-List Owner, AccessToString

(Get-Acl -LiteralPath 'C:\Lab').Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType,
                  IsInherited, InheritanceFlags, PropagationFlags
```

<b>What does it do?</b> Displays ownership and access-control entries for a directory so you can review effective permissions and inheritance.

Shows owner, allow/deny entries, rights and inheritance. Check every parent directory, not just the final file.

### E. Registry permissions and startup configuration

```shell
reg query "HKLM\SYSTEM\CurrentControlSet\Services"
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
```

<b>What does it do?</b> Queries service and startup-related Registry locations for configuration and persistence review.

Reads service, startup and logon-related registry configuration.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Spooler'
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-Acl 'HKLM:\SYSTEM\CurrentControlSet\Services\Spooler' |
    Format-List Owner, AccessToString
```

<b>What does it do?</b> Reads selected Registry values and ACLs. Access-denied results are meaningful and should not be bypassed during routine enumeration.

Reads example registry values and permissions. A value matters only if the user can change it and a privileged component consumes it.

### F. AlwaysInstallElevated

```shell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
reg query "HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
```

<b>What does it do?</b> Checks both machine and user AlwaysInstallElevated policy values. The escalation condition requires both values to be enabled.

Checks machine and current-user Windows Installer policy values.

```powershell
$machine = (Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue).AlwaysInstallElevated
$user = (Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue).AlwaysInstallElevated

[PSCustomObject]@{
    MachinePolicy = $machine
    UserPolicy    = $user
    BothEnabled   = ($machine -eq 1 -and $user -eq 1)
}
```

<b>What does it do?</b> Reads the two AlwaysInstallElevated values and reports whether the risky configuration is present in both policy hives.

Reports whether both values are set to <code>1</code>. Do not install a payload to test this on a real system.

### G. Token privileges

```shell
whoami /priv
whoami /groups
whoami /all
```

<b>What does it do?</b> Displays the current token's privileges, groups and integrity information; a listed privilege is not automatically enabled or exploitable.

Shows token privileges, group SIDs and integrity information. Presence alone does not prove an escalation path.

### H. DLL and PATH review

```powershell
Get-Process -Name notepad -ErrorAction SilentlyContinue |
    Select-Object Name, Id, Path

Get-Process -Name notepad -ErrorAction SilentlyContinue |
    ForEach-Object { $_.Modules } |
    Select-Object ModuleName, FileName
```

<b>What does it do?</b> Inspects a process path and loaded modules where permissions allow. Access to another process's modules may require elevation and can fail for protected processes.

Shows the example process path and loaded modules; protected processes or architecture differences may restrict access.

```shell
echo %PATH%
```

<b>What does it do?</b> Displays the current process PATH environment variable so you can review executable search locations.

Shows the executable search path in the current CMD session.

```powershell
$env:Path -split ';' | ForEach-Object {
    [PSCustomObject]@{
        Directory = $_
        Exists    = Test-Path -LiteralPath $_
    }
}
```

<b>What does it do?</b> Enumerates PATH directories and their existence and permissions to identify writable search locations; validate the application's actual search order before reporting risk.

Lists PATH directories and checks whether each currently exists. Confirm whether the privileged application uses that search path.

### I. Patch and credential exposure review

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture

Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 30 HotFixID, Description, InstalledOn
```

<b>What does it do?</b> Collects Windows build and hotfix information to support patch and vulnerability applicability checks.

Shows OS/build and recent hotfix records. Verify a suspected CVE against the exact component and vendor advisory.

```shell
cmdkey /list
```

<b>What does it do?</b> Lists saved Credential Manager targets. It does not reveal every stored password; treat target names and metadata as sensitive.

Lists saved credential target names. Do not dump LSASS, copy SAM/SECURITY/NTDS databases, extract browser passwords or reuse credentials from real systems.

## 7. Domain and remote-management context

| Technology | Purpose |
| --- | --- |
| Kerberos | Ticket-based Active Directory authentication |
| NTLM | Challenge-response authentication |
| LDAP | Directory queries |
| SMB | File and named-pipe sharing |
| RDP | Remote interactive desktop |
| WinRM | Windows remote-management transport used by PowerShell remoting |
| RPC | Framework used by Windows management services |

```shell
whoami /upn
whoami /groups
echo %USERDOMAIN%
echo %LOGONSERVER%
nltest /dsgetdc:%USERDNSDOMAIN%
net config workstation
net user /domain
net group /domain
```

<b>What does it do?</b> Displays domain identity, group membership and logon-server context for domain enumeration.

Shows domain identity, logon server, domain controller and domain account/group information. Domain commands require a suitable domain environment.

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain

Test-WSMan -ComputerName localhost
Get-SmbShare
Get-NetFirewallProfile
```

<b>What does it do?</b> Checks whether the computer is domain-joined and tests local WinRM responsiveness. A successful [localhost](http://localhost) test does not prove remote management is enabled across the network.

Shows domain membership, local WinRM response, SMB shares and firewall profiles. Connectivity does not grant remote execution permission.

## 8. Startup and persistence review

Use this section for inventory and detection, not creating covert persistence.

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State, StartMode, PathName

Get-ScheduledTask |
    Select-Object TaskPath, TaskName, State

Get-LocalUser |
    Select-Object Name, Enabled, LastLogon, PasswordLastSet

Get-LocalGroupMember -Group 'Administrators'

Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
```

<b>What does it do?</b> Inventories services and scheduled tasks that can participate in startup or persistence; correlate entries with expected software and change records.

Inventories services, tasks, local users, local Administrators and common Run-key startup entries.

Sysinternals Autoruns provides a broader startup inventory. Verify publisher, signature, path, ACL and expected software before treating an entry as suspicious.

## 9. Windows logs and detection

### Useful event IDs

| Event ID | Meaning | Check |
| --- | --- | --- |
| 4624 | Successful logon | Account, logon type and source |
| 4625 | Failed logon | Target account, source and status |
| 4648 | Explicit credentials used | Process, account and source |
| 4672 | Special privileges assigned | Account and logon context |
| 4688 | Process creation | Parent process and command line (if configured) |
| 4697 / 7045 | Service installed | Service name, image path and account |
| 4698 | Scheduled task created | Creator, principal and action |
| 4720 | User created | Initiating account and new account |
| 4732 | Member added to local group | Group, member and initiator |
| 4719 | Audit policy changed | What logging configuration changed |
| 1102 | Security log cleared | Preserve central copies and investigate |
| 4103 | PowerShell module logging | Requires logging policy |
| 4104 | PowerShell script-block logging | Requires logging policy |

### Query recent events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625, 4672, 4688, 4697, 4698, 4720, 4732, 4719, 1102
} -MaxEvents 100 |
    Select-Object TimeCreated, Id, ProviderName, Message
```

<b>What does it do?</b> Queries selected Security events from a time-bounded or event-limited view. Required audit policies and permissions must be enabled for relevant events to exist.

Retrieves recent selected Security events for investigation.

```powershell
Get-WinEvent -LogName 'System' -MaxEvents 50 |
    Where-Object { $_.Id -in 7045, 7036 } |
    Select-Object TimeCreated, Id, Message
```

<b>What does it do?</b> Displays recent System log events associated with service installation or state changes.

Shows recent service-installation and service-state events.

```powershell
# Windows PowerShell 5.1 channel
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' -MaxEvents 50 -ErrorAction SilentlyContinue |
    Where-Object { $_.Id -in 4103, 4104 } |
    Select-Object TimeCreated, Id, Message

# PowerShell 7 channel, when its event provider is registered
Get-WinEvent -LogName 'PowerShellCore/Operational' -MaxEvents 50 -ErrorAction SilentlyContinue |
    Where-Object { $_.Id -in 4103, 4104 } |
    Select-Object TimeCreated, Id, Message
```

<b>Detailed walkthrough</b>

1. <b>Channel selection:</b> Windows PowerShell 5.1 commonly writes to <code>Microsoft-Windows-PowerShell/Operational</code>. PowerShell 7 uses <code>PowerShellCore/Operational</code> when the provider/channel is registered.
2. <b>Event filtering:</b> <code>Where-Object</code> keeps Event 4103 (module logging) and 4104 (script-block logging) from the most recent 50 records in each channel.
3. <b>Expected output:</b> Timestamp, event ID and message content. 4104 contains processed script-block content; it is not a guaranteed record of the original process command line.
4. <b>Next:</b> Correlate the script content with Security 4688 or Sysmon Event 1 for process image, parent and command-line context.
5. <b>If no events:</b> Check whether the channel exists, the provider is registered, the logging policies were enabled before execution, and the account can read the log. Do not infer that PowerShell was unused.

<b>Remember:</b> Event IDs are investigation clues, not proof. If logging is disabled, access is denied or events are missing, record that limitation. Do not clear logs during evidence collection.

## 10. Common mistakes

- Administrators group membership does not mean the process is elevated; check <code>whoami /all</code>.
- An unquoted service path is only a lead; verify path parsing, ACLs and service identity.
- A SYSTEM service is not automatically vulnerable; prove the current user can influence something it consumes.
- A writable folder matters only when a privileged process uses content from it.
- A listed token privilege may be disabled or lack required conditions.
- A scanner result is not proof; validate permissions and prerequisites manually.
- No event in a log does not prove no activity occurred; logging may be incomplete or disabled.
- PowerShell Execution Policy is not a security boundary.
- WMIC is deprecated and may be absent; prefer CIM.
- Use <code>Get-WinEvent</code> for event logs; <code>Get-Content</code> is for text files.

## 11. Reporting a finding

| Field | What to record |
| --- | --- |
| Title | Specific weakness and affected component |
| Asset | Hostname, OS version and build |
| Initial context | User, groups, integrity and privileges |
| Observation | Exact service, task, file or registry setting |
| Evidence | Command, timestamp, output and relevant ACL/log |
| Preconditions | Required access, trigger, version and configuration |
| Impact | Which security boundary could be affected |
| Limitations | What could not be verified |
| Remediation | Exact permission or configuration change |
| Retest | Evidence that the issue is fixed |

<b>Assessment rule:</b> Do not report privilege escalation just because a setting looks unusual. Show the effective permission, privileged consumer, required trigger and evidence.

<details>
<summary>OPERATOR PLAYBOOK — WINDOWS ASSESSMENT DECISION FLOWS</summary>

<b>How to use this page:</b> Follow the branch that matches your result. Do not run every command blindly. Record host, account, time, command, result and next action. Use only within authorised scope.

## 1. Standard code walkthrough

For every command block, answer:

1. <b>Purpose:</b> What question does the command answer?
2. <b>Process:</b> What does Windows or PowerShell do, in order?
3. <b>Expected output:</b> Which fields, records, paths, ports or statuses should appear?
4. <b>Interpretation:</b> What does the result mean, and what does it not prove?
5. <b>Next step:</b> Which command or investigation follows?
6. <b>If no result/error:</b> Check permissions, module availability, event policy, channel, time range, target path and OS version. Then use the alternative in the module.
7. <b>Evidence:</b> Save timestamped output securely.

<b>PowerShell pipeline:</b> The command before <code>|</code> produces objects. Each next cmdlet receives, filters or transforms them. <code>Format-Table</code> and <code>Format-List</code> are display commands; do not place them before <code>Export-Csv</code>.

## 2. Network scan → Windows service investigation

Start only after an authorised scan identifies a Windows host or open port.

```txt
START
  |
  +-- Host reachable?
  |     +-- NO / filtered → Check scope, route, VPN, firewall and timing.
  |     |                  Retry one approved port. "Filtered" is not "closed".
  |     +-- YES → Record IP, hostname, OS evidence and scan time.
  |
  +-- TCP port open?
        +-- NO → Confirm correct host/interface. Check UDP only if scope warrants it.
        +-- YES → Identify service/version; do not assume port number proves service.
                  Validate with safe handshake/banner, then follow port branch.
```

### Common Windows-facing ports

| Port | Likely service | First questions / next step |
| --- | --- | --- |
| 53 TCP/UDP | DNS | Is this an authorised DNS server? Query approved records; review recursion/zone exposure |
| 80 / 443 | HTTP/HTTPS, possibly IIS | Identify site, TLS certificate, host header and app; follow Module 25 |
| 88 | Kerberos | Confirm domain context, DC identity and time synchronisation |
| 135 | RPC Endpoint Mapper | Identify exposed RPC services and firewall scope; 135 alone proves no remote execution |
| 139 / 445 | NetBIOS / SMB | Enumerate shares with approved account; review signing, dialect and both ACL layers |
| 389 / 636 | LDAP / LDAPS | Confirm domain service; review bind requirements, signing and channel binding |
| 1433 | Microsoft SQL Server | Identify instance/authentication boundary; review exposure and permissions |
| 3389 | RDP | Review NLA, allowed groups, MFA/gateway and source restrictions |
| 5985 / 5986 | WinRM | Check listener/endpoint policy; connectivity is not command authorisation |
| 49152+ | Dynamic RPC ports (common default range) | Correlate with RPC service and firewall policy; high port alone is not service proof |

<b>Important:</b> Port number is a clue, not service proof. Combine service detection, protocol response, TLS certificate and host-side process mapping.

## 3. If a Windows host has an open port — next steps

### Branch A — SMB (139/445)

1. Confirm SMB and record dialect/signing evidence.
2. Enumerate shares using only the supplied assessment account.
3. If a share is listed, test access to its root and a small approved path.
4. If readable, inventory only in-scope files; do not copy unnecessary sensitive data.
5. If denied, record identity and denial. Do not guess passwords unless explicitly authorised.
6. Review share permissions and NTFS permissions separately; effective access depends on both.
7. Correlate server Security and SMB logs if host access exists.

```powershell
Get-SmbConnection
Get-SmbShare
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol, EnableSMB2Protocol, RequireSecuritySignature
```

<b>Process:</b> First cmdlet shows SMB client sessions from this computer; second lists shares hosted locally; third reads selected local SMB server settings.

<b>Expected output:</b> Session/share details and SMB configuration values. These are local-host views; they do not enumerate a remote server's shares.

<b>Next:</b> For a remote target, use the approved SMB enumeration tool and account. Validate share-level and NTFS ACLs separately.

<b>If empty:</b> Check module availability, privileges and whether this computer is the SMB server. For a remote host, use the approved remote-management channel.

### Branch B — RDP (3389)

1. Confirm RDP service; an open port does not mean login is allowed.
2. Review whether RDP is required and which groups/policies allow access.
3. Check NLA, MFA/gateway, firewall source scope and patch status.
4. Correlate Security 4624/4625 with logon type 10, source address and account.
5. Compare repeated failures with any subsequent success from the same source/account.
6. If suspicious access is confirmed, preserve evidence and follow incident response.

```powershell
Get-LocalGroupMember -Group 'Remote Desktop Users' -ErrorAction SilentlyContinue
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4624,4625
    StartTime=(Get-Date).AddHours(-24)
} -MaxEvents 200 |
    Select-Object TimeCreated, Id, Message
```

<b>Process:</b> Lists members of the local Remote Desktop Users group, then retrieves recent successful/failed logon events. Local Administrators may also have RDP rights; this group alone is not the full effective policy.

<b>Expected output:</b> Group members and event messages with logon type/account/source details where auditing is enabled.

<b>Next:</b> Parse logon type 10 and correlate source/account across failures and success. Review NLA and effective policy.

<b>If no events:</b> Check Security log access, audit policy, retention and correct host. Review TerminalServices logs as supplementary evidence.

### Branch C — WinRM (5985/5986)

1. Confirm port/service and whether the listener is expected.
2. Test connectivity from the approved source.
3. If it responds, verify authentication and endpoint permissions using an approved test account.
4. If authentication succeeds but commands fail, inspect endpoint configuration, role capability and account rights.
5. Review WinRM Operational logs and firewall scope.

```powershell
Test-WSMan -ComputerName '<target-host>'
Get-Service WinRM
winrm enumerate winrm/config/listener
```

<b>Process:</b> Tests WS-Management response, checks the local WinRM service and lists configured listeners on the local host.

<b>Expected output:</b> WSMan identity/version, service state and listener transport/address.

<b>Next:</b> Verify approved account access; a responding listener does not prove remote shell permission.

<b>If no response:</b> Check service, listener, firewall, DNS, TLS/certificate and network path. Do not enable WinRM in production without change approval.

### Branch D — HTTP/HTTPS (80/443)

1. Identify web server/site; verify Host header and TLS certificate.
2. Map routes and authentication boundaries.
3. Review IIS site/app-pool identity and web-root/configuration ACLs.
4. Test authorisation, upload handling, path handling and input validation safely.
5. Correlate IIS logs with Windows process/security telemetry.
6. Follow Module 25; a banner or HTTP response is not proof of vulnerability.

### Branch E — RPC / LDAP / Kerberos / SQL Server

- <b>135/dynamic RPC:</b> map service and firewall scope; review RPC permissions. Port 135 alone does not prove remote execution.
- <b>389/636 LDAP:</b> confirm domain context, bind security, signing and channel binding. Anonymous bind does not imply sensitive data exposure.
- <b>88 Kerberos:</b> verify DC, SPNs, time synchronisation and delegation. Port 88 alone is not a finding.
- <b>1433 SQL Server:</b> identify instance, TLS/authentication and database permissions. If IIS connects to SQL, assess the app-to-database identity boundary.

## 4. Local listener → process → service → permissions

Use this branch when you have local access to the Windows host.

```powershell
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess |
    Sort-Object LocalPort
```

<b>Process:</b> Windows returns listening TCP sockets. Each row includes local address/port and owning PID.

<b>Expected output:</b> Listening sockets. 0.0.0.0 or :: may indicate all interfaces; a specific address may restrict the listener.

<b>Next:</b> Copy a PID and map it:

```powershell
$pidToCheck = 1234
Get-CimInstance Win32_Process -Filter "ProcessId = $pidToCheck" |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
Get-CimInstance Win32_Service |
    Where-Object ProcessId -eq $pidToCheck |
    Select-Object Name, State, StartName, PathName
```

<b>Process:</b> Retrieves process image, parent PID, executable path and command line; then checks whether a service is hosted by that PID.

<b>Expected output:</b> Process identity and, if applicable, service name, state and service account.

<b>Next:</b> For a service, inspect service DACL/configuration and executable/parent-folder ACLs. For a non-service process, identify application owner, startup mechanism and logs.

<b>If PID exited/no process:</b> PIDs are reused and short-lived processes disappear. Capture again or use Event 4688/Sysmon Event 1 and service inventory.

## 5. Service/file permission decision flow

```txt
Unusual service or executable found?
  |
  +-- Required and expected/signed?
  |     +-- YES → verify owner, version, path and baseline.
  |     +-- NO/UNKNOWN → record name, path, publisher and start type.
  |
  +-- Who can change service configuration?
  |     +-- Excessive principal → validate exact service DACL right.
  |     +-- Restricted → continue to file path review.
  |
  +-- Can an untrusted user write to executable or parent directory?
        +-- YES → prove privileged service consumes it and identify trigger.
        +-- NO → review DLL search paths, dependencies, task/GPO deployment.

Do not report escalation until effective permission, privileged consumer,
trigger, prerequisites and impact are demonstrated.
```

## 6. Process, persistence and privilege investigation flows

### A. Suspicious process found

```txt
Unusual process?
  |
  +-- Path expected and publisher/signature valid?
  |     +-- YES → compare version/hash/parent with baseline.
  |     +-- NO / UNKNOWN → preserve path, hash, signature and command line.
  |
  +-- Who started it?
  |     → inspect parent process, user, integrity level and logon session.
  |
  +-- Does it communicate externally?
  |     +-- YES → map remote IP/port, DNS query and process owner.
  |     +-- NO → inspect child processes, file writes, registry/task changes.
  |
  +-- Corroborating telemetry?
        → correlate Security 4688, Sysmon 1/3/11/12-14 and PowerShell 4104
          where those sources are configured.
        → check for approved admin/security tooling before classifying.
```

<b>Next:</b> If Office spawned a shell, investigate document origin and child process chain. If a service process is unusual, follow the service branch. If the process exited, pivot to historical process-creation telemetry.

### B. Persistence triage

```txt
Unexpected execution at startup/logon?
  |
  +-- Registry Run/RunOnce or Winlogon?
  |     → inspect value, target path, user vs machine hive, ACL and signer.
  |
  +-- Scheduled task?
  |     → inspect trigger, action, arguments, principal, run level and task ACL.
  |
  +-- Windows service?
  |     → inspect start type, service account, service DACL, binary path and file ACL.
  |
  +-- Startup folder / WMI subscription / other autorun?
        → identify owner, trigger, executable and relevant telemetry.
        → validate against approved software and management tools.
```

<b>If legitimate:</b> Record owner, purpose, publisher and expected deployment method. <b>If unknown:</b> Preserve the entry and referenced file before containment; correlate creation/update events and parent process.

### C. Privilege-escalation assessment

```txt
Start with whoami /all
  |
  +-- Is current token elevated?
  |     +-- NO → check whether the account is admin with a filtered UAC token.
  |     +-- YES → record integrity level, groups and enabled privileges.
  |
  +-- High-impact privilege enabled?
  |     → assess documented prerequisites and protected-process boundaries.
  |
  +-- Weak service/task/file/registry ACL?
  |     → identify principal, exact right, inheritance and privileged consumer.
  |
  +-- Reachable trigger and impact proven?
        +-- NO → document as hardening issue or unconfirmed lead.
        +-- YES → validate safely in a disposable lab and record evidence.
```

Do not equate Administrators membership with an elevated process. Do not treat SeImpersonatePrivilege or a writable folder as proof by itself. See Supplementary Module 26 for token and service-DACL detail.

### D. Active Directory branch

```txt
Is the host domain-joined?
  |
  +-- NO → continue local-account, local-policy and service assessment.
  |
  +-- YES → identify domain, DC and current user.
          |
          +-- SMB/LDAP/Kerberos available?
          |     → enumerate with approved credentials and record policy.
          |
          +-- Interesting group/object relationship?
          |     → validate actual ACL, inheritance and target sensitivity.
          |
          +-- Delegation, AD CS, GPO, gMSA or replication rights?
                → verify configuration and who can modify/retrieve it.
                → map impact; do not infer exploitability from one attribute.
```

Use Module 24 for initial enumeration and Module 27 for advanced permission/delegation paths.

### E. Incident-response branch

```txt
Credible active compromise?
  |
  +-- YES → follow the organisation's incident commander/playbook.
  |          Preserve volatile evidence where feasible; isolate through approved
  |          containment; preserve central logs and record each action.
  |
  +-- UNCERTAIN → collect minimum necessary host, identity, process, network
  |               and event evidence; avoid destructive cleanup.
  |
  +-- NO → document scope, evidence, limitations and hardening recommendations.
```

Do not kill processes, delete files, clear logs or disable services before considering evidence preservation and operational impact. Coordinate containment with the incident owner.

## 7. No result / command failed — troubleshooting

```txt
No output or error?
  |
  +-- Command not found
  |     → Check spelling, shell (CMD vs PowerShell), module and OS version.
  |     → Try: Get-Command <name> -ErrorAction SilentlyContinue
  |
  +-- Access denied
  |     → Record identity/token; determine whether admin rights are required.
  |     → Use approved access or report limitation; do not blindly elevate.
  |
  +-- No events
  |     → Check channel, event ID, time range, audit policy and retention.
  |     → Confirm event source is installed/configured (e.g. Sysmon).
  |
  +-- No network response
  |     → Separate DNS, routing, firewall filtering, stopped service and wrong port.
  |     → Test one approved host/port and record exact error.
  |
  +-- Empty object/property missing
        → Check OS build, module version and object type.
        → Use Get-Member; not every property exists on every Windows release.
```

## 8. Evidence capture standard

Record target/hostname, IP, date/time/time zone, operator identity, shell/version, exact command, raw output location, event IDs, source/destination, ACL evidence, interpretation, alternative explanations, confidence and next action. Keep secrets and personal data out of screenshots and GitHub notes.

<b>Workflow rule:</b> Use the relevant module for the concept, then return here to decide the next action. The module index is a reference map; this playbook is the execution order.

</details>

<details>
<summary>MODULE 01 — WINDOWS FUNDAMENTALS</summary>

## 1. Learning objectives

By the end of this module, you should be able to:

- Explain the role of an operating system.
- Distinguish user mode from kernel mode.
- Describe the purpose of common Windows file systems.
- Navigate directories and inspect files using CMD and PowerShell.
- Identify hidden files and understand why defenders inspect them.

## 2. What is an operating system?

An <b>Operating System (OS)</b> manages the computer's hardware and provides services that applications need to run.

Examples of its responsibilities:

- <b>Process management:</b> starts, schedules and stops programs.
- <b>Memory management:</b> allocates memory to processes.
- <b>File management:</b> stores and retrieves files.
- <b>Device management:</b> communicates with hardware through drivers.
- <b>Security:</b> manages accounts, permissions and access to resources.

### Windows architecture — simplified

```txt
Applications
    |
Windows APIs and system libraries
    |
User mode
    |
System calls
    |
Kernel mode
    |
Hardware abstraction and device drivers
    |
Hardware
```

<b>How to read the diagram</b>

Read from top to bottom: applications call Windows APIs in user mode; system calls cross the user/kernel boundary; kernel components and drivers interact with hardware. The boundary matters because ordinary application access is restricted, while kernel-mode code has much higher privilege. Use this model when assessing driver risk or explaining why a user-mode process cannot directly perform every privileged operation.

## 3. User mode vs kernel mode

| Area | User mode | Kernel mode |
| --- | --- | --- |
| Purpose | Runs ordinary applications and many user processes | Runs the Windows kernel and kernel-mode drivers |
| Privilege | Restricted access | Highly privileged access |
| Failure impact | Usually affects the application or process | Can affect the whole operating system |
| Security relevance | Malware can execute here without kernel access | Kernel-level compromise can undermine operating-system protections |

<b>Important:</b> Malware does not need kernel mode to be dangerous. Most malware runs in user mode. A kernel-mode rootkit is a more privileged and difficult-to-detect case.

<b>Red Team perspective:</b> Understand the privilege boundary and why kernel access represents a major escalation.

<b>Blue Team perspective:</b> Monitor suspicious processes, drivers and attempts to cross privilege boundaries.

## 4. Windows file systems

| File system | Common use | Security and technical notes |
| --- | --- | --- |
| NTFS | Windows system and data volumes | Supports Windows access-control lists (ACLs), file auditing, encryption features such as EFS, and alternate data streams |
| FAT32 | Removable media and compatibility | Does not provide NTFS-style file permissions; individual files are limited to 4 GB |
| exFAT | Flash drives and removable storage | Designed for removable media and large files; does not provide NTFS-style ACLs |
| ReFS | Supported Windows Server and specialised deployments | Designed for data integrity and resilience; feature and edition support varies |

<b>Security takeaway:</b> NTFS provides Windows file-level permission controls. FAT32 and exFAT do not provide the same NTFS ACL model. This does not mean every user automatically has access to every file; access also depends on the device, operating system and where the media is mounted.

## 5. CMD — file and directory navigation

### List files and folders

```shell
dir
dir /a
dir /a:h
dir /s /b
```

<b>Detailed walkthrough</b>

1. <b><code>dir</code></b><b>:</b> Lists entries in the current directory (or a supplied path).
2. <b><code>dir /a</code></b><b>:</b> Includes entries with hidden/system attributes that a normal listing may omit.
3. <b><code>dir /a:h</code></b><b>:</b> Filters to hidden entries; it does not include every system file unless the attributes match.
4. <b><code>dir /s /b</code></b><b>:</b> Recurses through subdirectories and prints bare paths, useful for piping into another command. Large trees can produce a lot of output.

<b>Expected output:</b> Names, dates, sizes and attributes; <code>/b</code> prints paths without the normal table header.

<b>Next:</b> Narrow the search to a specific folder or extension, then inspect a candidate with <code>dir /a</code> and <code>icacls</code> before opening it.

<b>If empty:</b> Check the current directory with <code>cd</code>, confirm the path exists, and check access rights. Hidden files are not necessarily suspicious.

### Change directories

```shell
cd C:\Windows\System32
cd ..
cd \
cd /d D:\
```

<b>How to use this block:</b> <code>cd</code>/<code>Set-Location</code> changes the shell's current working directory. An absolute path starts from a drive/root; <code>..</code> moves to the parent. Run <code>pwd</code>/<code>Get-Location</code> afterward to confirm where relative paths resolve. Quote paths containing spaces; in CMD use <code>cd /d</code> to change both drive and directory.

### View a directory tree

```shell
tree C:\Users
tree C:\Users /f
```

<b>Detailed walkthrough</b>

1. <b><code>tree C:\Users</code></b><b>:</b> Displays the folder hierarchy under the Users directory.
2. <b><code>tree C:\Users /f</code></b><b>:</b> Includes files as well as folders. This can produce a very large listing on systems with many profiles/files.

<b>Expected output:</b> An ASCII tree of profile folders; <code>/f</code> adds file names.

<b>Next:</b> Use the tree to identify relevant profile paths, then narrow subsequent checks to the required folder. Use <code>dir /a</code> to inspect attributes and <code>icacls</code> to review permissions.

<b>If access is denied:</b> Record the inaccessible path and current identity. Do not assume missing output means the directory is empty.

### Create, copy, move and remove test items

```shell
mkdir C:\Lab
echo Windows practice file > C:\Lab\sample.txt
copy C:\Lab\sample.txt C:\Lab\sample-copy.txt
move C:\Lab\sample-copy.txt C:\Lab\moved-sample.txt
del C:\Lab\moved-sample.txt
rmdir C:\Lab /s /q
```

<b>Detailed walkthrough</b>

1. <b><code>mkdir</code></b><b>:</b> Creates the lab directory.
2. <b><code>echo ... ></code></b><b>:</b> Writes the sample text to a new file; <code>></code> overwrites an existing file with the same name.
3. <b><code>copy</code></b><b>:</b> Creates a second copy of the file.
4. <b><code>move</code></b><b>:</b> Renames/moves the copied file within the lab directory.
5. <b><code>del</code></b><b>:</b> Deletes the moved file.
6. <b><code>rmdir /s /q</code></b><b>:</b> Deletes the lab directory and its remaining contents recursively and without confirmation.

<b>Expected output:</b> Success messages for directory/file operations; some successful commands may print little or nothing.

<b>Next:</b> During practice, verify each step with <code>dir C:\Lab</code> before moving to the next command. Re-create the folder only after confirming the previous cleanup.

<b>Safety:</b> <code>rmdir /s /q</code> is destructive. Keep the exact path as <code>C:\Lab</code>; never substitute a broad path such as <code>C:\</code> or a user profile.

## 6. PowerShell — file and directory navigation

### List and filter files

```powershell
Get-ChildItem
Get-ChildItem -Force
Get-ChildItem -File
Get-ChildItem -Filter "*.exe"
Get-ChildItem -Path C:\Windows -Force
```

<b>Detailed walkthrough</b>

1. <b><code>Get-ChildItem</code></b><b>:</b> Lists items in the current directory.
2. <b><code>-Force</code></b><b>:</b> Includes hidden/system items that normal enumeration may omit; it does not bypass access controls.
3. <b><code>-File</code></b><b>:</b> Returns files only, excluding directories.
4. <b><code>-Filter "*.exe"</code></b><b>:</b> Filters by filename pattern at the provider level; it does not validate whether a file is safe.
5. <b><code>-Path C:\Windows -Force</code></b><b>:</b> Lists entries in the Windows folder, including hidden/system entries where access permits.

<b>Expected output:</b> File-system objects with names, paths, timestamps and other properties.

<b>Next:</b> Pipe results to <code>Select-Object</code> for the fields needed, then inspect suspicious candidates with signature/hash and ACL checks.

<b>If no output/access denied:</b> Confirm current directory/path, filter spelling and permissions. Use <code>-LiteralPath</code> for paths containing wildcard characters.

### Navigate directories

```powershell
Set-Location C:\Windows\System32
Set-Location ..
Get-Location
```

<b>How to use this block:</b> These commands change or display the current directory. Relative paths resolve from the current location; absolute paths identify the destination. Confirm with <code>Get-Location</code> or <code>cd</code> before a file operation. A wrong working directory can make later commands inspect or modify the wrong files.

### Useful aliases

| Alias | Full command |
| --- | --- |
| <code>ls</code> | <code>Get-ChildItem</code> |
| <code>cd</code> | <code>Set-Location</code> |
| <code>pwd</code> | <code>Get-Location</code> |

<b>Note:</b> Aliases are shortcuts. Use the full cmdlet name in scripts when clarity and portability matter.

## 7. Practical lab 1 — directory enumeration

<b>Objective:</b> Practise listing files and collecting basic file metadata without scanning the entire system.

### CMD

```shell
mkdir C:\Lab
dir C:\Windows\System32 /b
dir C:\Users /a:d /b
dir C:\Lab /a
```

<b>Detailed walkthrough</b>

1. <b><code>mkdir C:\Lab</code></b><b>:</b> Creates the lab folder if it does not already exist.
2. <b><code>dir ... /b</code></b><b>:</b> Lists bare names/paths without the normal size/date header.
3. <b><code>/a:d</code></b><b>:</b> Restricts the listing to directory entries.
4. <b><code>dir C:\Lab /a</code></b><b>:</b> Includes entries with hidden/system attributes.

<b>Expected output:</b> Directory names or paths; the <code>/a:d</code> result should contain folders only.

<b>Next:</b> Use the returned path as the target for a narrower listing or permission check.

<b>If empty/error:</b> Verify the path exists and remove <code>/a:d</code> or <code>/b</code> to broaden/clarify the output. Access restrictions can hide some results.

### PowerShell

```powershell
New-Item -Path C:\Lab -ItemType Directory -Force

Get-ChildItem -Path C:\Windows\System32 -Filter "*.exe" -File |
    Select-Object Name, Length, LastWriteTime |
    Sort-Object Name

Get-ChildItem -Path C:\Users -Directory |
    Select-Object Name, LastWriteTime
```

<b>Detailed walkthrough</b>

1. <b><code>New-Item</code></b><b>:</b> Creates <code>C:\Lab</code>; <code>-Force</code> allows the command to proceed when the directory already exists.
2. <b>Executable inventory:</b> Lists <code>.exe</code> files in System32, keeps files only, selects name/size/last-write time and sorts by name.
3. <b>User profile inventory:</b> Lists directories directly under <code>C:\Users</code> and displays their names/timestamps.

<b>Expected output:</b> A directory object (or existing item), an alphabetised executable list and a profile-folder list.

<b>Next:</b> Use the inventory to identify a specific binary/profile for deeper review; verify publisher, version, hash and ACL rather than judging by filename.

<b>If no output:</b> Check the target path, access rights and whether the directory exists. Use a narrower approved path if output is excessive.

## 8. Practical lab 2 — hidden-file attributes

Windows file attributes can mark a file as <b>Hidden</b> or <b>System</b>. These attributes affect ordinary visibility; they do not encrypt the file or make it secure.

### Create a test file and mark it hidden

```shell
mkdir C:\Lab
echo Test data > C:\Lab\hidden-test.txt
attrib +H +S C:\Lab\hidden-test.txt
attrib C:\Lab\hidden-test.txt
```

<b>Detailed walkthrough</b>

1. <b>Create:</b> Makes the lab folder and a harmless text file.
2. <b><code>attrib +H +S</code></b><b>:</b> Adds the Hidden and System file attributes. These affect normal visibility; they do not encrypt or protect the file.
3. <b><code>attrib</code></b><b>:</b> Reads back the file's current attributes so you can verify the change.

<b>Expected output:</b> The file should show <code>H</code> and <code>S</code> attributes.

<b>Next:</b> Compare a normal <code>dir</code> listing with <code>dir /a</code> to see the visibility difference. Then remove the attributes in the cleanup step.

<b>If attributes do not change:</b> Check the path, file existence and permission to modify attributes.

### Find hidden files with CMD

```shell
dir C:\Lab /a:h /s /b
```

<b>Detailed walkthrough</b>

- <code>dir</code> enumerates the target folder.
- <code>/a:h</code> selects entries carrying the Hidden attribute.
- <code>/s</code> searches subdirectories recursively.
- <code>/b</code> prints bare paths, making results easier to pipe into another command.

<b>Expected output:</b> Full paths for hidden entries beneath <code>C:\Lab</code>; no output means no matching hidden entries were found or the path could not be read.

<b>Next:</b> Inspect each result with <code>attrib</code>, <code>Get-Item -Force</code> and <code>icacls</code>. Hidden status alone is not suspicious.

<b>If empty:</b> Confirm the file was marked hidden, the path is correct and the command is running against the same lab directory.

### Clean up the hidden-file lab

```powershell
Get-ChildItem -Path C:\Lab -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Attributes -band [IO.FileAttributes]::Hidden } |
    Select-Object FullName, Attributes, LastWriteTime
```

<b>What does it do?</b> Recursively lists items under <code>C:\Lab</code>, includes hidden items, filters for the Hidden file attribute and displays their paths and metadata.

### Restore and clean up

```shell
attrib -H -S C:\Lab\hidden-test.txt
del C:\Lab\hidden-test.txt
rmdir C:\Lab
```

<b>Detailed walkthrough</b>

1. <b><code>attrib -H -S</code></b><b>:</b> Removes Hidden and System attributes so the file is visible in a normal listing.
2. <b><code>del</code></b><b>:</b> Deletes the test file.
3. <b><code>rmdir</code></b><b>:</b> Removes the now-empty lab folder. It fails if other items remain.

<b>Expected output:</b> The attributes are cleared, the file is deleted and the empty folder is removed.

<b>Next:</b> Verify cleanup with <code>dir C:\Lab</code> and <code>if exist C:\Lab ...</code> before ending the lab.

<b>If folder removal fails:</b> List contents and remove only the lab-created test items. Do not use recursive deletion as a shortcut.

## 9. Windows editions — quick reference

| Edition | Typical environment | Examples of features (availability varies) |
| --- | --- | --- |
| Home | Personal devices | Core Windows security and Defender features |
| Pro | Power users and small businesses | BitLocker management, Group Policy and business-management features |
| Enterprise | Managed organisations | Additional deployment, application-control and credential-protection capabilities |
| Server | Server workloads | Server roles, domain services and advanced administration |

Feature availability can depend on the Windows release, licensing, hardware and policy configuration. Verify the exact edition before relying on a feature during an assessment.

## 10. Knowledge check

<b>Q1. What is the main difference between user mode and kernel mode?</b>

User mode restricts application access. Kernel mode has highly privileged access to core operating-system functions and hardware.

<b>Q2. Does all malware need kernel-mode access?</b>

No. Most malware can operate in user mode. Kernel-mode access represents a more privileged level of compromise.

<b>Q3. Which CMD command lists hidden files?</b>

<code>dir /a:h</code>

<b>Q4. Which PowerShell option includes hidden and system items?</b>

<code>Get-ChildItem -Force</code>

<b>Q5. Why is NTFS commonly used for Windows system volumes?</b>

It supports Windows ACLs and other features needed for permissions, auditing and file management.

## 11. Module summary

- The OS manages processes, memory, files, devices and security.
- User mode is restricted; kernel mode is highly privileged.
- NTFS supports Windows ACLs; FAT32 and exFAT do not provide the same permission model.
- Use <code>dir /a:h</code> or <code>Get-ChildItem -Force</code> to inspect hidden items.
- Hidden and System attributes do not protect or encrypt a file.
- Practise file operations inside a dedicated lab directory.

<b>Next:</b> Module 02 — Windows File System Deep Dive.

</details>

<details>
<summary>MODULE 02 — WINDOWS FILE SYSTEM DEEP DIVE</summary>

<b>Use cases:</b> Understand NTFS, inspect ownership and ACLs, assess effective file access and identify alternate data streams for forensic review.

> <b>Level:</b> Beginner–Intermediate \| <b>Track:</b> Red Team + Blue Team

---

## 🎯 Learning Objectives

- Understand NTFS architecture and the Master File Table
- Master file permissions (ACLs) and how they protect resources
- Discover Alternate Data Streams (ADS) — attacker's hidden storage
- Use icacls, attrib, fsutil for investigation

---

## 💾 NTFS Architecture

### Master File Table (MFT)

<p>
NTFS stores all file metadata in the <b>Master File Table</b> — every file and directory has an entry.  
</p>

<h3>
Real-World Analogy 
</h3>

<blockquote>
The MFT is like a <b>library card catalog</b>. Instead of storing books (data) in the catalog, it stores location cards (metadata). Each card holds: file name, size, timestamps, location on disk, permissions. 
</blockquote>

```javascript
NTFS Volume
├─ $MFT          ← Master File Table (all file metadata)
├─ $MFTMirr      ← MFT backup
├─ $LogFile       ← Transaction journal
├─ $Volume        ← Volume info
├─ $AttrDef       ← Attribute definitions
├─ $Bitmap        ← Cluster usage map
└─ $Secure        ← Security descriptors 
```

<b>How to read the diagram:</b> NTFS stores file-system metadata in MFT records. A record can contain file-name, standard-information, data and other attributes; large data may be stored in separate clusters or extension records. Correlate MFT metadata with USN Journal, logs and other timestamps; a timestamp alone does not prove user activity.

### Security Context

> <b>Forensics:</b> MFT records can retain metadata about deleted files, but recovery depends on whether the record and file content have been reused or overwritten. An MFT entry alone does not guarantee content recovery.

> <b>Timeline analysis:</b> Interpret file timestamps carefully. Last-access updates may be disabled, delayed or altered; correlate MFT data with USN Journal, event logs, application artefacts and other evidence.

---

## 🔐 File Permissions (ACLs)

NTFS uses <b>Access Control Lists (ACLs)</b> to control who can do what with each file.

```javascript
File ACL Structure:
┌────────────────────────────────────────┐
│ Security Descriptor                      │
│   ├─ Owner: DOMAIN\john.doe              │
│   ├─ DACL (Discretionary ACL):           │
│   │   ├─ ACE: Administrators → Full     │
│   │   ├─ ACE: Users → Read+Execute      │
│   │   └─ ACE: john.doe → Modify          │
│   └─ SACL (System ACL - Auditing)        │
└────────────────────────────────────────┘
```

<b>How to read the diagram:</b> A security descriptor identifies the owner and contains a DACL (allow/deny ACEs) and possibly a SACL for auditing. Check inherited/explicit entries, group membership and deny ACEs to determine effective access. Share permissions and NTFS permissions are separate layers for network shares.

### NTFS Permission Levels

<table header-row="true">
<tr>
<td>
Permission
</td>
<td>
Read
</td>
<td>
Write
</td>
<td>
Execute
</td>
<td>
Delete
</td>
<td>
Change Perms
</td>
<td>
Take Ownership
</td>
</tr>
<tr>
<td>
<b>Full Control</b>
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
</tr>
<tr>
<td>
<b>Modify</b>
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
✅
</td>
<td>
❌
</td>
<td>
❌
</td>
</tr>
<tr>
<td>
<b>Read & Execute</b>
</td>
<td>
✅
</td>
<td>
❌
</td>
<td>
✅
</td>
<td>
❌
</td>
<td>
❌
</td>
<td>
❌
</td>
</tr>
<tr>
<td>
<b>Read</b>
</td>
<td>
✅
</td>
<td>
❌
</td>
<td>
❌
</td>
<td>
❌
</td>
<td>
❌
</td>
<td>
❌
</td>
</tr>
<tr>
<td>
<b>Write</b>
</td>
<td>
❌
</td>
<td>
✅
</td>
<td>
❌ 
</td>
<td>
❌
</td>
<td>
❌
</td>
<td>
❌
</td>
</tr>
</table>

---

## 💻 icacls — Manage File Permissions

```shell
REM View permissions
icacls C:\SensitiveFile.txt

REM Grant permissions
icacls C:\file.txt /grant "john.doe:(R)"      REM Read only
icacls C:\file.txt /grant "Domain Admins:(F)" REM Full control 

REM Deny permissions
icacls C:\file.txt /deny "lowprivuser:(W)"    REM Deny write

REM Remove permissions
icacls C:\file.txt /remove john.doe

REM Reset to inherited
icacls C:\file.txt /reset

REM Recursive
icacls C:\FolderName /grant "john.doe:(OI)(CI)(F)"
REM OI = Object Inherit, CI = Container Inherit
```

<b>What does it do?</b> <b>Process:</b> The command reads the security descriptor attached to the target file/folder or changes selected ACL entries. A displayed ACE identifies a principal and granted/denied rights; inheritance can add permissions from parent folders.

<b>Expected output:</b> Owner, access rules, principal SID/name, rights and inheritance flags. The output is not automatically the effective access result for every user.

<b>Next:</b> Check parent folders, nested group membership, deny ACEs and (for SMB) share permissions as a separate layer. Validate whether the principal can actually write/modify the target used by a privileged process.

<b>If access is denied:</b> Record the denial and current identity; do not bypass it. Use an approved elevated review account if the assessment scope permits.

```powershell
# Get ACL
Get-Acl C:\SensitiveFile.txt | Format-List

# Check specific user permissions
$acl = Get-Acl C:\file.txt
$acl.Access | Where-Object {$_.IdentityReference -like "*john*"}

# Grant permission
$acl = Get-Acl C:\folder
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "john.doe", "ReadAndExecute", "Allow")
$acl.AddAccessRule($rule)
Set-Acl C:\folder $acl
```

<b>What does it do?</b> <b>Process:</b> The command reads the security descriptor attached to the target file/folder or changes selected ACL entries. A displayed ACE identifies a principal and granted/denied rights; inheritance can add permissions from parent folders.

<b>Expected output:</b> Owner, access rules, principal SID/name, rights and inheritance flags. The output is not automatically the effective access result for every user.

<b>Next:</b> Check parent folders, nested group membership, deny ACEs and (for SMB) share permissions as a separate layer. Validate whether the principal can actually write/modify the target used by a privileged process.

<b>If access is denied:</b> Record the denial and current identity; do not bypass it. Use an approved elevated review account if the assessment scope permits.

---

## 🕵️ Alternate Data Streams (ADS)

<h3>
What is ADS? 
</h3>

NTFS allows files to have <b>multiple data streams</b>. The default stream holds the file content. Additional named streams are invisible to normal <code>dir</code> commands and Windows Explorer.

### Real-World Analogy

> ADS is like a <b>secret compartment in a briefcase</b>. The briefcase looks normal. Inside is regular paperwork. But in the secret compartment: stolen data, tools, malware.

### Red Team: Hide Data in ADS

```shell
REM Write hidden data to ADS
echo "Hidden malware content" > legitimate.txt:hidden_stream

REM Write malware to ADS
type C:\Tools\malware.exe > C:\Windows\notepad.exe:evil.exe

REM ADS stores data but is not a normal standalone executable path.
REM Do not assume a stream can be launched directly with CreateProcess.
REM For analysis, enumerate the stream, extract it to a controlled lab file,
REM then inspect the extracted file safely without executing it.
```

<b>What does it do?</b> <b>Process:</b> NTFS supports named data streams in addition to a file's default unnamed data stream. The commands enumerate stream names, read a selected stream or create/remove a stream in a lab. The file's ordinary size/listing may not make named-stream content obvious.

<b>Expected output:</b> A stream name (often <code>:$DATA</code> for the default stream), size and/or stream content. Not every file has additional named streams.

<b>Next:</b> Record the file path, stream name, size, hash and timestamps; identify the process/user that created it and inspect content safely. Correlate with Sysmon file events if configured.

<b>If none are listed:</b> That can be normal. Confirm the volume is NTFS and the exact path. Do not assume ADS is malicious or executable solely because it exists.

```powershell
# Write to ADS using PowerShell
"Secret data" | Set-Content -Path C:\file.txt -Stream hidden_data

# Read ADS content
Get-Content -Path C:\file.txt -Stream hidden_data
```

<b>What does it do?</b> <b>Process:</b> NTFS supports named data streams in addition to a file's default unnamed data stream. The commands enumerate stream names, read a selected stream or create/remove a stream in a lab. The file's ordinary size/listing may not make named-stream content obvious.

<b>Expected output:</b> A stream name (often <code>:$DATA</code> for the default stream), size and/or stream content. Not every file has additional named streams.

<b>Next:</b> Record the file path, stream name, size, hash and timestamps; identify the process/user that created it and inspect content safely. Correlate with Sysmon file events if configured.

<b>If none are listed:</b> That can be normal. Confirm the volume is NTFS and the exact path. Do not assume ADS is malicious or executable solely because it exists.

### Blue Team: Detect ADS

```shell
REM List ALL streams on a file
dir /R C:\suspicious_file.txt
dir /R C:\Folder\*

REM List streams with more detail
streams.exe -s C:\  (Sysinternals Streams tool)
```

<b>What does it do?</b> <b>Process:</b> NTFS supports named data streams in addition to a file's default unnamed data stream. The commands enumerate stream names, read a selected stream or create/remove a stream in a lab. The file's ordinary size/listing may not make named-stream content obvious.

<b>Expected output:</b> A stream name (often <code>:$DATA</code> for the default stream), size and/or stream content. Not every file has additional named streams.

<b>Next:</b> Record the file path, stream name, size, hash and timestamps; identify the process/user that created it and inspect content safely. Correlate with Sysmon file events if configured.

<b>If none are listed:</b> That can be normal. Confirm the volume is NTFS and the exact path. Do not assume ADS is malicious or executable solely because it exists.

```powershell
# Detect ADS on all files in a directory
Get-ChildItem C:\ -Recurse -Force -ErrorAction SilentlyContinue |
  ForEach-Object {
    $streams = Get-Item $_.FullName -Stream * -ErrorAction SilentlyContinue
    $streams | Where-Object {$_.Stream -ne ':$DATA'} |
    Select-Object @{N='File';E={$_.FileName}},
                  @{N='Stream';E={$_.Stream}},
                  @{N='Size';E={$_.Length}}
  } | Where-Object {$_ -ne $null} | Format-Table
```

<b>What does it do?</b> <b>Process:</b> NTFS supports named data streams in addition to a file's default unnamed data stream. The commands enumerate stream names, read a selected stream or create/remove a stream in a lab. The file's ordinary size/listing may not make named-stream content obvious.

<b>Expected output:</b> A stream name (often <code>:$DATA</code> for the default stream), size and/or stream content. Not every file has additional named streams.

<b>Next:</b> Record the file path, stream name, size, hash and timestamps; identify the process/user that created it and inspect content safely. Correlate with Sysmon file events if configured.

<b>If none are listed:</b> That can be normal. Confirm the volume is NTFS and the exact path. Do not assume ADS is malicious or executable solely because it exists.

---

## 🧪 Lab 1 — File Permissions

```shell
REM Create test structure
mkdir C:\PermTest
echo "Sensitive Data" > C:\PermTest\secret.txt

REM Check current permissions
icacls C:\PermTest\secret.txt

REM Remove all inherited permissions and set explicit
icacls C:\PermTest /inheritance:d
icacls C:\PermTest\secret.txt /remove "Authenticated Users"
icacls C:\PermTest\secret.txt /grant "Administrators:(F)"

REM Verify
icacls C:\PermTest\secret.txt
```

<b>What does it do?</b> <b>Process:</b> The command reads the security descriptor attached to the target file/folder or changes selected ACL entries. A displayed ACE identifies a principal and granted/denied rights; inheritance can add permissions from parent folders.

<b>Expected output:</b> Owner, access rules, principal SID/name, rights and inheritance flags. The output is not automatically the effective access result for every user.

<b>Next:</b> Check parent folders, nested group membership, deny ACEs and (for SMB) share permissions as a separate layer. Validate whether the principal can actually write/modify the target used by a privileged process.

<b>If access is denied:</b> Record the denial and current identity; do not bypass it. Use an approved elevated review account if the assessment scope permits.

---

## 🧪 Lab 2 — ADS Attack & Detection

### Red Team Simulation

```shell
REM Create innocent-looking file
echo "This is a text file" > C:\Temp\readme.txt

REM Hide secret payload in ADS
echo "This is hidden malware" > C:\Temp\readme.txt:payload

REM Verify normal dir doesn't show it
dir C:\Temp\readme.txt
REM Shows: 21 bytes (only main stream!)

REM Show the hidden stream
dir /R C:\Temp\readme.txt
REM Shows: :payload:$DATA  25 bytes (FOUND!)
```

<b>What does it do?</b> <b>Process:</b> NTFS supports named data streams in addition to a file's default unnamed data stream. The commands enumerate stream names, read a selected stream or create/remove a stream in a lab. The file's ordinary size/listing may not make named-stream content obvious.

<b>Expected output:</b> A stream name (often <code>:$DATA</code> for the default stream), size and/or stream content. Not every file has additional named streams.

<b>Next:</b> Record the file path, stream name, size, hash and timestamps; identify the process/user that created it and inspect content safely. Correlate with Sysmon file events if configured.

<b>If none are listed:</b> That can be normal. Confirm the volume is NTFS and the exact path. Do not assume ADS is malicious or executable solely because it exists.

### Blue Team Detection Script

```powershell
# Comprehensive ADS scanner
function Find-AlternateDataStreams {
  param([string]$Path = "C:\")

  Write-Host "Scanning for Alternate Data Streams in $Path..." -ForegroundColor Yellow

  Get-ChildItem -Path $Path -Recurse -Force -ErrorAction SilentlyContinue |
    ForEach-Object {
      try {
        $streams = Get-Item $_.FullName -Stream * -ErrorAction Stop
        $streams | Where-Object {$_.Stream -ne ':$DATA'} |
        ForEach-Object {
          [PSCustomObject]@{
            FilePath = $_.FileName
            HiddenStream = $_.Stream
            StreamSize = $_.Length
          }
        }
      } catch {}
    }
}

Find-AlternateDataStreams -Path "C:\Temp" | Format-Table
```

<b>Detailed walkthrough</b>

1. <b>NTFS streams:</b> A file can have its normal unnamed data stream plus additional named data streams (ADS). Ordinary directory listings may not show named-stream names.
2. <b>Enumeration:</b> The function recursively visits items under the supplied path, requests stream metadata with <code>Get-Item -Stream *</code> and filters out the default <code>:$DATA</code> stream. It reports stream name, path and size; it does not read, create or delete stream content.
3. <b>Expected output:</b> Rows for additional named streams. Files with no ADS produce no row.
4. <b>Next:</b> Record path/name/size and hash the host file. If content review is authorised, acquire it safely and preserve chain-of-custody details.
5. <b>If none are listed:</b> That can be normal. Confirm the volume is NTFS, the path is correct and access was not suppressed. Do not assume ADS is malicious or executable solely because it exists.

---

## ❓ Module 02 Quiz

<b>Q1:</b> What is the Master File Table?

> The MFT is an NTFS database containing metadata (name, size, timestamps, location, permissions) for every file and directory on the volume.

<b>Q2:</b> How would an attacker use ADS to hide malware?

> An attacker can write an executable into an ADS of an innocent file: <code>type malware.exe > readme.txt:hidden</code>. The file appears normal with regular <code>dir</code> but contains the payload in the hidden stream.

<b>Q3:</b> What icacls flag denies write permissions?

> <code>icacls file.txt /deny username:(W)</code>

---

## ✅ Module 02 Summary

- NTFS MFT stores all file metadata — critical for forensics
- ACLs control file access — misconfigured permissions are a common attack vector
- ADS allows hidden data in additional file streams — invisible to basic tools
- <code>dir /R</code> and <code>Get-Item -Stream *</code> reveal ADS
- Always audit file permissions on sensitive directories

> ➡️ <b>Next Module:</b> Processes, Services & Memory

</details>

<details>
<summary>MODULE 03 — PROCESSES, SERVICES & MEMORY</summary>

<b>Use cases:</b> Inventory running processes and services, trace parent-child relationships, inspect service configuration and recognise suspicious process behaviour.

> <b>Level:</b> Beginner–Intermediate \| <b>Track:</b> Red Team + Blue Team

---

## 🧠 What Is a Process?

A <b>process</b> is a running instance of a program. Every application you open creates at least one process.

### Real-World Analogy

> A process is like a <b>chef cooking a meal</b>. The recipe is the program (stored on disk). The chef actively cooking is the process (running in memory). Multiple chefs can follow the same recipe simultaneously — multiple processes of the same program.

### Process Anatomy

```javascript
Process
├─ PID (Process ID)       ← Unique number
├─ PPID (Parent PID)      ← Who created this process
├─ Threads               ← Execution units within process
├─ Virtual Memory        ← Private address space
├─ Handles               ← Open files, registry, network
├─ Security Token        ← Privileges and identity
└─ DLLs                  ← Libraries loaded into memory
```

<b>How to read the diagram</b>

The process is the running program container; its threads execute instructions, its virtual address space holds mapped code/data, handles reference operating-system objects, and the access token defines its security context. During investigation, connect PID/parent PID to token/user, executable path, loaded modules, handles and network activity. A process name alone is not enough to identify behaviour.

---

## 💻 Process Commands

```shell
REM List all running processes
tasklist
tasklist /FI "STATUS eq RUNNING"
tasklist /SVC           REM Show services per process
tasklist /M             REM Show loaded DLLs
tasklist /FI "IMAGENAME eq malware.exe"   REM Find specific

REM Kill a process
taskkill /PID 1234
taskkill /IM chrome.exe /F     REM Force kill by name
taskkill /F /T /IM malware.exe REM Kill process tree
```

<b>What does it do?</b> <b>Process:</b> The first command resolves the process and returns its PID, owner/path or other requested fields. A stop/kill command sends a termination request; a force switch can end the process without allowing normal cleanup.

<b>Expected output:</b> Process metadata, then a success message or access-denied/process-not-found error. The process may respawn if a service, task or watchdog restarts it.

<b>Next:</b> Before stopping a real process, identify its owner, parent, service, network activity and business purpose. Preserve volatile evidence and coordinate with the incident owner.

<b>If termination fails:</b> Check privilege, protected-process status, PID reuse and whether the process has already exited. Do not repeatedly kill a process without identifying its restart mechanism.

```powershell
# List processes
Get-Process
Get-Process | Sort-Object CPU -Descending | Select -First 10
Get-Process -Name "chrome"
Get-Process | Where-Object {$_.CPU -gt 50}  # CPU is cumulative seconds, not percentage

# Get process with full details
Get-Process | Select-Object Name, Id, CPU, WorkingSet, Path

# Kill process
Stop-Process -Name "malware" -Force
Stop-Process -Id 1234 -Force

# Get parent-child relationships
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name
```

<b>What does it do?</b> <b>Process:</b> The first command resolves the process and returns its PID, owner/path or other requested fields. A stop/kill command sends a termination request; a force switch can end the process without allowing normal cleanup.

<b>Expected output:</b> Process metadata, then a success message or access-denied/process-not-found error. The process may respawn if a service, task or watchdog restarts it.

<b>Next:</b> Before stopping a real process, identify its owner, parent, service, network activity and business purpose. Preserve volatile evidence and coordinate with the incident owner.

<b>If termination fails:</b> Check privilege, protected-process status, PID reuse and whether the process has already exited. Do not repeatedly kill a process without identifying its restart mechanism.

---

## ⚙️ Windows Services

A <b>service</b> is a process that runs in the background, typically without user interaction, usually starting at boot.

### Key Service Commands

```shell
REM List services
sc query                      REM Running services
sc query type= all            REM All services
sc qc ServiceName             REM Configuration

REM Control services
sc start ServiceName
sc stop ServiceName
sc delete ServiceName

REM Query via tasklist
tasklist /SVC
```

<b>Detailed walkthrough</b>

- <b>Query:</b> Reads the Service Control Manager database for service name, state, start mode, executable path and run-as identity.
- <b>State change:</b> Start/stop sends a control request to the service; create/delete/configuration commands alter the host and usually require administrative rights.
- <b>Expected output:</b> Service state/configuration or a success/error status. A service can host multiple processes or share a process with other services.
- <b>Next:</b> Map service name → PID → executable path → service account → service DACL → binary and parent-directory ACLs → dependencies and logs.
- <b>If not found/access denied:</b> Check exact service name (not display name), permissions and whether the service is installed. Do not treat the inability to query as proof of a weak service.

```powershell
# Service management
Get-Service
Get-Service | Where-Object {$_.Status -eq 'Running'}
Get-Service -Name "wuauserv"   # Windows Update

Start-Service -Name "ServiceName"
Stop-Service -Name "ServiceName" 

# Find services with suspicious paths
Get-CimInstance Win32_Service |
  Select Name, PathName, StartMode, State |
  Where-Object {$_.PathName -like "*Temp*" -or $_.PathName -like "*AppData*"}
```

<b>Detailed walkthrough</b>

- <b>Query:</b> Reads the Service Control Manager database for service name, state, start mode, executable path and run-as identity.
- <b>State change:</b> Start/stop sends a control request to the service; create/delete/configuration commands alter the host and usually require administrative rights.
- <b>Expected output:</b> Service state/configuration or a success/error status. A service can host multiple processes or share a process with other services.
- <b>Next:</b> Map service name → PID → executable path → service account → service DACL → binary and parent-directory ACLs → dependencies and logs.
- <b>If not found/access denied:</b> Check exact service name (not display name), permissions and whether the service is installed. Do not treat the inability to query as proof of a weak service.

---

## 🔍 Security: Malware Process Detection

### Red Team: Process Injection Concept

Attackers inject malicious code into legitimate processes (svchost.exe, explorer.exe) so that malware runs under a trusted process name.

### Blue Team: Suspicious Process Indicators

```powershell
# Find processes with no parent or suspicious parents
$processes = Get-CimInstance Win32_Process |
  Select ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine

# Show parent-child tree
$processes | ForEach-Object {
  $parent = $processes | Where-Object {$_.ProcessId -eq $_.ParentProcessId}
  [PSCustomObject]@{
    PID = $_.ProcessId
    Name = $_.Name
    ParentPID = $_.ParentProcessId
    ParentName = ($processes | Where-Object {$_.ProcessId -eq $_.ParentProcessId}).Name
    Path = $_.ExecutablePath
  }
} | Format-Table
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

### Suspicious Process Indicators

```javascript
Red Flags to Investigate:
✔ svchost.exe NOT in C:\Windows\System32
✔ Unexpected parent process or parent PID that cannot be resolved (investigate context; PID 0 is a valid parent for the System process)
✔ Known process name but different path
✔ Very high CPU with no clear purpose
✔ Process making outbound network connections
✔ Process with no description or company name 
```

<b>How to use this block:</b> Treat each indicator as a reason to investigate, not proof of malware. Collect full path, command line, parent PID/process, user, integrity level, signature/hash, loaded modules and network connections. Compare with a known-good baseline and correlate process-creation events before classifying it.

---

## 🧪 Lab 1 — Monitor Suspicious Processes

```powershell
# Comprehensive suspicious process checker
function Get-SuspiciousProcesses {
    Write-Host "=== Suspicious Process Analysis ==" -ForegroundColor Red

    # Processes in non-standard locations
    Write-Host "`n[!] Processes in suspicious locations:" -ForegroundColor Yellow
    Get-CimInstance Win32_Process | Where-Object {
        $_.ExecutablePath -and (
        $_.ExecutablePath -like "*\Temp\*" -or
        $_.ExecutablePath -like "*\AppData\*" -or
        $_.ExecutablePath -like "*\Downloads\*" -or
        $_.ExecutablePath -like "*\Public\*")
    } | Select Name, ProcessId, ExecutablePath | Format-Table 

    # Processes whose executable path could not be read.
    # This can be caused by permissions or protected processes; it is not proof of injection.
    Write-Host "`n[?] Processes with no accessible executable path:" -ForegroundColor Yellow
    Get-CimInstance Win32_Process | Where-Object {
        !$_.ExecutablePath -and $_.Name -ne "System" -and $_.Name -ne "Idle"
    } | Select Name, ProcessId, CommandLine | Format-Table 
}

Get-SuspiciousProcesses
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## 🧪 Lab 2 — Service Security Audit

```powershell
# Audit all services for security issues
function Invoke-ServiceSecurityAudit {
    Write-Host "=== Service Security Audit ==" -ForegroundColor Cyan 

    # Services running as SYSTEM with non-standard paths
    Write-Host "`n[!] High-privilege services with suspicious paths:" -ForegroundColor Yellow
    Get-CimInstance Win32_Service | Where-Object {
        ($_.StartName -like "*SYSTEM*" -or $_.StartName -like "*LocalSystem*") -and
        ($_.PathName -like "*Temp*" -or $_.PathName -like "*AppData*" -or
         $_.PathName -like "*Users\*")
    } | Select Name, PathName, StartName, State | Format-Table -AutoSize

    # Services set to auto-start
    Write-Host "`n[+] Auto-start services (potential persistence):" -ForegroundColor Yellow
    Get-CimInstance Win32_Service | Where-Object {
        $_.StartMode -eq "Auto" -and
        $_.PathName -notlike "*System32*" -and
        $_.PathName -notlike "*SysWOW64*"
    } | Select Name, PathName, StartName | Format-Table -AutoSize
}

Invoke-ServiceSecurityAudit
```

<b>What does it do?</b> <b>Process:</b> Windows queries the Service Control Manager for installed service records and selected configuration fields.

<b>Expected output:</b> Service name/display name, state, start mode, binary path and service account. Shared-process services can have the same PID; not every service has a separate executable.

<b>Next:</b> For an unusual service, verify publisher/version, map service to PID, inspect service DACL, binary/parent-folder ACL, dependencies and recent installation/state-change events.

<b>If a service is missing:</b> Confirm the exact service name and host; the service may be disabled, removed or not installed on that Windows edition.

---

## ❓ Module 03 Quiz

<b>Q1:</b> What is the difference between a process and a service?

> A process is any running program instance. A service is a special type of process that runs in the background, typically without user interaction, often starting automatically at boot.

<b>Q2:</b> How does process injection help attackers?

> Process injection inserts malicious code into a legitimate running process (like svchost.exe). This hides the malware under a trusted process name, evading process-name-based detection.

<b>Q3:</b> What command shows which DLLs are loaded by each process?

> <code>tasklist /M</code> (CMD) or <code>Get-Process | Select-Object Modules</code> (PowerShell)

---

## ✅ Module 03 Summary

- Every running program is a process with a unique PID and parent PPID
- Services are background processes that run without user interaction
- Process parent-child relationships reveal attack chains
- Malware often hides in legitimate process names or injects into them
- Always investigate processes in non-standard locations (Temp, AppData)

> ➡️ <b>Next Module:</b> Windows Registry

</details>

<details>
<summary>MODULE 04 — WINDOWS REGISTRY</summary>

<b>Use cases:</b> Query registry hives and values, understand application configuration, inspect startup locations and investigate registry-based persistence indicators.

> <b>Level:</b> Intermediate \| <b>Track:</b> Red Team + Blue Team

> ⚠️ <b>WARNING:</b> Incorrect registry edits can break Windows. Always backup the registry before editing: <code>reg export HKLM C:\registry_backup.reg</code>

---

## 🎯 What Is the Registry?

The Windows Registry is a hierarchical database that stores configuration settings for Windows, hardware, software, and users.

### Real-World Analogy

> The Registry is like a <b>hospital's master configuration database</b>. It stores: how every department operates, which doctors are authorized, what medications are available, start-up procedures. Change the wrong setting and the hospital malfunctions.

---

## 🏗️ Registry Structure

```javascript
REGISTRY ROOT
├─ HKEY_LOCAL_MACHINE (HKLM)
│   ├─ SOFTWARE         ← Installed software config
│   ├─ SYSTEM           ← Device drivers, services
│   ├─ SECURITY         ← Protected local security policy and LSA secrets
│   └─ SAM              ← Protected local account database; stores password hashes
├─ HKEY_CURRENT_USER (HKCU)
│   ├─ SOFTWARE         ← Per-user application settings
│   └─ Environment      ← User environment variables
├─ HKEY_USERS (HKU)
│   └─ (All user profiles)
├─ HKEY_CLASSES_ROOT (HKCR)
│   └─ File type associations
└─ HKEY_CURRENT_CONFIG (HKCC)
    └─ Current hardware profile
```

<b>How to read the diagram:</b> Hives are registry data stores; keys form the hierarchy; values store named data with a registry type. Identify whether a setting is under HKLM (machine-wide), HKCU (current user), HKU (loaded user hives), HKCR (class registration view) or HKCC (current hardware profile). Confirm the correct hive and registry view.

### Security Significance

| Key | What Attackers Want |
| --- | --- |
| <code>HKLM\SAM</code> | Protected local account database containing password hashes; access is restricted |
| <code>HKLM\SYSTEM\CurrentControlSet\Services</code> | Install malicious services |
| <code>HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run</code> | User-level persistence |
| <code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run</code> | System-wide persistence |

---

## 💻 Registry Commands

```shell
REM Query registry
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
reg query HKLM /s /f "password"  REM Search for "password" everywhere!

REM Add registry key
reg add "HKCU\SOFTWARE\TestKey" /v TestValue /t REG_SZ /d "TestData"

REM Add persistence (malware technique)
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" ^  
  /v "UpdateService" /t REG_SZ /d "C:\Temp\malware.exe" /f

REM Delete key
reg delete "HKCU\SOFTWARE\TestKey" /f

REM Export / Import (backup)
reg export HKLM C:\full_backup.reg
reg import C:\registry_restore.reg
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

```powershell
# Query registry
Get-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
Get-Item "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion"

# Get all values in a key
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Services\" |
  ForEach-Object {
      Get-ItemProperty -LiteralPath $_.PSPath
  } | Select-Object PSChildName, ImagePath

# Add persistence (lab only!)
Set-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" `
  -Name "LegitService" -Value "C:\Temp\payload.exe"

# Detect: Find all Run key entries
Get-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
                        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" |
  Select * -ExcludeProperty PS*
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🔒 Security: Persistence Techniques

### Run Keys (Most Common Persistence)

```javascript
Persistence Run Key Locations:

[SYSTEM-WIDE - requires admin]
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run

[USER-LEVEL - no admin needed]
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce

[LESS COMMON]
HKLM\SYSTEM\CurrentControlSet\Services  (services)
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
  (Userinit, Shell values)
```

<b>How to use this block:</b> Run/RunOnce values are registry-based logon/startup locations. Determine whether the value is under the current-user or machine hive, record its exact data/command, identify the referenced file and inspect who can modify the key or file. Validate publisher, hash and deployment owner before changing it.

### Winlogon Hijack (Advanced Persistence)

```shell
REM Legitimate:
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
REM Should show: Userinit = C:\Windows\system32\userinit.exe,
REM Should show: Shell = explorer.exe

REM Malicious modification:
reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" ^
  /v Userinit /t REG_SZ ^
  /d "C:\Windows\system32\userinit.exe,C:\Temp\backdoor.exe" /f
REM Now backdoor runs at every login!
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🧪 Lab 1 — Persistence via Run Keys

```shell
REM Red Team Lab (Lab VM ONLY)
REM Step 1: Create fake payload
echo @echo off > C:\Temp\fake_update.bat
echo echo Running update... >> C:\Temp\fake_update.bat
echo ping 127.0.0.1 -n 5 >> C:\Temp\fake_update.bat

REM Step 2: Add to Run key for persistence
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "WindowsUpdate" /t REG_SZ /d "C:\Temp\fake_update.bat" /f

REM Step 3: Verify
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

REM Cleanup!
reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "WindowsUpdate" /f
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🧪 Lab 2 — Blue Team: Detect Registry Persistence

```powershell
# Comprehensive persistence detector
function Find-RegistryPersistence {
    Write-Host "=== Registry Persistence Hunter ==" -ForegroundColor Red

    $runKeys = @(
        "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
        "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce",
        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce",
        "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run"
    )

    foreach ($key in $runKeys) {
        Write-Host "`n[+] Checking: $key" -ForegroundColor Yellow
        try {
            $props = Get-ItemProperty -Path $key -ErrorAction Stop
            $props.PSObject.Properties |
              Where-Object {$_.Name -notlike "PS*"} |
              ForEach-Object {
                Write-Host "  Name: $($_.Name)" -ForegroundColor White
                Write-Host "  Path: $($_.Value)" -ForegroundColor Cyan

                # Check if the file exists
                $exePath = $_.Value -replace '"',''
                if (Test-Path $exePath) {
                  $sig = Get-AuthenticodeSignature $exePath -ErrorAction SilentlyContinue
                  Write-Host "  Signed: $($sig.Status)" -ForegroundColor $(if($sig.Status -eq 'Valid'){'Green'}else{'Red'})
                } else {
                  Write-Host "  FILE NOT FOUND - Suspicious!" -ForegroundColor Red
                }
              }
        } catch {
            Write-Host "  (Key not found)" -ForegroundColor Gray
        }
    }
}

Find-RegistryPersistence
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## ❓ Module 04 Quiz

<b>Q1:</b> What registry key contains user-level startup persistence that requires no admin rights?

> <code>HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run</code>

<b>Q2:</b> What sensitive data is stored in HKLMSAM?

> Windows user account password hashes.

<b>Q3:</b> How would you search for the word "password" across the entire registry?

> <code>reg query HKLM /s /f "password"</code> and <code>reg query HKCU /s /f "password"</code>

---

## ✅ Module 04 Summary

- Registry is Windows' central configuration database
- Run keys are the most common persistence mechanism used by malware
- HKLM requires admin; HKCU doesn't — attackers prefer HKCU for low-privilege persistence
- Always monitor Run, RunOnce, Winlogon, and Services registry locations
- <code>reg export</code> before any changes; <code>Get-ItemProperty</code> for PowerShell inspection

> ➡️ <b>Next Module:</b> Users, Groups & Privileges

</details>

<details>
<summary>MODULE 05 — USERS, GROUPS & PRIVILEGES</summary>

<b>Use cases:</b> Audit local accounts and groups, identify administrative context, understand UAC and inspect assigned user rights.

> <b>Level:</b> Intermediate \| <b>Track:</b> Red Team + Blue Team

---

## 👤 User Account Types

| Account Type | Privileges | Security Risk |
| --- | --- | --- |
| <b>Administrator</b> | Full system control | Highest — protect strictly |
| <b>Standard User</b> | Limited, no system changes | Lower risk |
| <b>Guest</b> | Built-in guest identity with restricted access | Keep disabled unless a documented requirement exists |
| <b>SYSTEM</b> | Built-in LocalSystem service identity with extensive local privileges | Frequently targeted; not universally more powerful for every resource |
| <b>Service Accounts</b> | Specific service rights | Often over-privileged |

---

## 💻 User Management Commands

```shell
REM List users
net user 
net user username          REM Detailed info

REM Create user
net user newuser * /add   REM Prompts for a password instead of exposing it in command history

REM Delete user
net user newuser /delete

REM Change password (prompts securely)
net user username *

REM Disable/Enable account
net user username /active:no
net user username /active:yes

REM List groups
net localgroup
net localgroup Administrators

REM Add to admins 
net localgroup Administrators username /add

REM Who am I?
whoami
whoami /all           REM Full privileges
whoami /groups        REM My groups
whoami /priv          REM My privileges
```

<b>What does it do?</b> <b>Process:</b> Read-only commands enumerate local users/groups and membership. Account-management commands create, disable, delete or change group membership in the local Security Accounts Manager database.

<b>Expected output:</b> Account names, enabled/disabled state, group membership and command success/error. Domain accounts and domain group membership require separate AD queries.

<b>Next:</b> Compare privileged membership with the approved baseline; verify owner, purpose, last logon and account status. Correlate account/group changes with Security events such as 4720/4722/4726/4732 when auditing is enabled.

<b>If a command fails:</b> Check whether the target is local or domain-based, whether the account exists and whether the current token has required rights. Use a dedicated lab account for write operations and remove it only after preserving evidence.

```powershell
# User management
Get-LocalUser
Get-LocalUser | Select Name, Enabled, LastLogon, PasswordExpires

$securePassword = Read-Host "Enter a lab password" -AsSecureString
New-LocalUser -Name "testuser" -Password $securePassword
Remove-LocalUser -Name "testuser"

Get-LocalGroup
Get-LocalGroupMember -Group "Administrators"

Add-LocalGroupMember -Group "Administrators" -Member "testuser"
```

<b>What does it do?</b> <b>Process:</b> Read-only commands enumerate local users/groups and membership. Account-management commands create, disable, delete or change group membership in the local Security Accounts Manager database.

<b>Expected output:</b> Account names, enabled/disabled state, group membership and command success/error. Domain accounts and domain group membership require separate AD queries.

<b>Next:</b> Compare privileged membership with the approved baseline; verify owner, purpose, last logon and account status. Correlate account/group changes with Security events such as 4720/4722/4726/4732 when auditing is enabled.

<b>If a command fails:</b> Check whether the target is local or domain-based, whether the account exists and whether the current token has required rights. Use a dedicated lab account for write operations and remove it only after preserving evidence.

---

## 🔐 User Account Control (UAC)

UAC is Windows' security mechanism that requires explicit approval for administrative actions.

```javascript
UAC Prompt Flow:
[Standard User requests admin action]
          ↓
  [UAC prompt appears]
          ↓
  [Admin approves?]
     YES ↓        NO ↓
  [Action runs]  [Access Denied]
```

<b>How to read the diagram:</b> UAC commonly runs an administrator's desktop apps with a filtered token and uses consent/credential prompts for elevation. Compare current token, integrity level and enabled groups before assuming administrative rights. UAC is not a boundary that protects a system from an administrator who approves elevation.

### UAC Bypass (Red Team concept — for awareness)

Attackers use techniques like:

- fodhelper.exe registry hijack
- eventvwr.exe COM hijack
- DLL hijacking of auto-elevated processes

### Blue Team UAC Hardening

```shell
REM Check UAC level
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v EnableLUA
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v ConsentPromptBehaviorAdmin
REM ConsentPromptBehaviorAdmin values:
REM 0 = Elevate without prompting (least secure)
REM 1 = Prompt for credentials on the secure desktop
REM 2 = Prompt for consent on the secure desktop
REM 3 = Prompt for credentials
REM 4 = Prompt for consent
REM 5 = Prompt for consent for non-Windows binaries (default)
REM EnableLUA=0 disables UAC; do not use on a normal workstation.
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

<h2>
🔑 Windows Privileges 
</h2>

| Privilege | What It Allows | Attacker Value |
| --- | --- | --- |
| <code>SeDebugPrivilege</code> | Request debugging access to processes, subject to protection boundaries | May be relevant to process-memory access; LSASS protections can still prevent access |
| <code>SeImpersonatePrivilege</code> | Impersonate tokens | Token theft attacks |
| <code>SeTakeOwnershipPrivilege</code> | Take ownership of an object | May enable a subsequent permission change; ownership alone does not grant unrestricted file access |
| <code>SeLoadDriverPrivilege</code> | Load device drivers, subject to Windows signing and policy controls | Potential kernel-level impact; privilege alone does not bypass driver security controls |
| <code>SeBackupPrivilege</code> | Read files using backup semantics when the privilege is enabled and correctly used | Can expose protected data in backup operations; access is not automatic |
| <code>SeRestorePrivilege</code> | Write or restore files using restore semantics when the privilege is enabled and correctly used | Can affect protected files during restore operations; access is not automatic |

---

## 🧪 Lab 1 — User and Privilege Audit

```powershell
# Security-focused user audit
function Invoke-UserSecurityAudit {
    Write-Host "=== User Security Audit ==" -ForegroundColor Cyan

    # Administrators group members
    Write-Host "`n[+] Administrators Group Members:" -ForegroundColor Yellow
    Get-LocalGroupMember -Group "Administrators" |
      Select Name, ObjectClass, PrincipalSource | Format-Table

    # Enabled accounts
    Write-Host "`n[+] All enabled user accounts:" -ForegroundColor Yellow
    Get-LocalUser | Where-Object {$_.Enabled -eq $true} |
      Select Name, Enabled, LastLogon, PasswordExpires, Description | Format-Table

    # Enabled accounts with no recorded last logon — review, do not assume compromise.
    Write-Host "`n[?] Enabled accounts with no recorded last logon:" -ForegroundColor Yellow
    Get-LocalUser | Where-Object {
        $_.Enabled -eq $true -and $_.LastLogon -eq $null
    } | Select Name, Enabled, Description | Format-Table

    # Current privileges
    Write-Host "`n[+] Current user privileges:" -ForegroundColor Yellow
    whoami /priv  
}

Invoke-UserSecurityAudit
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

---

## 🧪 Lab 2 — Create and Audit a Test Local Administrator (Lab VM Only)

```shell
REM Create a clearly named lab account; Windows accounts are not hidden by this comment.
net user lab_audit_test * /add
net user lab_audit_test /comment:"Temporary authorised lab account"
net localgroup Administrators lab_audit_test /add
REM Remove the test account and group membership after the exercise:
REM net localgroup Administrators lab_audit_test /delete
REM net user lab_audit_test /delete

REM Blue Team: Detect it
net localgroup Administrators
net user | findstr svc 
```

<b>What does it do?</b> <b>Process:</b> Read-only commands enumerate local users/groups and membership. Account-management commands create, disable, delete or change group membership in the local Security Accounts Manager database.

<b>Expected output:</b> Account names, enabled/disabled state, group membership and command success/error. Domain accounts and domain group membership require separate AD queries.

<b>Next:</b> Compare privileged membership with the approved baseline; verify owner, purpose, last logon and account status. Correlate account/group changes with Security events such as 4720/4722/4726/4732 when auditing is enabled.

<b>If a command fails:</b> Check whether the target is local or domain-based, whether the account exists and whether the current token has required rights. Use a dedicated lab account for write operations and remove it only after preserving evidence.

```powershell
# Blue Team: Find recently created accounts
Get-LocalUser | Where-Object {
    $_.Enabled -eq $true
} | Select Name, Enabled, Description,
    @{N='PasswordAge';E={(Get-Date)-$_.PasswordLastSet}} |
  Where-Object {$_.PasswordAge.Days -lt 7} |
  Format-Table
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

---

## ❓ Module 05 Quiz

<b>Q1:</b> Which privilege can be relevant to process-memory access, and why does it not guarantee LSASS dumping?

<blockquote>
<code>SeDebugPrivilege</code> can permit access to many processes, but LSASS may be protected by Protected Process Light and Credential Guard. The privilege alone does not guarantee that LSASS memory can be read or dumped. 
</blockquote>

<b>Q2:</b> Why is SeImpersonatePrivilege dangerous?

> It allows a process to impersonate another user's security token, enabling privilege escalation attacks like token impersonation (Potato attacks).

<b>Q3:</b> What command lists all your current privileges?

> <code>whoami /priv</code>

---

## ✅ Module 05 Summary

- LocalSystem has extensive local privileges, but its effective access depends on the resource and security boundary.
- SeDebugPrivilege and SeImpersonatePrivilege are sensitive privileges; neither is automatically exploitable.
- UAC reduces unintended elevation but is not a complete security boundary.
- Audit membership of local Administrators and other privileged groups.
- An account with no recorded logon is not automatically malicious; investigate its owner, purpose, status and creation history.

> ➡️ <b>Next Module:</b> Networking Fundamentals in Windows

</details>

<details>
<summary>MODULE 06 — NETWORKING FUNDAMENTALS IN WINDOWS</summary>

<b>Use cases:</b> Inspect IP configuration, DNS, routes, ARP, listening ports and active connections during host enumeration.

> <b>Level:</b> Intermediate \| <b>Track:</b> Red Team + Blue Team

---

## 🌐 Core Networking Concepts

| Concept | What It Is | Security Relevance |
| --- | --- | --- |
| <b>IP Address</b> | Unique network identifier | Source of attacks |
| <b>MAC Address</b> | Hardware identifier | Network forensics |
| <b>DNS</b> | Domain to IP translation | C2 domains, DNS poisoning |
| <b>DHCP</b> | Automatic IP assignment | Rogue DHCP attacks |
| <b>Port</b> | Service endpoint number | Open ports = attack surface |

---

## 💻 Essential Network Commands

```shell
REM IP configuration
ipconfig /all                    REM Full details
ipconfig /release                REM Release DHCP
ipconfig /renew                  REM Renew DHCP
ipconfig /flushdns               REM Flush DNS cache

REM Connectivity tests
ping 8.8.8.8                    REM Test connectivity
ping -n 1 target_ip             REM Single ping
tracert 8.8.8.8                 REM Trace network path

REM Active connections
netstat -ano                    REM All connections with PIDs
netstat -an | findstr LISTENING  REM Only listening ports
netstat -an | findstr ESTABLISHED REM Only established connections

REM ARP table (IP to MAC)
arp -a
arp -d                          REM Clear ARP cache

REM DNS
nslookup google.com             REM DNS lookup
nslookup -type=MX google.com    REM Mail records
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

```powershell
# Network information
Get-NetIPAddress                         # IP addresses
Get-NetIPAddress -AddressFamily IPv4     # IPv4 only
Get-NetAdapter                           # Network adapters
Get-NetRoute                             # Routing table
Get-DnsClientCache                       # DNS cache
Clear-DnsClientCache                     # Flush DNS

# Connectivity tests
Test-NetConnection -ComputerName google.com -Port 443
Test-NetConnection -ComputerName 8.8.8.8
Test-Connection -ComputerName 8.8.8.8 -Count 1

# Get all TCP connections with process names
Get-NetTCPConnection | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        LocalPort = $_.LocalPort
        RemoteAddress = $_.RemoteAddress
        RemotePort = $_.RemotePort
        State = $_.State
        ProcessName = $proc.Name
        PID = $_.OwningProcess
    }
} | Sort-Object State | Format-Table
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

---

## 🔍 Security: Detect Suspicious Connections

```powershell
# Find processes making external network connections
function Find-SuspiciousConnections {
    Write-Host "=== Suspicious Network Connections ==" -ForegroundColor Red

    $internalRanges = @(
        '10.', '192.168.',
        '172.16.', '172.17.', '172.18.', '172.19.', '172.20.', '172.21.',
        '172.22.', '172.23.', '172.24.', '172.25.', '172.26.', '172.27.',
        '172.28.', '172.29.', '172.30.', '172.31.',
        '127.', '169.254.', '0.0.0.0', '::1', 'fe80:'
    )

    Get-NetTCPConnection -State Established | ForEach-Object {
        $conn = $_
        $isExternal = $true
        foreach ($range in $internalRanges) {
            if ($conn.RemoteAddress -like "$range*") {
                $isExternal = $false
                break
            }
        }

        if ($isExternal) {
            $proc = Get-Process -Id $conn.OwningProcess -ErrorAction SilentlyContinue
            [PSCustomObject]@{
                Process = $proc.Name
                PID = $conn.OwningProcess
                RemoteIP = $conn.RemoteAddress
                RemotePort = $conn.RemotePort
                LocalPort = $conn.LocalPort
            }
        }
    } | Format-Table -AutoSize
}

Find-SuspiciousConnections
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## 🧪 Lab 1 — Network Port Analysis

```shell
REM Find what process owns each listening port
netstat -ano | findstr LISTENING
REM Then look up the PID:
tasklist /FI "PID eq [PID_from_above]"
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

```powershell
# Match listening ports to processes
Get-NetTCPConnection -State Listen |
  ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
      Port = $_.LocalPort
      Process = $proc.Name
      PID = $_.OwningProcess
      Path = $proc.Path
    }
  } | Sort-Object Port | Format-Table
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## ❓ Module 06 Quiz

<b>Q1:</b> What does <code>netstat -ano</code> show?

> All active TCP/UDP connections and listening ports, including the process ID (PID) that owns each connection.

<b>Q2:</b> How would you identify if malware is communicating with an external server?

> Use <code>Get-NetTCPConnection</code> to list established connections, filter out internal IP ranges (10.x, 192.168.x, 172.16-31.x), and map remaining connections to their owning processes using PID.

---

## ✅ Module 06 Summary

- <code>netstat -ano</code> is the first tool to run during incident response
- Map every listening port to its owning process and verify legitimacy
- External connections from unexpected processes are high-priority alerts
- <code>Test-NetConnection</code> is PowerShell's versatile connectivity tester
- DNS cache (<code>Get-DnsClientCache</code>) reveals recently resolved domains

> ➡️ <b>Next Module:</b> Advanced Networking & Troubleshooting

</details>

<details>
<summary>MODULE 07 — ADVANCED NETWORKING & TROUBLESHOOTING</summary>

## 1. Learning objectives

By the end of this module, you should be able to:

- Inspect Windows Defender Firewall profiles and rules.
- Troubleshoot DNS resolution and inspect the DNS client cache.
- Read and modify the IPv4 routing table in a controlled lab.
- Inspect saved wireless profiles and understand credential exposure.
- Enumerate active TCP connections and relate them to processes.
- Recognise possible command-and-control (C2) indicators without treating a single indicator as proof.

## 2. Windows Defender Firewall

Windows Defender Firewall filters network traffic using rules. Rules can apply to inbound or outbound traffic and to Domain, Private or Public profiles.

### Check firewall status

```shell
netsh advfirewall show allprofiles
netsh advfirewall firewall show rule name=all
```

<b>Detailed walkthrough</b>

1. The command reads the effective firewall profile/rule configuration; it does not prove that a remote port is reachable from every network location.
2. Review profile (Domain/Private/Public), direction (Inbound/Outbound), action (Allow/Block), enabled state, protocol, local/remote port, program/service and remote address scope.
3. <b>Expected output:</b> Rule names and policy fields. A broad allow rule may be narrowed by profile, address, interface or service conditions.
4. <b>Next:</b> For an open local listener, map port → PID/process → service, then match the applicable firewall rule. Test from an authorised remote vantage point if you need to confirm reachability.
5. <b>If a rule is missing:</b> Check effective policy, Group Policy/MDM management, profile state and whether another rule or upstream firewall changes the result. Do not disable the firewall as a shortcut.

### Inspect enabled rules with PowerShell

```powershell
Get-NetFirewallRule -Enabled True |
    Select-Object DisplayName, Direction, Action, Profile
```

<b>Detailed walkthrough</b>

1. The command reads the effective firewall profile/rule configuration; it does not prove that a remote port is reachable from every network location.
2. Review profile (Domain/Private/Public), direction (Inbound/Outbound), action (Allow/Block), enabled state, protocol, local/remote port, program/service and remote address scope.
3. <b>Expected output:</b> Rule names and policy fields. A broad allow rule may be narrowed by profile, address, interface or service conditions.
4. <b>Next:</b> For an open local listener, map port → PID/process → service, then match the applicable firewall rule. Test from an authorised remote vantage point if you need to confirm reachability.
5. <b>If a rule is missing:</b> Check effective policy, Group Policy/MDM management, profile state and whether another rule or upstream firewall changes the result. Do not disable the firewall as a shortcut.

### Inspect inbound allow rules and their ports

```powershell
Get-NetFirewallRule -Direction Inbound -Action Allow -Enabled True |
    ForEach-Object {
        $rule = $_
        $port = Get-NetFirewallPortFilter -AssociatedNetFirewallRule $rule
        [PSCustomObject]@{
            Name      = $rule.DisplayName
            Profile   = $rule.Profile
            Protocol  = $port.Protocol
            LocalPort = $port.LocalPort
        }
    } | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

1. The command reads the effective firewall profile/rule configuration; it does not prove that a remote port is reachable from every network location.
2. Review profile (Domain/Private/Public), direction (Inbound/Outbound), action (Allow/Block), enabled state, protocol, local/remote port, program/service and remote address scope.
3. <b>Expected output:</b> Rule names and policy fields. A broad allow rule may be narrowed by profile, address, interface or service conditions.
4. <b>Next:</b> For an open local listener, map port → PID/process → service, then match the applicable firewall rule. Test from an authorised remote vantage point if you need to confirm reachability.
5. <b>If a rule is missing:</b> Check effective policy, Group Policy/MDM management, profile state and whether another rule or upstream firewall changes the result. Do not disable the firewall as a shortcut.

### Create and remove a lab firewall rule

```shell
netsh advfirewall firewall add rule name="Lab-Allow-8080" dir=in action=allow protocol=TCP localport=8080
netsh advfirewall firewall show rule name="Lab-Allow-8080"
netsh advfirewall firewall delete rule name="Lab-Allow-8080"
```

<b>What does it do?</b> <b>Process:</b> The command adds or removes a rule in Windows Defender Firewall policy. Rule scope can include direction, action, protocol, local/remote ports, program/service, profile and remote addresses.

<b>Expected output:</b> Rule creation/deletion status; query the rule afterward to confirm the effective stored configuration. A rule's existence does not prove traffic is permitted—another block rule, profile, upstream firewall or routing condition may affect the result.

<b>Next:</b> Check the active firewall profile and rule filters, then test only the intended source/destination/port from an authorised host. Export or record the original policy before a lab change.

<b>If traffic still fails:</b> Check service state, listener binding, address family, route, profile, rule precedence and upstream controls. Do not disable all firewall profiles.

### Add and remove a blocking rule with PowerShell

```powershell
New-NetFirewallRule -DisplayName "Lab-Block-Test-IP" -Direction Outbound -RemoteAddress "203.0.113.10" -Action Block -Protocol TCP
Get-NetFirewallRule -DisplayName "Lab-Block-Test-IP"
Remove-NetFirewallRule -DisplayName "Lab-Block-Test-IP"
```

<b>What does it do?</b> <b>Process:</b> The command adds or removes a rule in Windows Defender Firewall policy. Rule scope can include direction, action, protocol, local/remote ports, program/service, profile and remote addresses.

<b>Expected output:</b> Rule creation/deletion status; query the rule afterward to confirm the effective stored configuration. A rule's existence does not prove traffic is permitted—another block rule, profile, upstream firewall or routing condition may affect the result.

<b>Next:</b> Check the active firewall profile and rule filters, then test only the intended source/destination/port from an authorised host. Export or record the original policy before a lab change.

<b>If traffic still fails:</b> Check service state, listener binding, address family, route, profile, rule precedence and upstream controls. Do not disable all firewall profiles.

<b>Important:</b> Do not disable all firewall profiles as a troubleshooting shortcut. If a lab requires a policy change, change only the specific test rule and restore the original configuration afterward.

## 3. DNS troubleshooting and security

The Domain Name System (DNS) translates names into records such as IP addresses. DNS also supports record types used by legitimate services, including TXT and MX records.

### Query DNS records with CMD

```shell
nslookup example.com
nslookup -type=A example.com
nslookup -type=MX example.com
nslookup -type=TXT example.com
nslookup -type=NS example.com
nslookup example.com 8.8.8.8
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

### Inspect and refresh the DNS client cache

```shell
ipconfig /displaydns
ipconfig /flushdns
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

### Query DNS with PowerShell

```powershell
Resolve-DnsName example.com
Resolve-DnsName -Name example.com -Type TXT
Get-DnsClientCache |
    Select-Object Entry, RecordName, Type, Data, TimeToLive
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

### Triage unusual DNS cache entries

```powershell
Get-DnsClientCache | ForEach-Object {
    $name = $_.Entry
    if ($name -and ($name.Length -gt 40 -or ($name -split '\.').Count -gt 5)) {
        [PSCustomObject]@{
            Domain = $name
            Data   = $_.Data
            TTL    = $_.TimeToLive
        }
    }
} | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- <b>DNS query:</b> Windows asks the configured resolver for the requested record type (A, AAAA, MX, TXT, NS, etc.). The answer may be cached and can vary by resolver and time.
- <b>DNS cache inspection:</b> Reads recently cached name/record data on this endpoint; it is not a complete history of all DNS requests.
- <b>Expected output:</b> Query name, record type, answer/data and TTL, or an NXDOMAIN/timeout/other resolver error.
- <b>Next:</b> Compare the answer with the expected resolver and domain context; correlate unusual names with the process that made the request and network telemetry.
- <b>If no result:</b> Check DNS server configuration, suffix/search list, record type, cache expiry, VPN and resolver reachability. Try <code>Resolve-DnsName</code> or <code>nslookup</code> against the approved resolver.

Long names, TXT records or high query counts are leads only; correlate before calling it tunnelling.

### DNS tunnelling — what to investigate

DNS tunnelling can encode data inside DNS queries and responses. During an investigation, look for combinations of:

- Unusually long or high-entropy subdomains.
- Repeated queries to the same unusual domain.
- High query volume or regular beacon-like timing.
- Unexpected TXT queries or unusual record patterns.
- A suspicious process responsible for generating the traffic.

<b>Important:</b> TXT records and long domain names are not proof of tunnelling. Correlate DNS telemetry with endpoint process data, network logs and the domain's context.

## 4. Routing and network interface inspection

A routing table tells Windows where to send traffic for different destination networks.

### View the routing table

```shell
route print
route print -4
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

### Inspect interfaces

```shell
netsh interface ipv4 show interfaces
ipconfig /all
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

### Add and remove a test route

```shell
route add 10.10.10.0 mask 255.255.255.0 192.168.1.1
route print -4
route delete 10.10.10.0
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

## 5. Portproxy awareness

Windows portproxy can forward traffic from a local listening address and port to another destination. It is a legitimate administration feature, but unexpected entries can indicate network pivoting.

```shell
netsh interface portproxy show all
netsh interface portproxy show v4tov4
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

```shell
netsh interface portproxy delete v4tov4 listenaddress=127.0.0.1 listenport=8080
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

<b>Investigation:</b> Correlate portproxy entries with listening sockets, firewall rules, process telemetry and change records. A configured proxy alone does not prove malicious activity.

## 6. Saved Wi-Fi profiles and credential exposure

Windows can store wireless network profiles. On a system you own or are authorised to assess, an elevated terminal may display a saved profile's key material.

### List saved wireless profiles

```shell
netsh wlan show profiles
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

### Inspect a specific saved profile

```shell
netsh wlan show profile name="WiFiName"
netsh wlan show profile name="WiFiName" key=clear
```

<b>What does it do?</b> <b>Process:</b> The command queries WLAN AutoConfig for saved wireless profile metadata. A command that explicitly requests a key may reveal the stored pre-shared key if the current account is permitted to read it.

<b>Expected output:</b> SSID/profile name, authentication/cipher settings and (only when explicitly requested and authorised) key material.

<b>Next:</b> For a security audit, prefer reviewing profile names, authentication mode and enterprise configuration. If key exposure is confirmed, do not paste the key into notes; notify the owner and rotate it through the approved process.

<b>If no profile appears:</b> Check whether the host has WLAN capability, whether a profile is saved for another user and whether the current account has permission.

<b>Security note:</b> Treat the output as sensitive credentials. Do not run this against another person's device or collect passwords without explicit authorisation. Avoid copying the key into notes, screenshots or reports.

## 7. Active connections and possible C2 investigation

Command and Control (C2) is communication between a compromised system and infrastructure controlled by an operator. A process making an external connection is not automatically malicious. Investigate the process, destination, timing, user context and related telemetry.

### List established TCP connections

```powershell
Get-NetTCPConnection -State Established |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess |
    Sort-Object RemoteAddress
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

### Map connections to process names and paths

```powershell
Get-NetTCPConnection -State Established | ForEach-Object {
    $connection = $_
    $process = Get-Process -Id $connection.OwningProcess -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        Process     = if ($process) { $process.ProcessName } else { "Unknown" }
        PID         = $connection.OwningProcess
        RemoteIP    = $connection.RemoteAddress
        RemotePort  = $connection.RemotePort
        LocalPort   = $connection.LocalPort
        ProcessPath = if ($process) { $process.Path } else { $null }
    }
} | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

### Investigation checklist

When a connection looks unusual, check:

1. Is the process expected on this host?
2. Is the executable path legitimate and correctly signed?
3. Which user launched the process?
4. Is the remote IP or domain expected for the application?
5. Does the connection repeat at regular intervals?
6. Do DNS, firewall, proxy and endpoint logs support the same timeline?

A suspicious process name, destination port or IP address is only a lead. Validate it with additional evidence before classifying it as C2.

## 8. Practical lab — create, inspect and remove a firewall rule

<b>Objective:</b> Observe how a firewall rule appears in Windows and practise safe cleanup.

### Step 1 — create a test rule

```powershell
New-NetFirewallRule -DisplayName "Lab-Test-Inbound-8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow
```

<b>What does it do?</b> <b>Process:</b> The command adds or removes a rule in Windows Defender Firewall policy. Rule scope can include direction, action, protocol, local/remote ports, program/service, profile and remote addresses.

<b>Expected output:</b> Rule creation/deletion status; query the rule afterward to confirm the effective stored configuration. A rule's existence does not prove traffic is permitted—another block rule, profile, upstream firewall or routing condition may affect the result.

<b>Next:</b> Check the active firewall profile and rule filters, then test only the intended source/destination/port from an authorised host. Export or record the original policy before a lab change.

<b>If traffic still fails:</b> Check service state, listener binding, address family, route, profile, rule precedence and upstream controls. Do not disable all firewall profiles.

### Step 2 — inspect the rule

```powershell
Get-NetFirewallRule -DisplayName "Lab-Test-Inbound-8080" |
    Format-List DisplayName, Enabled, Direction, Action, Profile
```

<b>Detailed walkthrough</b>

1. The command reads the effective firewall profile/rule configuration; it does not prove that a remote port is reachable from every network location.
2. Review profile (Domain/Private/Public), direction (Inbound/Outbound), action (Allow/Block), enabled state, protocol, local/remote port, program/service and remote address scope.
3. <b>Expected output:</b> Rule names and policy fields. A broad allow rule may be narrowed by profile, address, interface or service conditions.
4. <b>Next:</b> For an open local listener, map port → PID/process → service, then match the applicable firewall rule. Test from an authorised remote vantage point if you need to confirm reachability.
5. <b>If a rule is missing:</b> Check effective policy, Group Policy/MDM management, profile state and whether another rule or upstream firewall changes the result. Do not disable the firewall as a shortcut.

### Step 3 — remove the test rule

```powershell
Remove-NetFirewallRule -DisplayName "Lab-Test-Inbound-8080"
Get-NetFirewallRule -DisplayName "Lab-Test-Inbound-8080" -ErrorAction SilentlyContinue
```

<b>What does it do?</b> <b>Process:</b> The command adds or removes a rule in Windows Defender Firewall policy. Rule scope can include direction, action, protocol, local/remote ports, program/service, profile and remote addresses.

<b>Expected output:</b> Rule creation/deletion status; query the rule afterward to confirm the effective stored configuration. A rule's existence does not prove traffic is permitted—another block rule, profile, upstream firewall or routing condition may affect the result.

<b>Next:</b> Check the active firewall profile and rule filters, then test only the intended source/destination/port from an authorised host. Export or record the original policy before a lab change.

<b>If traffic still fails:</b> Check service state, listener binding, address family, route, profile, rule precedence and upstream controls. Do not disable all firewall profiles.

## 9. Knowledge check

<b>Q1. Which command displays saved Wi-Fi profiles?</b>

<code>netsh wlan show profiles</code>

<b>Q2. What does DNS tunnelling mean?</b>

It is a technique that carries data inside DNS queries and responses. Detection requires analysing query patterns and correlating them with endpoint and network evidence.

<b>Q3. Which PowerShell cmdlet creates a Windows Firewall rule?</b>

<code>New-NetFirewallRule</code>

<b>Q4. Which command displays the IPv4 routing table?</b>

<code>route print -4</code>

<b>Q5. Does an established connection from PowerShell prove C2?</b>

No. It is an investigation lead. Confirm the process path, user, destination, timing and supporting telemetry.

## 10. Module summary

- Inspect firewall profiles and rules before making changes.
- Use <code>Get-NetFirewallRule</code> and its filter cmdlets to review policy.
- Use <code>nslookup</code>, <code>Resolve-DnsName</code> and DNS cache commands for troubleshooting.
- Treat long DNS names and TXT queries as indicators to investigate, not proof of tunnelling.
- Use <code>route print -4</code> to inspect IPv4 routing.
- Saved Wi-Fi keys are sensitive credentials; handle them only with authorisation.
- Map established connections to processes and correlate multiple sources before identifying C2.
- Remove test firewall rules and restore lab settings after each exercise.

<b>Next:</b> Module 08 — CMD Deep Dive.

</details>

<details>
<summary>MODULE 08 — CMD DEEP DIVE — ADVANCED</summary>

<b>Use cases:</b> Build repeatable batch workflows using variables, conditions, loops, pipes and redirection for basic security automation.

> <b>Level:</b> Intermediate \| <b>Track:</b> Red Team + Blue Team

---

## 💻 Advanced CMD Techniques

### Variables and Environment

```shell
REM Set variable
set MyVar=Hello
echo %MyVar%

REM System variables
echo %USERPROFILE%    REM C:\Users\username
echo %APPDATA%        REM C:\Users\username\AppData\Roaming
echo %TEMP%           REM Temp directory
echo %COMSPEC%        REM CMD path
echo %PATH%           REM System PATH

REM Environment dump (attacker technique)
set > C:\Temp\env_dump.txt
```

<b>What does it do?</b> <b>Process:</b> CMD parses commands in sequence. Variables are expanded with <code>%name%</code>; batch-file <code>for</code> variables use <code>%%A</code>, while an interactive prompt uses <code>%A</code>. <code>if</code> selects a branch, <code>for</code> repeats a block, pipes pass text to another command and redirection writes stdout/stderr to files.

<b>Expected output:</b> Printed status/results and any files created by redirection. In a batch file, quoting and delayed expansion can affect variable values inside loops.

<b>Next:</b> Run one command at a time, inspect <code>%ERRORLEVEL%</code>, then test the full script with harmless lab paths. Use <code>echo</code> to verify variable expansion before any destructive action.

<b>If behaviour differs:</b> Confirm whether it is an interactive CMD prompt or <code>.bat</code>/<code>.cmd</code> file, check quoting, escaping, current directory and delayed expansion.

### Redirection and Piping

```shell
REM Output to file
dir > output.txt        REM Overwrite
dir >> output.txt       REM Append
dir > all.txt 2>&1     REM Redirect stdout and stderr to the same file
dir 2>nul              REM Suppress errors

REM Piping
netstat -ano | findstr :4444
tasklist | findstr /I "malware"
dir /S /B *.exe | findstr "Temp"
```

<b>Detailed walkthrough</b>

1. <b><code>></code></b><b> and </b><b><code>>></code></b><b>:</b> <code>></code> creates/replaces the destination file; <code>>></code> appends to it. Be careful not to overwrite evidence or an existing report.
2. <b><code>2>&1</code></b><b>:</b> Redirects standard error (stream 2) to the same destination as standard output (stream 1), so both are captured.
3. <b><code>2>nul</code></b><b>:</b> Discards error messages. Use this only when suppression is intentional; during troubleshooting, keep errors visible.
4. <b><code>|</code></b><b>:</b> Sends the left command's text output to the right command. <code>findstr</code> filters matching lines; it does not understand structured process or network objects.
5. <b>Examples:</b> The filters search netstat output for port 4444, tasklist output for the word malware, and recursive executable paths for the word Temp. These are string matches, not malware verdicts.

<b>Expected output:</b> Matching lines or an empty result; redirected output is saved in the named file.

<b>Next:</b> Validate matches using PID, full path, signer, parent process and network context. Use <code>/I</code> when case-insensitive matching is required.

<b>If no output:</b> Check the exact string/port, command output format and current directory. Remove <code>2>nul</code> while troubleshooting so errors remain visible.

### Loops

```shell
REM Interactive CMD examples (use one percent sign)
for %i in (1 2 3 4 5) do echo %i
for %f in (C:\Logs\*.log) do echo %f
for /F "tokens=*" %i in ('net user') do echo %i
for /L %i in (1,1,10) do echo %i

REM In a .bat or .cmd file, double the percent sign:
REM for %%i in (1 2 3 4 5) do echo %%i
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

### Conditional Logic

```shell
REM IF statement
if exist C:\secret.txt echo "File found!"
if not exist C:\file.txt echo "Not found"

REM Compare values
if "%USERNAME%"=="Administrator" echo "Running as admin!"

REM Error level check
ping 8.8.8.8 -n 1 >nul
if %ERRORLEVEL%==0 echo "Network up" else echo "No network"
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## 💻 Batch Scripting for Security

<b>Comment syntax:</b> <code>REM</code> remains valid in modern CMD and <code>.bat</code>/<code>.cmd</code> files. It is not a PowerShell comment. Use <code>#</code> for PowerShell comments. Do not replace CMD <code>REM</code> comments with <code>#</code>.

### System Information Script

```javascript
@echo off
echo ===================================
echo    WINDOWS SYSTEM RECON SCRIPT
echo ===================================
echo.

echo [*] System Info:
systeminfo | findstr /C:"OS Name" /C:"OS Version" /C:"System Type"
echo.

echo [*] Network Adapters:
ipconfig /all | findstr /C:"IPv4" /C:"Default Gateway"
echo.

echo [*] Active Connections:
netstat -ano | findstr ESTABLISHED
echo.

echo [*] Logged In Users:
query user 2>nul
echo.

echo [*] Admin Group Members:
net localgroup Administrators
echo.

echo [*] Running Services:
sc query | findstr "SERVICE_NAME\|STATE"
echo.

echo [*] Startup Programs:
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run

echo.
echo [+] Recon complete. Output: %~n0_output.txt
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

### Blue Team Incident Response Script

```javascript
@echo off
set OUTPUT=C:\IR_%COMPUTERNAME%_%DATE:~-4%%DATE:~4,2%%DATE:~7,2%.txt

echo Incident Response Collection > %OUTPUT%
echo ========================= >> %OUTPUT%
echo Date: %DATE% Time: %TIME% >> %OUTPUT%
echo. >> %OUTPUT%

echo [USERS] >> %OUTPUT%
net user >> %OUTPUT%
net localgroup Administrators >> %OUTPUT%

echo [NETWORK] >> %OUTPUT%
netstat -ano >> %OUTPUT%
arp -a >> %OUTPUT%

echo [PROCESSES] >> %OUTPUT%
tasklist /SVC >> %OUTPUT%

echo [SERVICES] >> %OUTPUT%
sc query >> %OUTPUT%

echo [AUTORUNS - Run Keys] >> %OUTPUT%
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run >> %OUTPUT%
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run >> %OUTPUT%

echo Collection complete: %OUTPUT%
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## 🧪 Lab — Automation Script

Create a batch file called <code>security_check.bat</code> that:

1. Checks if firewall is enabled
2. Lists all users
3. Lists all listening ports
4. Lists startup programs
5. Exports to timestamped file

```javascript
@echo off
set TS=%DATE:~-4%%DATE:~4,2%%DATE:~7,2%_%TIME:~0,2%%TIME:~3,2%
set TS=%TS: =0%
set OUT=C:\SecurityCheck_%TS%.txt

echo Security Check Report - %DATE% %TIME% > %OUT%

echo. >> %OUT%
echo === FIREWALL STATUS === >> %OUT%
netsh advfirewall show allprofiles state >> %OUT%

echo. >> %OUT%
echo === USER ACCOUNTS === >> %OUT%
net user >> %OUT%

echo. >> %OUT%
echo === LISTENING PORTS === >> %OUT%
netstat -an | findstr LISTENING >> %OUT%

echo. >> %OUT%
echo === STARTUP PROGRAMS === >> %OUT%
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run >> %OUT% 2>&1
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run >> %OUT% 2>&1

echo Report saved to: %OUT%
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## ❓ Module 08 Quiz

<b>Q1:</b> How do you suppress error output in CMD?

> Redirect stderr to null: <code>command 2>nul</code>

<b>Q2:</b> What CMD command searches for a specific string in output?

> <code>findstr</code> — e.g., <code>netstat -ano | findstr :443</code>

---

## ✅ Module 08 Summary

- CMD scripting enables automation of security tasks at enterprise scale
- Loops and conditionals make batch scripts powerful for incident response
- Environment variables reveal system configuration — useful for both attackers and defenders
- Always redirect output to timestamped files for evidence preservation

> ➡️ <b>Next Module:</b> PowerShell Deep Dive

</details>

<details>
<summary>MODULE 09 — POWER SHELL DEEP DIVE</summary>

<b>Use cases:</b> Filter and transform objects, query system/security data, write reusable functions and handle errors in investigation scripts.

> <b>Level:</b> Intermediate–Advanced \| <b>Track:</b> Red Team + Blue Team

> 🔥 <b>PowerShell is the single most important tool for both attackers and defenders on Windows.</b>

---

## 💻 PowerShell Fundamentals

### Cmdlet Syntax

```powershell
Verb-Noun -Parameter Value

# Examples:
Get-Process -Name "chrome"
Stop-Service -Name "wuauserv"
New-Item -Path C:\Test -ItemType Directory
Remove-Item -Path C:\Test -Recurse -Force
```

<b>Detailed walkthrough</b>

1. <b><code>Get-Process</code></b><b>:</b> Queries the process list and returns process objects matching the name. It does not reveal every command-line argument by default.
2. <b><code>Stop-Service</code></b><b>:</b> Requests that the named service stop. Check dependencies and business impact first; stopping a Windows Update service can interrupt updates or maintenance.
3. <b><code>New-Item</code></b><b>:</b> Creates the <code>C:\Test</code> directory. If the path already exists, behaviour depends on the item type and parameters; check before creating.
4. <b><code>Remove-Item -Recurse -Force</code></b><b>:</b> Deletes the target and its contents without normal confirmation prompts. This is destructive; only use on a disposable test folder after verifying the exact path.

<b>Expected output:</b> Process/service objects or status, a created directory object, and usually no detailed output for a successful removal.

<b>Next:</b> Verify with <code>Get-Process</code>, <code>Get-Service</code>, <code>Test-Path</code> and <code>Get-ChildItem</code>. Use <code>-WhatIf</code> where supported before a destructive change.

<b>If access is denied:</b> Check the current identity and required rights; do not blindly elevate. If a service restarts, identify its recovery policy or dependent management agent.

### Pipelines

```powershell
# Chain commands with |
Get-Process | Where-Object {$_.CPU -gt 10} | Sort-Object CPU -Descending | Select -First 5

# Select properties
Get-Service | Select-Object Name, Status, StartType

# Measure
Get-ChildItem C:\Lab -File -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum

# Export
Get-Process | Export-Csv C:\processes.csv -NoTypeInformation
Get-Process | ConvertTo-Json -Depth 4 | Out-File C:\processes.json
```

<b>Detailed walkthrough</b>

1. <b>Process pipeline:</b> <code>Get-Process</code> returns process objects; <code>Where-Object</code> keeps processes with cumulative CPU time above 10 seconds; <code>Sort-Object</code> orders them by that cumulative time; <code>Select -First 5</code> displays five. CPU is not a live percentage.
2. <b>Service selection:</b> <code>Get-Service</code> returns service objects; <code>Select-Object</code> displays name, status and startup type.
3. <b>Measure:</b> Recursively enumerates files in <code>C:\Lab</code> and sums <code>Length</code>. Keep scans scoped; scanning all of <code>C:\</code> can be slow and produce many access errors.
4. <b>Export:</b> <code>Export-Csv</code> writes structured process rows. <code>ConvertTo-Json -Depth 4</code> serialises process objects to JSON; <code>Out-File</code> writes the JSON text.

<b>Expected output:</b> Five process rows, a service table, file count/total byte sum and two export files.

<b>Next:</b> Open the CSV/JSON and confirm the fields. Use <code>Import-Csv</code> to read the CSV back as objects.

<b>If no output/error:</b> Check the output path, disk space, filter condition and whether <code>C:\Lab</code> exists. An empty filter result may be valid.

---

## 🔐 Security-Focused PowerShell Cmdlets

```powershell
# Services
Get-Service
Get-Service | Where-Object {$_.Status -eq 'Running'}
Start-Service -Name "Bits"
Stop-Service -Name "Bits"

# Events (preferred modern method)
Get-WinEvent -LogName Security -MaxEvents 50
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}

# Invoke-Command (remote execution)
Invoke-Command -ComputerName Server01 -ScriptBlock {Get-Process}
Invoke-Command -ComputerName Server01 -ScriptBlock {netstat -ano}

# WMI (Windows Management Instrumentation)
Get-CimInstance Win32_Process
Get-CimInstance Win32_Service | Where-Object {$_.PathName -like '*Temp*'}
Get-CimInstance Win32_ComputerSystem
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## 💚 PowerShell Scripting

### Functions and Parameters

```powershell
function Get-SystemInfo {
    param(
        [string]$ComputerName = $env:COMPUTERNAME
    )

    $info = Get-CimInstance Win32_OperatingSystem -ComputerName $ComputerName

    [PSCustomObject]@{
        Computer = $info.CSName
        OS = $info.Caption
        Version = $info.Version
        Architecture = $info.OSArchitecture
        LastBoot = $info.LastBootUpTime
        UptimeDays = ((Get-Date) - $info.LastBootUpTime).Days
    }
}

Get-SystemInfo | Format-List
```

<b>Detailed walkthrough</b>

1. <b>Function definition:</b> <code>function Get-SystemInfo</code> creates a reusable command. Its optional <code>ComputerName</code> parameter defaults to the local computer name.
2. <b>CIM query:</b> <code>Get-CimInstance Win32_OperatingSystem</code> retrieves OS information from the selected computer. With a remote name, the remote CIM transport and permissions must be available.
3. <b>Custom object:</b> The script selects computer name, OS caption/version, architecture, last boot time and calculates uptime in whole days.
4. <b>Output:</b> <code>Format-List</code> displays the returned object vertically for readability.

<b>Expected output:</b> One record containing the selected host's OS/build context and boot/uptime details.

<b>Next:</b> Use the build/version to check patch applicability; compare remote and local identity context if querying another host.

<b>If no result/access denied:</b> Confirm the host resolves, CIM/WinRM connectivity is available for remote queries, the account has read permissions and the CIM class exists on that OS. Run locally first to separate script errors from remote transport issues.

### Error Handling

```powershell
try {
    $result = Get-Content -LiteralPath "C:\nonexistent.txt" -ErrorAction Stop
    Write-Host "File read: $result"
} catch {
    if ($_.CategoryInfo.Category -eq 'ObjectNotFound') {
        Write-Warning "File not found!"
    } else {
        Write-Error "Unexpected error: $_"
    }
} finally {
    Write-Host "Cleanup complete"
}
```

<b>Detailed walkthrough</b>

1. <b><code>try</code></b><b>:</b> Runs the file-read operation. <code>-ErrorAction Stop</code> promotes a non-terminating cmdlet error to a catchable error.
2. <b><code>-LiteralPath</code></b><b>:</b> Treats the supplied path literally instead of interpreting wildcard characters.
3. <b><code>catch</code></b><b>:</b> Checks the error category. <code>ObjectNotFound</code> is reported as a missing file; other errors are written as unexpected errors. This avoids relying on one .NET exception type for every provider error.
4. <b><code>finally</code></b><b>:</b> Runs whether the read succeeds or fails, so it is suitable for cleanup/status messages.

<b>Expected output:</b> With the example path absent, a warning that the file was not found, followed by <code>Cleanup complete</code>.

<b>Next:</b> Replace the test path with a known lab file and confirm the success branch. Keep the error details when troubleshooting.

<b>If the wrong catch branch runs:</b> Inspect <code>$_.Exception</code>, <code>$_.FullyQualifiedErrorId</code> and <code>$_.CategoryInfo</code>; providers can report different error categories.

---

## 🔥 Security: PowerShell Attack Techniques (Educational)

### Common Attack Patterns (Know to Defend)

```javascript
Attack Technique          | Indicator to Detect
────────────────────────────────────────────────────────────
Encoded commands          | -enc or -EncodedCommand
Download cradles          | DownloadString, WebClient
Execution policy bypass   | -ExecutionPolicy Bypass
Hidden window             | -WindowStyle Hidden
Fileless execution        | IEX, Invoke-Expression
Reflective loading        | [Reflection.Assembly]
```

<b>How to use this block:</b> Map each command-line pattern to a detection hypothesis, then validate it with process ancestry, user context, script content and network/file activity. Encoded commands and hidden windows have legitimate administrative uses; use parent process, destination and business context to reduce false positives.

### PowerShell Logging (Blue Team Defense)

```powershell
# Check if Script Block Logging is enabled
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'

# Enable Script Block Logging
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell' -Force
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -Force
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' `
  -Name 'EnableScriptBlockLogging' -Value 1

# Read PowerShell script block logs
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' -ErrorAction SilentlyContinue | Where-Object {$_.Id -eq 4104} |
  Where-Object {
    $_.Message -like '*DownloadString*' -or
    $_.Message -like '*Invoke-Expression*' -or
    $_.Message -like '*IEX*'
  } |
  Select TimeCreated, Message | Format-List
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🧪 Lab — System Monitoring Script

```powershell
# Periodic security-monitoring example
function Invoke-SecurityMonitor {
    param([int]$IntervalSeconds = 30)

    Write-Host "[*] Security Monitor Started - Press Ctrl+C to stop" -ForegroundColor Green

    while ($true) {
        $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        Write-Host "`n[$timestamp] Checking..." -ForegroundColor Cyan

        # Check for new high-CPU processes
        $highCPU = Get-Process | Where-Object {$_.CPU -gt 30} |
          Select Name, Id, CPU, Path
        if ($highCPU) {
            Write-Host "[!] High CPU Processes:" -ForegroundColor Yellow
            $highCPU | Format-Table
        }

        # Check for new listening ports
        $listening = Get-NetTCPConnection -State Listen |
          Select LocalPort, OwningProcess |
          Sort-Object LocalPort
        Write-Host "[+] Listening Ports: $($listening.Count)" -ForegroundColor Green

        # Check for suspicious processes
        $suspicious = Get-CimInstance Win32_Process |
          Where-Object {$_.ExecutablePath -like '*Temp*' -or $_.ExecutablePath -like '*AppData*'} |
          Select Name, ProcessId, ExecutablePath
        if ($suspicious) {
            Write-Host "[!!!] SUSPICIOUS PROCESSES FOUND:" -ForegroundColor Red
            $suspicious | Format-Table
        }

        Start-Sleep -Seconds $IntervalSeconds
    }
}

# Run it
Invoke-SecurityMonitor -IntervalSeconds 10
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## ❓ Module 09 Quiz

<b>Q1:</b> What PowerShell flag is a major red flag for malicious activity?

> <code>-EncodedCommand</code> (or <code>-enc</code>) allows running base64-encoded commands, commonly used to obfuscate malicious PowerShell.

<b>Q2:</b> How do you enable PowerShell Script Block Logging?

> Set registry value <code>EnableScriptBlockLogging = 1</code> at <code>HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging</code>

<b>Q3:</b> What PowerShell cmdlet executes commands on remote computers?

> <code>Invoke-Command -ComputerName RemotePC -ScriptBlock {commands}</code>

---

## ✅ Module 09 Summary

- PowerShell is the most powerful Windows administration and attack tool
- Script Block Logging (Event 4104) captures full script content for detection
- <code>-enc</code>, <code>-WindowStyle Hidden</code>, and <code>IEX</code> are major attack indicators
- <code>Invoke-Command</code> enables remote execution across the enterprise
- Always enable PowerShell logging in production environments

> ➡️ <b>Next Module:</b> Windows Logs & Monitoring

</details>

<details>
<summary>MODULE 10 — WINDOWS LOGS & MONITORING</summary>

<b>Use cases:</b> Query Windows event channels, identify authentication/process events and collect evidence for incident response.

> <b>Level:</b> Intermediate \| <b>Track:</b> Blue Team (Primary)

---

## 📺 Event Viewer Overview

```javascript
Key Log Locations:
├─ Windows Logs
│   ├─ Security     ← Authentication, access (SOC's #1 source)
│   ├─ System       ← OS events, crashes, service installs
│   ├─ Application  ← App crashes, errors
│   └─ Setup        ← Windows Update
└─ Applications and Services Logs
    ├─ Microsoft\Windows\PowerShell  ← PS attacks
    ├─ Microsoft\Windows\Sysmon      ← Advanced detection
    └─ Microsoft\Windows\TaskScheduler ← Scheduled tasks
```

<b>What does it do?</b> <b>How to use this map:</b> Start with the log source that matches the question: Security for authentication/account/process audit events, System for service/driver/OS events, Application for application events, and Applications and Services Logs for product-specific channels such as PowerShell, Sysmon and Task Scheduler. Then verify the provider, event ID, timestamp/time zone and audit/configuration prerequisites. Event Viewer is an evidence browser; the diagram itself is not a command.

---

## 💻 Log Query Commands

```shell
REM wevtutil
wevtutil qe Security /c:10 /f:text
wevtutil qe Security /q:"*[System[(EventID=4625)]]" /c:20 /f:text
wevtutil el    REM List all logs
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

```powershell
# Get-WinEvent (preferred method)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} | Select -First 10
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625,4672}
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
    StartTime=(Get-Date).AddHours(-1)
}

# Preferred modern event-query example
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 🔥 Key Security Event IDs

| Event ID | Event | Detection use |
| --- | --- | --- |
| 4624 | Successful logon | Review account, logon type and source |
| 4625 | Failed logon | Identify repeated failures and source |
| 4648 | Explicit credentials used | Investigate alternate credentials |
| 4672 | Special privileges assigned to a new logon | Review privileged logon context |
| 4688 | Process creation | Review parent and command line when configured |
| 4698 | Scheduled task created | Investigate task persistence |
| 4720 | User account created | Review account creation |
| 4726 | User account deleted | Review account deletion |
| 7045 | Service installed (System log) | Investigate new services |
| 1102 | Security audit log cleared | Preserve central copies and investigate |

<b>Logging prerequisites:</b> Event availability depends on audit policy, log permissions and system configuration. For example, 4688 requires process-creation auditing; 4663 requires object-access auditing and an applicable SACL. Event IDs are evidence sources, not conclusions.

---

## 🧪 Lab 1 — Brute Force Detection

```powershell
function Find-RDPFailureSuccessPattern {
    param([int]$Threshold = 5, [int]$MinutesBack = 60)
    $startTime = (Get-Date).AddMinutes(-$MinutesBack)
    $events = Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4624,4625; StartTime=$startTime } -ErrorAction SilentlyContinue

    # Read named EventData fields from XML (more reliable than matching rendered message text).
    $records = foreach ($event in $events) {
        [xml]$xml = $event.ToXml()
        $data = @{}
        foreach ($item in $xml.Event.EventData.Data) { $data[[string]$item.Name] = [string]$item.'#text' }
        [PSCustomObject]@{
            TimeCreated=$event.TimeCreated; Id=$event.Id
            Account=$data['TargetUserName']; Domain=$data['TargetDomainName']
            SourceIP=$data['IpAddress']; LogonType=$data['LogonType']
        }
    }
    $failures = $records | Where-Object { $_.Id -eq 4625 -and $_.LogonType -eq '10' }
    $successes = $records | Where-Object { $_.Id -eq 4624 -and $_.LogonType -eq '10' }
    if (-not $failures) { Write-Host 'No RDP failed-logon events found in this time window.' -ForegroundColor Yellow; return }
    foreach ($group in ($failures | Group-Object Account, SourceIP)) {
        $sample = $group.Group[0]
        $matching = $successes | Where-Object { $_.Account -eq $sample.Account -and $_.SourceIP -eq $sample.SourceIP }
        [PSCustomObject]@{
            Account=$sample.Account; Domain=$sample.Domain; SourceIP=$sample.SourceIP
            FailedAttempts=$group.Count; MatchingSuccesses=@($matching).Count
            ThresholdReached=($group.Count -ge $Threshold)
        }
    } | Format-Table -AutoSize
}
Find-RDPFailureSuccessPattern -Threshold 5 -MinutesBack 60
```

<b>Detailed walkthrough</b>

1. <b>Collect the time window:</b> The parameters set the failure threshold and look-back period. <code>Get-WinEvent</code> requests Security events 4624 (success) and 4625 (failure) in that period.
2. <b>Read structured fields:</b> <code>ToXml()</code> exposes named EventData fields. The loop extracts account, domain, source IP and logon type instead of relying on rendered-message text.
3. <b>Limit to RDP:</b> Logon Type 10 represents RemoteInteractive logons. The script separates failed and successful RDP logons.
4. <b>Group failures:</b> Failures are grouped by account and source IP; the script checks for a success from that same account/source pair.
5. <b>Interpret output:</b> Each row shows account, source IP, failure count, matching successes and whether the threshold was reached. This is a triage lead, not a final brute-force verdict.

<b>If no result:</b> Check Security log permissions, retention, Audit Logon policy, time range and whether the session was actually RDP. Some events may not contain a usable source IP; inspect raw event XML and correlate TerminalServices logs.

<b>Next:</b> Investigate source reputation/asset ownership, account sensitivity, MFA/NLA and subsequent privileged activity. Correlate a successful logon's Logon ID with later host activity. Do not automatically block an address based only on this script.

---

## 🧪 Lab 2 — Incident Response Log Collection

```powershell
# Full IR log collection
$outputDir = "C:\IR_$(Get-Date -Format 'yyyyMMdd_HHmmss')"
New-Item -ItemType Directory -Path $outputDir -Force | Out-Null

# Failed logins (last 24h)
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4625
    StartTime=(Get-Date).AddDays(-1)
} | Select TimeCreated, Id, Message |
Export-Csv "$outputDir\failed_logins.csv" -NoTypeInformation

# Successful logins
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4624
    StartTime=(Get-Date).AddDays(-1)
} | Select TimeCreated, Id, Message |
Export-Csv "$outputDir\successful_logins.csv" -NoTypeInformation

# Process creation
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4688
    StartTime=(Get-Date).AddDays(-1)
} | Select TimeCreated, Id, Message |
Export-Csv "$outputDir\process_creation.csv" -NoTypeInformation

Write-Host "IR collection saved to: $outputDir" -ForegroundColor Green
```

<b>Detailed walkthrough</b>

1. <b>Output folder:</b> Creates a timestamped folder so each collection run has a separate destination. <code>Out-Null</code> hides the directory object from the console; it does not suppress errors.
2. <b>4625:</b> Collects failed logons from the previous 24 hours and exports time, ID and rendered event message.
3. <b>4624:</b> Collects successful logons for the same window. Correlate account, logon type and source address with failures.
4. <b>4688:</b> Collects process-creation events. Command-line details appear only if the relevant audit policy and command-line inclusion setting were enabled when the event was generated.
5. <b>Export-Csv:</b> Saves structured rows in three separate files; it does not include every EventData field unless those fields are selected.

<b>Expected output:</b> <code>failed_logins.csv</code>, <code>successful_logins.csv</code> and <code>process_creation.csv</code> under the timestamped folder.

<b>Next:</b> Review raw event XML for fields not included in the CSV, then correlate account, host, logon type, process and source address.

<b>If empty/error:</b> Check Security log permissions, audit policy, retention, time range and output-folder ACL. Empty results do not prove the activity did not occur.

---

## ❓ Module 10 Quiz

<b>Q1:</b> What Event ID indicates an audit log was cleared?

> Event ID 1102. This is a critical indicator — attackers clear logs to remove evidence.

<b>Q2:</b> Write a PowerShell command to find all failed logins in the last hour.

> <code>Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)}</code>

---

## ✅ Module 10 Summary

- The Security log is one of the core SOC data sources; correlate it with System, application, PowerShell, Sysmon and EDR telemetry.
- 4624/4625 = successful/failed logons; 4688 = process creation when audited; 1102 = Security log cleared.
- <code>Get-WinEvent</code> with <code>-FilterHashtable</code> is an efficient way to query selected event records.
- Export only the fields needed for analysis and protect the resulting evidence.
- Event 1102 is a high-priority investigation signal; verify whether clearing was authorised and correlate with policy-change and administrator activity. Severity depends on context.

> ➡️ <b>Next Module:</b> Windows Internals for Security

</details>

<details>
<summary>MODULE 11 — WINDOWS INTERNALS DEEP DIVE — DLLS, TOKENS & HANDLES</summary>

<b>Use cases:</b> Understand DLL loading, token contents, integrity levels, handles and process-inspection tooling.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team + Blue Team \| <b>Course:</b> Windows Cybersecurity

---

## 🎯 What You Will Learn

- DLL architecture and how injection/hijacking works
- Security tokens and integrity levels in depth
- Handles and what they reveal during analysis
- Process memory layout
- Sysinternals toolkit mastery

---

## 💾 DLL Architecture

```javascript
DLL (Dynamic Link Library) = Shared Code Library

without DLLs:                    with DLLs:
┌────────────────────┐     ┌────────────────────┐
│ App 1: print code  │     │ App 1 (tiny)         │
│ App 2: print code  │     │ App 2 (tiny)         │  both use:
│ App 3: print code  │     │ App 3 (tiny)         │  ┌──────────────┐
└────────────────────┘     └────────────────────┘  │ print.dll    │
                                                     └──────────────┘
DLL Benefits: shared memory, smaller apps, easy patching
```

<b>How to read the diagram:</b> An executable imports or dynamically loads DLLs to use shared code. The loader maps the library into the process address space and resolves exported functions. Identify the process, DLL path, signer/hash and actual load source; DLL name alone does not prove a hijack.

### Key System DLLs

| DLL | Purpose | Attack Relevance |
| --- | --- | --- |
| <code>ntdll.dll</code> | Native API, syscall interface | All attacks go through this |
| <code>kernel32.dll</code> | Core Windows API | Process, memory, file ops |
| <code>advapi32.dll</code> | Security, registry, services | Privilege and token ops |
| <code>ws2_32.dll</code> | Winsock (networking) | C2 communications |
| <code>wininet.dll</code> | Internet access | Download cradles |
| <code>msvcrt.dll</code> | C runtime library | Many programs depend on this |

### DLL Attack Techniques

```javascript
1. DLL INJECTION
   Attacker forces legitimate process to load their DLL
   Tools: CreateRemoteThread + LoadLibrary
   Detect: Sysmon Event 7 (ImageLoad), if configured; review image path and signature fields. Event 7 records image loads and is not an unsigned-DLL alert by itself. It is disabled by default in Sysmon and can generate high event volume.

2. DLL HIJACKING
   Process searches for DLL in wrong order → attacker plants theirs
   DLL search order depends on the application, Windows version, SafeDllSearchMode, KnownDLLs, package context and API-set handling. The application directory and configured search locations may be relevant; verify the actual load path with Process Monitor.
   Detect: Unexpected DLL path, publisher, signature or hash for that application. Many legitimate DLLs load outside System32; validate the application context.

3. DLL SIDE-LOADING
   Legitimate app loads a DLL by name → attacker replaces it
   Example: Rename malware to 'version.dll' next to a legitimate app
   Detect: Hash verification of DLLs

4. REFLECTIVE DLL LOADING
   DLL loaded from memory, never touches disk
   Very hard to detect without memory forensics
   Detect: Sysmon Event 7 with no FileName path
```

<b>How to read the diagram:</b> Distinguish injection (code runs in another process), search-order hijacking (loader resolves an unintended path), side-loading (trusted application loads an adjacent/untrusted DLL) and reflective loading (loading from memory). Detection requires process, module, path, signature and memory context—not one event ID alone.

```powershell
# List all DLLs loaded by a specific process
$proc = Get-Process -Name 'notepad' -EA SilentlyContinue
if ($proc) {
    $proc.Modules | Select-Object ModuleName, FileName, FileVersion |
    Format-Table -AutoSize
}

# Find unsigned DLLs in a process
Get-Process | ForEach-Object {
    $p = $_
    $_.Modules | ForEach-Object {
        $sig = Get-AuthenticodeSignature $_.FileName -EA SilentlyContinue
        if ($sig -and $sig.Status -ne 'Valid' -and $_.FileName -like '*.dll') {
            [PSCustomObject]@{
                Process    = $p.Name
                PID        = $p.Id
                DLL        = $_.FileName
                Signed     = $sig.Status
                Suspicious = $_.FileName -like '*Temp*' -or $_.FileName -like '*AppData*'
            }
        }
    }
} | Where-Object { $_.Suspicious } | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## 🔑 Security Tokens Deep Dive

### Token Contents

```javascript
Security Token
├─ User SID:          S-1-5-21-...-1001    (who you are)
├─ Group SIDs:        Administrators, Users, etc.
├─ Privileges:        SeDebugPrivilege, SeImpersonatePrivilege
├─ Integrity Level:   System > High > Medium > Low > Untrusted
├─ Session ID:        Which logon session
└─ Type:              Primary (process) or Impersonation (thread)
```

<b>How to read the diagram:</b> A Windows access token carries user SID, group SIDs, privileges, integrity level, logon/session information and restrictions. Access checks evaluate this context against the target object's security descriptor. Compare the actual process token, not only the account's group list.

### Integrity Levels in Practice

```javascript
System      → System-integrity processes (not the kernel itself)
High        → Elevated administrative processes
Medium      → Standard user processes
Low         → Low-integrity sandboxed processes
Untrusted   → Highly restricted processes

Mandatory Integrity Control (MIC) primarily enforces "no write up": a lower-integrity process is restricted from writing to higher-integrity objects. Discretionary ACLs, privileges and protected-process rules also affect access.
```

<b>How to read the diagram:</b> Low/Medium/High/System integrity labels help enforce mandatory integrity control. A lower-integrity process is generally prevented from writing to a higher-integrity object unless policy permits it. Integrity is not Administrator membership; inspect both token groups and integrity label.

### Inspect process ownership and command lines

```powershell
# Check current token privileges
whoami /priv | Format-Table

# Inventory process ownership and command lines (this does not read integrity levels)
Get-CimInstance Win32_Process | ForEach-Object {
    $proc = Get-Process -Id $_.ProcessId -EA SilentlyContinue
    if ($proc) {
        [PSCustomObject]@{
            Name      = $_.Name
            PID       = $_.ProcessId
            Owner     = "$($_.GetOwner().Domain)\$($_.GetOwner().User)"
            CmdLine   = ($_.CommandLine -replace '\s+', ' ')
        }
    }
} | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

---

## 🔍 Handles

A <b>handle</b> is a reference to an open resource (file, registry key, process, event). Every process has handles to the resources it's currently using.

```shell
REM Sysinternals handle.exe
handle.exe -p notepad.exe          REM All handles held by notepad
handle.exe C:\secret.txt           REM Who has this file open?
handle.exe -a -p [PID]             REM All handles for a PID
```

<b>How to use this block:</b> A handle is a process-specific reference to an object such as a file, registry key, process, thread, token or event. Identify the owning process, object type/name, requested access and whether the process has a legitimate reason to access it. A handle count alone is not suspicious.

### Security Use Case

> If malware has a handle to <code>lsass.exe</code>, it can read LSASS memory for credential dumping. Sysmon Event 10 captures exactly this — which process opened a handle to which other process.

---

## 🛠️ Sysinternals Master Guide

### Process Explorer

```javascript
Key Features:
✔ Shows full process tree with parent-child visualization
✔ Color coding: purple = packed (suspicious), red = deleted executable
✔ Right-click → Check VirusTotal (instant malware check!)
✔ Shows all DLLs and handles for each process
✔ Lower pane: DLLs tab (what libraries are loaded)
```

<b>How to use the tool view:</b> Process Explorer provides a process tree, owner, image path, command line, signature and loaded DLL/handle views. Start with parent-child relationship, verify path/publisher, then inspect token/integrity and network/handle context. It is an investigative aid, not a verdict.

### Procmon (Process Monitor)

```javascript
Captures in real-time:
✔ File system operations (read, write, create, delete)
✔ Registry operations (query, set, delete)
✔ Network operations (TCP, UDP connections)
✔ Process/Thread creation

Power Filter Examples:
  Process Name: malware.exe        → See everything malware does
  Operation: RegSetValue            → All registry writes
  Path contains: \Temp              → Activity in Temp folders
  Result: ACCESS DENIED             → Permission errors
```

<b>How to use the tool view:</b> Process Monitor records file-system, Registry, process/thread and related operations. Filter by process/PID and operation, then inspect Result and Path to see what succeeded or failed. Capture a short, focused trace; broad captures create noise and may contain sensitive paths/data.

### Autoruns

```javascript
Checks these locations automatically:
✔ Run/RunOnce keys (HKCU + HKLM)
✔ Startup folders
✔ Services
✔ Scheduled Tasks
✔ Drivers
✔ Browser extensions
✔ WMI subscriptions

Color coding:
  Yellow  = File not found (broken persistence)
  Red     = Not verified by VirusTotal
  Pink    = Unsigned entry (suspicious!)
```

<b>How to use this block:</b> Autoruns inventories Windows auto-start extension points (logon entries, services, tasks, drivers and more). Review entry location, publisher/signature, image path, command line, user context and file ACL. Verify remaining entries rather than assuming they are malicious.

---

## 🧪 Labs

### Lab 1: DLL Analysis

```powershell
# Open notepad, then analyze its DLLs
Start-Process notepad
Start-Sleep 2
$notepad = Get-Process notepad
$notepad.Modules | Select-Object ModuleName, FileName |
    Sort-Object ModuleName | Format-Table
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

### Lab 2: Suspicious Process Analysis

```powershell
# Full process security analysis
Get-CimInstance Win32_Process | ForEach-Object {
    $owner = $_.GetOwner()
    [PSCustomObject]@{
        PID        = $_.ProcessId
        PPID       = $_.ParentProcessId
        Name       = $_.Name
        Owner      = "$($owner.Domain)\$($owner.User)"
        Path       = $_.ExecutablePath
        Suspicious = ($_.ExecutablePath -like '*Temp*') -or
                     ($_.ExecutablePath -like '*AppData*') -or
                     ($_.Name -like 'svchost*' -and $_.ExecutablePath -notlike '*System32*')
    }
} | Where-Object { $_.Suspicious } | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## ❓ Module 11 Quiz

<b>Q1: What is the DLL search order and why does it matter for security?</b>

> Windows searches for DLLs in this order: (1) Application directory, (2) System32, (3) Windows directory, (4) Current directory, (5) PATH entries. If an attacker places a malicious DLL with the right name in the application directory, Windows loads it before the legitimate System32 version — this is DLL hijacking.

<b>Q2: What does SeImpersonatePrivilege allow and why is it dangerous?</b>

> SeImpersonatePrivilege allows a process to impersonate another user's security token. Services running as LOCAL SERVICE or NETWORK SERVICE typically have it. Attackers (especially through web shell access) exploit it using Potato-family attacks to steal the SYSTEM token and escalate to SYSTEM privileges.

<b>Q3: What Sysinternals tool should you use to check all auto-start locations for persistence?</b>

> Autoruns — it comprehensively checks Registry Run keys, Startup folders, Services, Scheduled Tasks, Drivers, WMI subscriptions, and more. It highlights unsigned entries and can verify against VirusTotal.

---

## ✅ Module Summary

- DLLs are shared code libraries loaded into process memory at runtime
- DLL hijacking exploits search order; DLL injection forces malicious DLL into legitimate process
- Security tokens contain identity, groups, and privileges — token theft enables privilege escalation
- Handles are references to open resources; LSASS handle access = credential dump attempt
- Sysinternals (Process Explorer + Procmon + Autoruns) = essential SOC toolkit

> ➡️ <b>Next Module:</b> Persistence Techniques

</details>

<details>
<summary>MODULE 12 — PERSISTENCE TECHNIQUES</summary>

<b>Use cases:</b> Inventory and detect common auto-start mechanisms such as Run keys, startup folders, scheduled tasks and services; any creation example is lab-only.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team (awareness) + Blue Team (detection)

> ⚠️ <b>Lab environments only. For educational awareness and detection purposes.</b>

---

## 📍 What Is Persistence?

Persistence ensures an attacker maintains access even after system reboots, password changes, or basic cleanup attempts.

---

## 📂 Persistence Techniques Overview

| Technique | Requires Admin | Detection Difficulty | Event ID |
| --- | --- | --- | --- |
| Registry Run Keys | No (HKCU) | Low | Sysmon 13 |
| Startup Folder | No | Low | Sysmon 11 |
| Scheduled Tasks | Yes | Medium | 4698 |
| Windows Services | Yes | Medium | 7045 |
| WMI Subscriptions | Yes | High | Sysmon 19-21 |
| DLL Hijacking | Sometimes | High | Sysmon 7 |

---

## 📁 Startup Folder

```shell
REM Lab only: create a harmless startup marker script for the current user.
echo @echo off > "%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\lab-marker.bat"
echo echo Lab startup marker >> "%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\lab-marker.bat"

REM Optional all-users startup location (requires appropriate permissions).
REM Create only in a disposable VM and remove it immediately after testing.
```

<b>How to use this block:</b> Startup folders contain files/shortcuts launched at user logon. Distinguish the current user's folder from the all-users folder. Resolve each shortcut target, inspect target path/signature and check who can write to the folder or target. Correlate with logon and process-creation events.

```powershell
# Blue Team: Check startup folders
$startupPaths = @(
    "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup",
    "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup"
)

foreach ($path in $startupPaths) {
    Write-Host "Checking: $path" -ForegroundColor Yellow
    Get-ChildItem $path -Force -ErrorAction SilentlyContinue |
        Select Name, LastWriteTime, @{N='Size';E={$_.Length}} | Format-Table
}
```

<b>Detailed walkthrough</b>

1. <b>Path array:</b> The first path is the current user's Startup folder; the second is the all-users Startup folder.
2. <b><code>foreach</code></b><b>:</b> Visits each path in turn and prints which folder is being checked.
3. <b><code>Get-ChildItem -Force</code></b><b>:</b> Lists files and hidden/system entries. <code>SilentlyContinue</code> suppresses access/path errors, so an empty display may mean either no entries or an error was hidden.
4. <b><code>Select-Object</code></b><b>:</b> Shows the name, last-write time and size. Shortcuts may have a small file size; inspect the shortcut target separately.

<b>Expected output:</b> One table per folder with startup items and metadata.

<b>Next:</b> Resolve each <code>.lnk</code> target, inspect target path/signature/hash and check who can modify the folder or target. Correlate with logon and process-creation events.

<b>If no output:</b> Check that the profile/path exists and rerun without <code>-ErrorAction SilentlyContinue</code> to reveal access errors. A clean folder does not rule out other persistence mechanisms.

---

## 🗓️ Scheduled Tasks

```shell
REM Create scheduled task (Lab only)
schtasks /create /tn "WindowsSystemUpdate" /tr "C:\Temp\payload.bat" /sc onlogon /ru SYSTEM

REM List all scheduled tasks
schtasks /query /fo LIST /v
schtasks /query /fo CSV > C:\tasks.csv

REM Delete task
schtasks /delete /tn "WindowsSystemUpdate" /f
```

<b>Detailed walkthrough</b>

- <b>Create/register:</b> Task Scheduler stores a task definition containing trigger, action, principal and run level. A task may run at logon, startup, a schedule or an event trigger.
- <b>Inspect:</b> Enumeration reads the task's action, arguments, trigger, author and run-as identity. A task name alone does not show whether it is suspicious.
- <b>Expected output:</b> Task path/name, state, trigger, action executable/arguments and principal.
- <b>Next:</b> Verify the binary/script exists, inspect its signature and ACL, check who can modify the task and correlate task creation/update events (for example, Security 4698 when auditing is enabled).
- <b>If missing/no output:</b> Check task path, hidden tasks, permissions and whether the task is registered on this host. Remove only a lab task you created and record cleanup.

```powershell
# Blue Team: Scheduled task audit
Get-ScheduledTask | Where-Object {$_.State -ne 'Disabled'} | ForEach-Object {
    $task = $_
    $action = $task.Actions | Select -First 1
    [PSCustomObject]@{
        TaskName = $task.TaskName
        TaskPath = $task.TaskPath
        State = $task.State
        Execute = $action.Execute
        Arguments = $action.Arguments
        UserId = ($task.Principal).UserId
    }
} | Where-Object {
    $_.Execute -like "*Temp*" -or
    $_.Execute -like "*AppData*" -or
    $_.Execute -like "*Downloads*"
} | Format-Table -AutoSize
```

<b>Process:</b> <code>Get-ScheduledTask</code> returns registered tasks. The pipeline excludes disabled tasks, captures each task's first action and selected principal/state fields, then filters for executable paths containing <code>Temp</code>, <code>AppData</code> or <code>Downloads</code>.

<b>Expected output:</b> Tasks whose first action path matches those strings. It does not inspect every action, task ACL or every possible persistence location.

<b>Next:</b> Review all actions/arguments, triggers, principal/run level, task permissions and target-file/parent-folder ACL. Verify publisher/hash and correlate task creation/update events.

<b>If no output:</b> It may mean no paths matched the narrow filter, not that no suspicious tasks exist. Enumerate all tasks and inspect their full action lists; check module/permissions.

---

## ⚙️ Windows Services Persistence

```shell
REM Create malicious service (Lab only)
sc create FakeService binPath= "C:\Temp\payload.exe" start= auto
sc description FakeService "Windows System Update Helper"
sc start FakeService

REM Detect: List non-Microsoft services
sc query | findstr "SERVICE_NAME" 
powershell -NoProfile -Command "Get-CimInstance Win32_Service | Select-Object Name,PathName,StartMode,State | Format-Table -AutoSize"
```

<b>Detailed walkthrough</b>

- <b>Query:</b> Reads the Service Control Manager database for service name, state, start mode, executable path and run-as identity.
- <b>State change:</b> Start/stop sends a control request to the service; create/delete/configuration commands alter the host and usually require administrative rights.
- <b>Expected output:</b> Service state/configuration or a success/error status. A service can host multiple processes or share a process with other services.
- <b>Next:</b> Map service name → PID → executable path → service account → service DACL → binary and parent-directory ACLs → dependencies and logs.
- <b>If not found/access denied:</b> Check exact service name (not display name), permissions and whether the service is installed. Do not treat the inability to query as proof of a weak service.

```powershell
# Detect non-standard services
Get-CimInstance Win32_Service | Where-Object {
    $_.PathName -ne $null -and
    $_.PathName -notlike "*\Windows\*" -and
    $_.PathName -notlike "*\Program Files\*"
} | Select Name, PathName, StartMode, State | Format-Table -AutoSize
```

<b>What does it do?</b> <b>Process:</b> Windows queries the Service Control Manager for installed service records and selected configuration fields.

<b>Expected output:</b> Service name/display name, state, start mode, binary path and service account. Shared-process services can have the same PID; not every service has a separate executable.

<b>Next:</b> For an unusual service, verify publisher/version, map service to PID, inspect service DACL, binary/parent-folder ACL, dependencies and recent installation/state-change events.

<b>If a service is missing:</b> Confirm the exact service name and host; the service may be disabled, removed or not installed on that Windows edition.

---

## 🧪 Lab — Complete Persistence Detector

```powershell
function Find-AllPersistence {
    Write-Host "=== PERSISTENCE HUNTER ==" -ForegroundColor Red
    Write-Host "Checking all common persistence locations..." -ForegroundColor Yellow

    # 1. Registry Run Keys
    Write-Host "`n[1] Registry Run Keys:" -ForegroundColor Cyan
    @(
        "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
    ) | ForEach-Object {
        try {
            $vals = Get-ItemProperty $_ -ErrorAction Stop
            $vals.PSObject.Properties | Where-Object {$_.Name -notlike "PS*"} |
              Select @{N='Key';E={$_}},@{N='Name';E={$_.Name}},@{N='Value';E={$_.Value}} |
              Format-Table
        } catch {}
    }

    # 2. Startup Folders
    Write-Host "[2] Startup Folders:" -ForegroundColor Cyan
    Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup" -Force -EA SilentlyContinue
    Get-ChildItem "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup" -Force -EA SilentlyContinue

    # 3. Scheduled Tasks
    Write-Host "[3] Suspicious Scheduled Tasks:" -ForegroundColor Cyan
    Get-ScheduledTask | Where-Object {$_.State -ne 'Disabled'} | ForEach-Object {
        $a = $_.Actions | Select -First 1
        if ($a.Execute -like "*Temp*" -or $a.Execute -like "*AppData*" -or $a.Execute -like "*Public*") {
            Write-Host "  SUSPICIOUS TASK: $($_.TaskName) -> $($a.Execute)" -ForegroundColor Red
        }
    }

    # 4. Services
    Write-Host "[4] Non-Standard Services:" -ForegroundColor Cyan
    Get-CimInstance Win32_Service | Where-Object {
        $_.PathName -and
        $_.PathName -notlike "*Windows*" -and
        $_.PathName -notlike "*Program Files*"
    } | Select Name, PathName, State | Format-Table
}

Find-AllPersistence
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## ❓ Module 12 Quiz

<b>Q1:</b> Which persistence mechanism requires no admin rights?

> Registry Run key at HKCU and Startup folder in the user's AppData profile both require no admin privileges.

<b>Q2:</b> What Event ID is generated when a new scheduled task is created?

> Event ID 4698 (A scheduled task was created).

---

## ✅ Module 12 Summary

- Persistence ensures continued access after reboots and basic remediation
- Registry Run keys and Startup folder require no admin — easy for low-privilege malware
- Scheduled tasks and services require admin but are harder to detect
- WMI persistence is the stealthiest — no files on disk
- The persistence hunter script covers all major locations in one sweep

> ➡️ <b>Next Module:</b> Privilege Escalation

</details>

<details>
<summary>MODULE 13 — WINDOWS PRIVILEGE ESCALATION</summary>

<b>Use cases:</b> Assess privilege boundaries and misconfigurations, validate candidate escalation paths and understand defensive hardening.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team (awareness) + Blue Team (hardening & detection)

> ⚠️ <b>Lab environments ONLY. Educational purposes for defense.</b>

---

## 🎯 What Is Privilege Escalation?

Privilege escalation is gaining higher-level access than originally granted — typically moving from standard user to Administrator or SYSTEM.

### Real-World Analogy

> You enter a building as a visitor (standard user). You find an unlocked admin office door (misconfiguration), put on an admin uniform (privilege escalation), and now have full building access (SYSTEM).

---

## 📊 Common PrivEsc Techniques

| Technique | Description | Detection |
| --- | --- | --- |
| Weak service permissions | Modify service binary | Event 7045, Sysmon 1 |
| Unquoted service paths | Inject executable in path | Event 7045 |
| AlwaysInstallElevated | MSI runs as SYSTEM | Registry check |
| Token impersonation | Steal SYSTEM token | Sysmon 10 |
| DLL hijacking | Elevated process loads your DLL | Sysmon 7 |
| Kernel exploits | CVEs for kernel elevation | Sysmon 1 |

---

## 🔍 Detection & Enumeration

```shell
REM Check current privileges
whoami /priv
whoami /all

REM Check for AlwaysInstallElevated vulnerability
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
REM If both = 1, VULNERABLE!

REM Unquoted service paths check
powershell -NoProfile -Command "Get-CimInstance Win32_Service | Select-Object Name,DisplayName,PathName,StartMode |"
findstr /i /v "C:\Windows\\" | findstr /i /v "\""
REM Any result without quotes around path = potential vulnerability

REM Check service permissions
sc sdshow ServiceName
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

```powershell
# Privilege escalation checks
function Invoke-PrivEscCheck {
    Write-Host "=== Privilege Escalation Checks ==" -ForegroundColor Red

    # Current privileges
    Write-Host "`n[1] Current User: $(whoami)" -ForegroundColor Yellow
    whoami /priv

    # AlwaysInstallElevated
    Write-Host "`n[2] AlwaysInstallElevated Check:" -ForegroundColor Yellow
    $hkcu = (Get-ItemProperty "HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer" `
      -Name AlwaysInstallElevated -ErrorAction SilentlyContinue).AlwaysInstallElevated
    $hklm = (Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer" `
      -Name AlwaysInstallElevated -ErrorAction SilentlyContinue).AlwaysInstallElevated

    if ($hkcu -eq 1 -and $hklm -eq 1) {
        Write-Host "  VULNERABLE: AlwaysInstallElevated is enabled!" -ForegroundColor Red
    } else {
        Write-Host "  Safe: AlwaysInstallElevated not enabled" -ForegroundColor Green
    }

    # Unquoted service paths
    Write-Host "`n[3] Unquoted Service Paths:" -ForegroundColor Yellow
    Get-CimInstance Win32_Service | Where-Object {
        $_.PathName -and
        $_.PathName -notlike '"*' -and
        $_.PathName -like '* *' -and
        $_.PathName -notlike '*\\Windows\\*'
    } | Select Name, PathName | Format-Table

    # Writable service directories
    Write-Host "`n[4] Auto-start services with non-Windows paths:" -ForegroundColor Yellow
    Get-CimInstance Win32_Service | Where-Object {
        $_.StartMode -eq 'Auto' -and
        $_.PathName -notlike '*\Windows\*'
    } | Select Name, PathName, State | Format-Table
}

Invoke-PrivEscCheck
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## 🛡️ Hardening Against PrivEsc

```powershell
# Disable AlwaysInstallElevated in both policy hives.
# Run in an elevated PowerShell session. Create policy keys if absent.
$paths = @(
    "HKCU:\SOFTWARE\Policies\Microsoft\Windows\Installer",
    "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer"
)
foreach ($path in $paths) {
    New-Item -Path $path -Force | Out-Null
    New-ItemProperty -Path $path -Name AlwaysInstallElevated -PropertyType DWord -Value 0 -Force | Out-Null
}

# UAC: enable the policy and prompt for consent on the secure desktop.
$uacPath = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
New-ItemProperty -Path $uacPath -Name EnableLUA -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty -Path $uacPath -Name ConsentPromptBehaviorAdmin -PropertyType DWord -Value 2 -Force | Out-Null
New-ItemProperty -Path $uacPath -Name PromptOnSecureDesktop -PropertyType DWord -Value 1 -Force | Out-Null

# Credential Guard status check (this does NOT enable Credential Guard).
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard |
    Select-Object -ExpandProperty SecurityServicesRunning
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## Automated enumeration tools — supporting reference

- <b>WinPEAS:</b> Collects Windows configuration and privilege-escalation leads, including service, registry and permission checks.
- <b>Seatbelt:</b> Collects focused Windows host and security configuration information.
- Use the matching build in an authorised lab. Review output, then confirm each lead with native commands and inspect the actual account, ACL, service path and prerequisites. Tool output alone is not proof of exploitability.

## ❓ Module 13 Quiz

<b>Q1:</b> What is the AlwaysInstallElevated vulnerability?

> When both HKCU and HKLM <code>AlwaysInstallElevated</code> registry values are set to 1, any user can install MSI packages with SYSTEM privileges, allowing privilege escalation without admin rights.

<b>Q2:</b> What is an unquoted service path vulnerability?

> When a Windows service path contains spaces and isn't enclosed in quotes, Windows searches each space-separated component as a potential executable. An attacker can place a malicious executable at a searched location to execute with the service's privileges.

---

## ✅ Module 13 Summary

- Privilege escalation moves an attacker from standard user to admin/SYSTEM
- Most PrivEsc stems from misconfiguration, not exploits
- AlwaysInstallElevated and unquoted service paths are common misconfigs
- <code>whoami /priv</code> reveals dangerous privileges like SeImpersonatePrivilege
- Harden by fixing misconfigs, enabling UAC, and deploying Credential Guard

> ➡️ <b>Next Module:</b> Windows for Pentesting (Red Team)

</details>

<details>
<summary>MODULE 14 — WINDOWS FOR PEN-TESTING — POST-ACCESS</summary>

<b>Use cases:</b> Follow an authorised post-access workflow to enumerate the host, identity, network and configuration without assuming that discovery proves exploitability.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team (educational, authorized testing only)

> ⚠️ <b>CRITICAL: Only perform these techniques in authorized lab environments with explicit written permission. Unauthorized use is illegal.</b>

---

## 🎯 Post-Exploitation Enumeration

After gaining initial access, attackers enumerate the environment to understand what they've compromised.

### System Reconnaissance

```shell
REM System information
systeminfo
systeminfo | findstr /C:"OS" /C:"Hotfix"

REM Who am I?
whoami
whoami /all
net user %USERNAME%

REM What domain am I in?
net config workstation
nltest /domain_trusts

REM Computer name and info
hostname
set COMPUTERNAME

REM What can I see on the network?
net view
net view /domain
arp -a
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

```powershell
# PowerShell enumeration
# System overview
[PSCustomObject]@{
    Hostname = $env:COMPUTERNAME
    Domain = $env:USERDOMAIN
    Username = $env:USERNAME
    OS = (Get-CimInstance Win32_OperatingSystem).Caption
    Architecture = (Get-CimInstance Win32_OperatingSystem).OSArchitecture
    LocalAdmins = if (Get-Command Get-LocalGroupMember -ErrorAction SilentlyContinue) {
        (Get-LocalGroupMember -Group 'Administrators').Name -join ', '
    } else {
        'Cmdlet unavailable; see fallback output below'
    }
} | Format-List

if (-not (Get-Command Get-LocalGroupMember -ErrorAction SilentlyContinue)) {
    net localgroup Administrators
}

# Find interesting files
Get-ChildItem -Path C:\Users -Recurse -ErrorAction SilentlyContinue |
  Where-Object {
    $_.Name -like "*password*" -or
    $_.Name -like "*cred*" -or
    $_.Name -like "*.kdbx" -or    # KeePass
    $_.Name -like "*vpn*" -or
    $_.Name -like "id_rsa"         # SSH keys
  } |
  Select FullName, LastWriteTime | Format-Table

# Check for stored credentials
cmdkey /list
```

<b>Detailed walkthrough</b>

1. <b>System overview:</b> Builds one object containing host, logon domain, username, OS caption, process architecture and local Administrators members. The OS architecture property describes the operating system.
2. <b>LocalAdmins:</b> Uses <code>Get-LocalGroupMember</code> when available. If the LocalAccounts cmdlet is missing (for example, in PowerShell 7), the script prints a fallback marker and runs <code>net localgroup Administrators</code>.
3. <b>File-name search:</b> Recursively searches user profiles for names that may indicate credential stores or VPN/SSH files. It reads names/metadata only; it does not prove the files contain secrets. A full recursive scan can be slow and may miss access-denied folders because errors are suppressed.
4. <b><code>cmdkey /list</code></b><b>:</b> Lists saved credential target names/metadata, not plaintext passwords.

<b>Expected output:</b> Host identity details, matching file paths/timestamps and saved credential target metadata.

<b>Next:</b> Confirm ownership and business purpose with the system owner. Review ACLs and approved storage controls; do not open, copy or extract credential material unless the rules of engagement explicitly allow it.

<b>If output is incomplete:</b> Narrow the scan to approved profile paths, reveal suppressed errors, check access rights and use the OS architecture from <code>Win32_OperatingSystem</code> for platform reporting.

---

## 🔐 Credential Harvesting Awareness

> <b>For Blue Team awareness — know what attackers look for to better protect it.</b>

### Common Credential Locations Attackers Target

```javascript
Location                          | What's There
────────────────────────────────────────────────────────────
LSASS process memory              | Authentication secrets and credential material, subject to Windows protections; not all passwords are stored as plaintext
SAM database (C:\Windows\System32\config\SAM) | Local account hashes
NTDS.DIT (on domain controllers)  | All domain credentials
Credential Manager                | Saved passwords
Browser data                      | Stored passwords, cookies
Text files named *password*       | Careless storage
```

<b>How to use this block:</b> These locations may contain credentials, tokens or configuration secrets. Inspect access controls and whether secrets are stored unnecessarily; do not copy, print or export passwords/tokens into notes. If exposure is found, record path and ACL, notify the owner and follow approved rotation/containment procedures.

### Blue Team: Credential Protection Status

```powershell
# Check Credential Guard status; this command does not enable it.
# Availability depends on Windows edition, hardware, firmware and policy configuration.
Get-CimInstance -Namespace 'root\Microsoft\Windows\DeviceGuard' -ClassName Win32_DeviceGuard |
  Select SecurityServicesRunning

# Check if Credential Guard is active
# SecurityServicesRunning includes 1 when Credential Guard is running; verify current Microsoft documentation and policy state.
```

<b>Detailed walkthrough</b>

- <b>Read-only checks</b> query Defender status, preference values, exclusions and protection state exposed by the installed Defender module.
- <b>Configuration commands</b> change endpoint protection and may be overridden by Intune, Group Policy or another management platform. Elevated rights are commonly required.
- <b>Expected output:</b> Protection enabled/disabled states, signature/update time, exclusions, ASR rule IDs and their action modes.
- <b>Next:</b> Compare effective settings with the approved baseline; inspect Defender Operational events and central console telemetry for alerts or policy conflicts.
- <b>If missing/error:</b> Confirm Windows edition, Defender service/module availability, tamper protection, privileges and central management. Never assume a successful local command means the central policy accepted it.

---

## 💻 Network Enumeration Commands

```shell
REM Map the network
net view                   REM Visible computers
net view /domain           REM Domain computers
nbtstat -r                 REM NetBIOS name-cache statistics
arp -a                     REM ARP cache (recently seen hosts)

REM Shares
net share                  REM Local shares
net use                    REM Connected shares

REM Domain users/groups (if domain-joined)
net user /domain
net group /domain
net group "Domain Admins" /domain
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

---

## 🧪 Lab — Authorized Enumeration Exercise

```powershell
# Authorized lab enumeration script
# Run this ONLY on your own lab VM
function Invoke-LabEnum {
    Write-Host "=== LAB ENUMERATION (AUTHORIZED ONLY) ==" -ForegroundColor Red

    Write-Host "`n[IDENTITY]" -ForegroundColor Yellow
    Write-Host "User: $(whoami)"
    Write-Host "Computer: $env:COMPUTERNAME"
    Write-Host "Domain: $env:USERDOMAIN"

    Write-Host "`n[LOCAL ADMINS]" -ForegroundColor Yellow
    Get-LocalGroupMember -Group "Administrators" -ErrorAction SilentlyContinue |
      Select Name, ObjectClass | Format-Table

    Write-Host "`n[NETWORK CONNECTIONS]" -ForegroundColor Yellow
    Get-NetTCPConnection -State Established |
      Select LocalPort, RemoteAddress, RemotePort, OwningProcess | Format-Table

    Write-Host "`n[STORED CREDENTIALS]" -ForegroundColor Yellow
    cmdkey /list 2>&1

    Write-Host "`n[ENVIRONMENT VARIABLES]" -ForegroundColor Yellow
    Get-ChildItem Env: | Select-Object Name | Format-Table
}

Invoke-LabEnum
```

<b>Detailed walkthrough</b>

1. <b>Identity:</b> Prints the current user, computer and logon domain. A blank domain can be normal for a local account.
2. <b>Local administrators:</b> Lists members of the local Administrators group when the LocalAccounts cmdlet is available. If it is missing, use 64-bit Windows PowerShell 5.1 or <code>net localgroup Administrators</code>.
3. <b>Network connections:</b> Lists established TCP endpoints and owning PIDs at collection time. Map a PID to a process with <code>Get-Process -Id</code> or <code>Get-CimInstance Win32_Process</code>; connections are transient.
4. <b>Saved credentials:</b> <code>cmdkey /list</code> lists credential target metadata, not plaintext passwords. Treat target names as sensitive environment information.
5. <b>Environment:</b> Lists variable names only. Environment-variable values can contain tokens, paths or secrets, so avoid dumping all values into reports/GitHub.

<b>Expected output:</b> Identity details, local admin membership (if available), active TCP connections, saved credential target names and environment-variable names.

<b>Next:</b> Correlate a connection PID with its process, validate administrative membership and review only the specific credential/configuration item approved by the assessment scope.

<b>If output is missing:</b> Check PowerShell edition, LocalAccounts module availability, permissions, network state and whether the host has established TCP connections. Do not treat empty output as proof of absence.

---

## ❓ Module 14 Quiz

<b>Q1:</b> What command lists stored Windows credentials?

> <code>cmdkey /list</code>

<b>Q2:</b> What is LSASS and why do attackers target it?

> LSASS (Local Security Authority Subsystem Service) is the process that handles Windows authentication. It caches credentials (passwords, hashes, Kerberos tickets) in memory, making it a high-value target for credential theft.

---

## ✅ Module 14 Summary

- Post-exploitation enumeration reveals what can be accessed and escalated
- Credential locations are predictable — defenders must harden them
- Network enumeration maps the attacker's potential lateral movement paths
- Always perform testing with written authorization ONLY
- Blue Team: monitor for enumeration commands (net user, net group, whoami /all)

> ➡️ <b>Next Module:</b> Windows for Blue Team (SOC)

</details>

<details>
<summary>MODULE 15 — WINDOWS FOR BLUE TEAM — SOC</summary>

<b>Use cases:</b> Triage endpoint activity, detect suspicious logons/processes and structure incident response and containment decisions.

> <b>Level:</b> Advanced \| <b>Track:</b> Blue Team (Primary)

---

## 🎯 Blue Team Mission

The Blue Team's job is to:

1. <b>Detect</b> attacks in progress
2. <b>Contain</b> the attacker before they spread
3. <b>Eradicate</b> malware and backdoors
4. <b>Recover</b> systems to known-good state
5. <b>Learn</b> from every incident

---

## 📊 SOC Monitoring Dashboard Concept

```javascript
┌──────────────────────────────────────────────═
│              SOC DETECTION MATRIX                  │
├─────────────┬─────────────┬────────────────────┤
│ Attack Phase │ Event IDs    │ Detection Rule           │
├─────────────┼─────────────┼────────────────────┤
│ Initial Access│ 4625, 4624  │ Brute force then success │
│ Execution     │ 4688, 4104  │ Office spawning PS/CMD   │
│ Persistence   │ 4698, 7045  │ New task/service         │
│ Escalation    │ 4672, 4624  │ Regular user gets admin  │
│ Lateral Move  │ 4624 T3/T10 │ Login chain 3+ machines  │
│ Exfiltration  │ 4663       │ Mass file access         │
└─────────────┴─────────────┴────────────────────┘
```

<b>How to read the dashboard:</b> Treat counts and alerts as triage signals. Validate each alert against raw event records, time range, host, account, process and network context. A dashboard aggregates telemetry; it does not replace evidence review or incident documentation.

---

## 💻 SIEM Integration (Splunk Basics)

```javascript
# Brute force detection
index=windows EventCode=4625
| stats count by src_ip, Account_Name
| where count > 10
| sort -count

# Successful brute force
index=windows (EventCode=4625 OR EventCode=4624)
| sort _time
| where EventCode=4624
  AND [search index=windows EventCode=4625 | stats count by src_ip | where count > 5 | fields src_ip]

# Suspicious process creation
index=windows EventCode=4688
| where ParentImage like "%WINWORD%" OR ParentImage like "%EXCEL%"
  AND (Image like "%powershell%" OR Image like "%cmd%")
| table _time, Computer, User, ParentImage, Image, CommandLine

# Lateral movement
index=windows EventCode=4624 Logon_Type=3
| stats dc(Computer) as machines by Account_Name, Source_Network_Address
| where machines >= 3
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 📝 Incident Response Playbook

### Phase 1: Detection

```powershell
# Initial triage script
function Invoke-IncidentTriage {
    param([string]$OutputPath = "C:\IR_Triage_$(Get-Date -Format 'yyyyMMdd_HHmmss')")
    New-Item -ItemType Directory -Path $OutputPath -Force | Out-Null

    Write-Host "=== INCIDENT RESPONSE TRIAGE ==" -ForegroundColor Red
    Write-Host "Output: $OutputPath"

    # Collect running processes
    Get-CimInstance Win32_Process | Select ProcessId, ParentProcessId,
      Name, ExecutablePath, CommandLine |
      Export-Csv "$OutputPath\processes.csv" -NoTypeInformation

    # Collect network connections
    Get-NetTCPConnection | ForEach-Object {
        $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
        [PSCustomObject]@{
            LocalPort = $_.LocalPort; RemoteAddress = $_.RemoteAddress
            RemotePort = $_.RemotePort; State = $_.State
            Process = $proc.Name; PID = $_.OwningProcess
        }
    } | Export-Csv "$OutputPath\network.csv" -NoTypeInformation

    # Collect recent security events
    Get-WinEvent -FilterHashtable @{
        LogName='Security'
        Id=4624,4625,4688,4698,4720,4726,4672
        StartTime=(Get-Date).AddHours(-4)
    } -ErrorAction SilentlyContinue |
    Select TimeCreated, Id, Message |
    Export-Csv "$OutputPath\security_events.csv" -NoTypeInformation

    # Check persistence
    Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue |
      Export-Csv "$OutputPath\run_keys.csv" -NoTypeInformation

    Write-Host "Triage complete! Review: $OutputPath" -ForegroundColor Green
}

Invoke-IncidentTriage
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

### Phase 2: Containment

```powershell
# Quick containment actions. Review the impact and run with -WhatIf first.
function Invoke-QuickContainment {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [string]$AttackerIP,
        [string]$MaliciousProcess
    )

    if ($AttackerIP) {
        $outName = "BLOCK_C2_OUT_$AttackerIP"
        $inName  = "BLOCK_C2_IN_$AttackerIP"

        if ($PSCmdlet.ShouldProcess($AttackerIP, "Create inbound and outbound firewall block rules")) {
            New-NetFirewallRule -DisplayName $outName -Direction Outbound -RemoteAddress $AttackerIP -Action Block
            New-NetFirewallRule -DisplayName $inName -Direction Inbound -RemoteAddress $AttackerIP -Action Block
        }
    }

    if ($MaliciousProcess) {
        $targets = Get-Process -Name $MaliciousProcess -ErrorAction SilentlyContinue
        foreach ($target in $targets) {
            if ($PSCmdlet.ShouldProcess("$($target.ProcessName) (PID $($target.Id))", "Stop process")) {
                Stop-Process -Id $target.Id -Force
            }
        }
    }
}

# Preview changes first; remove -WhatIf only after approval and validation.
# Invoke-QuickContainment -AttackerIP "203.0.113.10" -MaliciousProcess "sample" -WhatIf
```

<b>What does it do?</b> <b>Process:</b> The command adds or removes a rule in Windows Defender Firewall policy. Rule scope can include direction, action, protocol, local/remote ports, program/service, profile and remote addresses.

<b>Expected output:</b> Rule creation/deletion status; query the rule afterward to confirm the effective stored configuration. A rule's existence does not prove traffic is permitted—another block rule, profile, upstream firewall or routing condition may affect the result.

<b>Next:</b> Check the active firewall profile and rule filters, then test only the intended source/destination/port from an authorised host. Export or record the original policy before a lab change.

<b>If traffic still fails:</b> Check service state, listener binding, address family, route, profile, rule precedence and upstream controls. Do not disable all firewall profiles.

---

## ❓ Module 15 Quiz

<b>Q1:</b> What are the 5 phases of incident response?

> Detection, Containment, Eradication, Recovery, and Lessons Learned (also called the IR lifecycle).

<b>Q2:</b> Write a Splunk query to detect brute force attacks.

> <code>index=windows EventCode=4625 | stats count by src_ip, Account_Name | where count > 10 | sort -count</code>

---

## ✅ Module 15 Summary

- Blue Team detects, contains, eradicates, and recovers from attacks
- SIEM correlates events across thousands of machines for enterprise detection
- Incident response follows a defined lifecycle: triage → contain → eradicate → recover
- Pre-built detection queries dramatically speed up SOC response time
- Document everything — evidence collection is critical for forensics

> ➡️ <b>Next Module:</b> Automation & Scripting for Security

</details>

<details>
<summary>MODULE 16 — AUTOMATION & SCRIPTING FOR SECURITY</summary>

<b>Use cases:</b> Automate repeatable security checks, alerts and daily reporting while handling prerequisites and script errors.

<blockquote>
<b>Level:</b> Advanced \| <b>Track:</b> Blue Team + Red Team 
</blockquote>

---

## 🎯 Why Automation Matters in Security

Manual analysis of thousands of events is impossible. Automation enables:

- Real-time threat detection
- Consistent, repeatable analysis
- Enterprise-scale coverage
- Faster response times

---

## 💚 PowerShell Security Automation

<h3>
Real-Time Alert System 
</h3>

```powershell
# Security alert monitor with local log notifications
function Start-SecurityAlertMonitor {
    param(
        [int]$CheckIntervalSeconds = 60,
        [int]$BruteForceThreshold = 5,
        [string]$LogPath = "C:\SecurityAlerts.log"
    )

    function Write-Alert {
        param([string]$Message, [string]$Severity = "HIGH")
        $entry = "[$((Get-Date).ToString('yyyy-MM-dd HH:mm:ss'))] [$Severity] $Message"
        Add-Content -Path $LogPath -Value $entry
        $color = switch ($Severity) {
            "CRITICAL" { "Red" }
            "HIGH" { "Yellow" }
            default { "White" }
        }
        Write-Host $entry -ForegroundColor $color
    }

    Write-Host "Security Monitor Active. Log: $LogPath" -ForegroundColor Green
    Write-Host "Checking every $CheckIntervalSeconds seconds. Ctrl+C to stop.`n"

    $lastCheck = Get-Date

    while ($true) {
        $now = Get-Date

        # Check 1: Brute force
        $failures = Get-WinEvent -FilterHashtable @{
            LogName='Security'; Id=4625; StartTime=$lastCheck
        } -ErrorAction SilentlyContinue

        if ($failures.Count -ge $BruteForceThreshold) {
            Write-Alert "Brute force: $($failures.Count) failures since last check" "CRITICAL"
        }

        # Check 2: Suspicious processes
        $suspProcs = Get-CimInstance Win32_Process | Where-Object {
            $_.ExecutablePath -like "*Temp*" -or $_.ExecutablePath -like "*AppData\Local\Temp*"
        }
        if ($suspProcs) {
            $names = ($suspProcs | Select -ExpandProperty Name) -join ', '
            Write-Alert "Suspicious processes in Temp: $names" "HIGH"
        }

        # Check 3: New admin accounts
        $newUsers = Get-WinEvent -FilterHashtable @{
            LogName='Security'; Id=4720; StartTime=$lastCheck
        } -ErrorAction SilentlyContinue
        if ($newUsers) {
            Write-Alert "New user accounts created: $($newUsers.Count)" "HIGH"
        }

        # Check 4: Log cleared
        $logCleared = Get-WinEvent -FilterHashtable @{
            LogName='Security'; Id=1102; StartTime=$lastCheck
        } -ErrorAction SilentlyContinue
        if ($logCleared) {
            Write-Alert "AUDIT LOG CLEARED! Immediate investigation required!" "CRITICAL"
        }

        $lastCheck = $now
        Start-Sleep -Seconds $CheckIntervalSeconds
    }
}

# Start monitor
Start-SecurityAlertMonitor -CheckIntervalSeconds 30 -BruteForceThreshold 3
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 📊 Automated Daily Security Report

```powershell
function New-DailySecurityReport {
    $report = "C:\SecurityReport_$(Get-Date -Format 'yyyy-MM-dd').txt"
    $yesterday = (Get-Date).AddDays(-1)

    @"
===============================================
    DAILY SECURITY REPORT
    Generated: $(Get-Date)
    Computer: $env:COMPUTERNAME
===============================================
"@ | Out-File $report

    # Failed logins
    $failures = (Get-WinEvent -FilterHashtable @{
        LogName='Security'; Id=4625; StartTime=$yesterday
    } -EA SilentlyContinue).Count
    Add-Content $report "Failed Logins (24h): $failures"

    # Successful logins
    $success = (Get-WinEvent -FilterHashtable @{
        LogName='Security'; Id=4624; StartTime=$yesterday
    } -EA SilentlyContinue).Count
    Add-Content $report "Successful Logins (24h): $success"

    # New accounts
    $newAccts = (Get-WinEvent -FilterHashtable @{
        LogName='Security'; Id=4720; StartTime=$yesterday
    } -EA SilentlyContinue).Count
    Add-Content $report "New User Accounts Created: $newAccts"

    # Running processes count
    Add-Content $report "Running Processes: $((Get-Process).Count)"
    Add-Content $report "Active Network Connections: $((Get-NetTCPConnection -State Established).Count)"

    Write-Host "Report saved: $report" -ForegroundColor Green
    Get-Content $report
}

New-DailySecurityReport
```

<b>Detailed walkthrough</b>

1. <b>Report path/time:</b> Builds a daily filename and sets the look-back start time to 24 hours before execution.
2. <b>Header:</b> Writes the generated time, computer name and report title to a text file. <code>Out-File</code> creates or replaces the report for that date.
3. <b>Event counts:</b> Queries Security 4625 (failed logons), 4624 (successful logons) and 4720 (user creation), then appends the counts. Counts alone do not identify source, logon type or malicious intent.
4. <b>Host state:</b> Adds current process count and established TCP connection count. These are point-in-time values, not a historical timeline.
5. <b>Output:</b> Prints the report path and displays the saved text with <code>Get-Content</code>.

<b>Expected output:</b> A daily text report with the time, host, selected event counts, process count and established connection count.

<b>Next:</b> Treat counts as triage indicators. If a count is high, query the underlying events and group by account, source, logon type and time. Protect the report because it contains host/security metadata.

<b>If values are zero or missing:</b> Check Security log access, audit policy, retention, time range and whether the event IDs are generated. Check NetTCP cmdlet availability and network state. Zero does not prove no activity occurred.

---

## ❓ Module 16 Quiz

<b>Q1:</b> Why is Event ID 1102 a critical alert trigger?

> Event 1102 means the Security audit log was cleared. Attackers clear logs to remove evidence. It should always trigger an immediate P1 investigation.

<b>Q2:</b> How do you schedule a PowerShell security script to run automatically?

> Use <code>schtasks</code> or <code>Register-ScheduledTask</code> to create a scheduled task that runs the script at a defined interval.

---

## ✅ Module 16 Summary

- Automation enables enterprise-scale security monitoring impossible to do manually
- Real-time monitoring catches attacks as they happen, not days later
- Daily security reports provide baseline awareness and trend detection
- Always log alerts with timestamps for forensic trail
- Scheduled tasks can run monitoring scripts continuously

> ➡️ <b>Next Module:</b> Real-World Scenarios

</details>

<details>
<summary>MODULE 17 — REAL-WORLD SCENARIOS</summary>

<b>Use cases:</b> Correlate Windows evidence from phishing, RDP brute-force and reverse-shell scenarios; focus on detection and response.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team (understand) + Blue Team (detect & respond)

---

## 🔴 Scenario 1: Simulated Phishing-Related Execution

### What the Attacker Did

```javascript
STEP 1: Send phishing email
  "Your invoice is attached — please review"
  Attachment: Invoice_March2024.docx (contains malicious macro)

STEP 2: User opens document, enables macros
  Macro executes: powershell -enc [base64 encoded downloader]

STEP 3: PowerShell downloads and executes payload
  payload.exe dropped to C:\Users\victim\AppData\Local\Temp\

STEP 4: Payload establishes C2 connection
  Connects to: 185.220.101.45:4444 every 30 seconds

STEP 5: Attacker gets interactive shell
  Runs: whoami, net user, ipconfig
  Dumps credentials, moves laterally
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

### Windows Event Evidence Trail

```javascript
[14:23:01] Event 4688: WINWORD.EXE started by explorer.exe
[14:23:45] Event 4688: powershell.exe started by WINWORD.EXE  ← RED FLAG!
[14:23:45] Event 4104: PowerShell script-block content logged (decoded content, if Script Block Logging is enabled)
[14:23:47] Sysmon 3:  powershell.exe → 185.220.101.45:4444     ← C2 TRAFFIC!
[14:23:48] Sysmon 11: payload.exe created in AppData\Temp      ← MALWARE DROPPED!
[14:23:49] Event 4688: payload.exe started by powershell.exe
[14:24:01] Event 4688: whoami.exe, net.exe (enumeration begins)
```

<b>How to interpret the event trail:</b> Read each event in sequence, then correlate process image/parent, user, host, timestamp and network destination. Event IDs are evidence points, not a complete narrative; validate each event's raw fields and whether the relevant audit source was enabled.

### Blue Team Detection

```powershell
# Detect macro malware execution
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} |
  Where-Object {
    $_.Message -like '*WINWORD*' -or $_.Message -like '*EXCEL*'
  } | ForEach-Object {
    # Check if Office spawned suspicious child processes
    if ($_.Message -like '*powershell*' -or $_.Message -like '*cmd.exe*') {
      Write-Host "ALERT: Office application spawned shell!" -ForegroundColor Red
      $_ | Format-List TimeCreated, Message
    }
  }
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

### Blue Team Response Steps

```javascript
1. ISOLATE: Disconnect machine from network immediately
2. IDENTIFY: What process is communicating out? (netstat -ano)
3. BLOCK: Add firewall rule to block C2 IP
4. COLLECT: Image memory before killing processes (volatility)
5. ANALYZE: Check all persistence mechanisms
6. ERADICATE: Remove malware, clean persistence
7. RECOVER: Restore from clean backup if needed
8. REPORT: Document full incident timeline
```

<b>Detailed walkthrough — incident-response decision sequence</b>

1. <b>Identify and scope:</b> Confirm the affected host, user, time window and indicators. Contact the incident owner and follow the organisation's response plan.
2. <b>Contain:</b> Isolate the host using an approved method when the incident commander determines it is necessary. Consider operational impact and preserve volatile evidence where feasible.
3. <b>Preserve:</b> Capture relevant volatile state and central logs before destructive cleanup. Memory acquisition should be performed by trained responders using approved tooling.
4. <b>Investigate:</b> Correlate process, identity, network, service, task, registry and file-system evidence. Validate the suspected command-and-control destination before blocking it.
5. <b>Eradicate/recover:</b> Remove confirmed malicious artefacts only after evidence is preserved; restore from a known-good source and validate controls.
6. <b>Report:</b> Document actions, timestamps, evidence sources, confidence, gaps and approvals.

<b>Expected result:</b> A documented response with preserved evidence, a justified containment decision and a recovery/validation plan.

<b>Next:</b> Follow the incident commander's playbook and record each action. Do not treat this diagram as a universal instruction to disconnect or terminate a host immediately.

<b>If uncertain:</b> Escalate to the incident owner; preserve evidence and avoid deleting files, clearing logs or disabling services without approval.

---

## 🔴 Scenario 2: RDP Brute-Force Investigation

### What the Attacker Did

```javascript
ILLUSTRATIVE LAB SCENARIO — NOT A REAL INCIDENT

STEP 1: Assess RDP exposure only within the explicitly authorised lab range
  Tool: approved scanner against the scoped test subnet
  Finding: one lab host has TCP 3389 reachable

STEP 2: The lab generates a controlled set of failed logons
  Target: dedicated disposable test account
  Volume: stay within the lab's approved lockout and safety limits

STEP 3: A valid lab sign-in is recorded
  Record account, source host and event timestamps; never place a real password in notes

STEP 4: Investigate what the account could access
  Verify group membership and token state; check for service/task/account changes
  Do not assume RDP success means full administrative access or ransomware execution
```

<b>How to use this scenario:</b> Treat this as an illustrative training scenario, not a real incident or a complete attack recipe. Map each claimed action to an independently verifiable event/source, note the audit prerequisites, and distinguish confirmed evidence from assumptions.

### Windows Event Evidence

```javascript
[02:00:00 - 02:14:00] 1,847x Event 4625 (failed login)
  Account: administrator
  Logon Type: 10 (RDP)
  Source IP: 185.220.0.1

[02:14:01] Event 4624 (SUCCESS!)
  Account: administrator  
  Logon Type: 10 (RDP)
  Source IP: 185.220.0.1

[02:14:02] Event 4672 (special privileges assigned to the logon; inspect the privilege list)
[02:14:45] Event 7036 (a named service changed state; inspect the event's service name and state)
[02:15:00] Event 4720 (New user: svc_backup99 created)
[02:15:01] Event 4732 (svc_backup99 added to the local Administrators group)
[02:20:00] Event 4688 (ransomware.exe executed)
```

<b>How to interpret the timeline:</b> This is fictional sample data. Verify the event ID meaning, account, logon type, source and service/process fields in raw events. Do not infer that a service stop, privileged logon or process creation is malicious without host and business context.

### Detection Query

```powershell
# Read-only RDP logon triage: group failures by account + source IP
function Find-RDPFailureSuccessPattern {
    param([int]$LookbackHours = 1, [int]$FailureThreshold = 10)

    $start = (Get-Date).AddHours(-$LookbackHours)
    $events = Get-WinEvent -FilterHashtable @{
        LogName='Security'; Id=4624,4625; StartTime=$start
    } -ErrorAction SilentlyContinue

    $parsed = foreach ($event in $events) {
        $xml = [xml]$event.ToXml()
        $data = @{}
        foreach ($item in $xml.Event.EventData.Data) {
            $data[[string]$item.Name] = [string]$item.'#text'
        }
        if ($data.LogonType -eq '10') {
            [PSCustomObject]@{
                TimeCreated = $event.TimeCreated
                EventId = $event.Id
                Account = $data.TargetUserName
                Domain = $data.TargetDomainName
                SourceIP = $data.IpAddress
                LogonType = $data.LogonType
            }
        }
    }

    $failures = @($parsed | Where-Object EventId -eq 4625)
    $successes = @($parsed | Where-Object EventId -eq 4624)

    $summary = foreach ($group in ($failures | Group-Object Account, SourceIP)) {
        $sample = $group.Group[0]
        $firstFailure = ($group.Group | Sort-Object TimeCreated | Select-Object -First 1).TimeCreated
        $matchingSuccess = @($successes | Where-Object {
            $_.Account -eq $sample.Account -and $_.SourceIP -eq $sample.SourceIP -and
            $_.TimeCreated -ge $firstFailure
        })
        [PSCustomObject]@{
            Account = $sample.Account
            SourceIP = $sample.SourceIP
            FailedAttempts = $group.Count
            MatchingSuccesses = $matchingSuccess.Count
            AboveThreshold = ($group.Count -ge $FailureThreshold)
        }
    }

    $summary | Sort-Object FailedAttempts -Descending | Format-Table -AutoSize
}

Find-RDPFailureSuccessPattern -LookbackHours 1 -FailureThreshold 10
```

<b>Detailed walkthrough</b>

1. <b>Collect:</b> Requests Security events 4624 and 4625 within the selected look-back window.
2. <b>Parse:</b> Converts each event to XML and maps named EventData fields such as TargetUserName, IpAddress and LogonType. This is more reliable than searching the rendered message text.
3. <b>Filter:</b> Keeps only LogonType 10 (RemoteInteractive/RDP) events, then separates failures from successes.
4. <b>Group:</b> Groups failures by account and source IP, then checks whether a successful RDP logon exists for that same pair in the window.
5. <b>Expected output:</b> Account, source IP, failed-attempt count, matching successes and whether the chosen threshold was reached.
6. <b>Next:</b> Inspect the raw events and verify the success occurred after the failures; correlate destination host, MFA/NLA, account sensitivity and subsequent privileged activity.

<b>If empty:</b> Check Security log permissions, retention, Audit Logon policy, time range and whether the session was actually RDP. Some events may not contain a usable source IP; inspect raw XML and TerminalServices logs.

<b>Limitation:</b> The threshold is a triage setting, not a universal brute-force definition. A matching success does not prove compromise; a missing success does not prove the failures were harmless.

---

## 🔴 Scenario 3: Reverse-Shell Detection

### What the Attacker Did

```javascript
STEP 1: Exploit web vulnerability on DMZ server
STEP 2: Upload webshell to web server
STEP 3: Execute reverse shell from webshell:
  powershell -nop -w hidden -enc [encoded reverse shell to 185.220.0.5:443]
STEP 4: An outbound connection uses TCP 443; the port number alone does not prove TLS/HTTPS
STEP 5: Now has interactive access to internal network
```

<b>How to use this scenario:</b> Treat this as an illustrative training scenario, not a real incident or a complete attack recipe. Map each claimed action to an independently verifiable event/source, note the audit prerequisites, and distinguish confirmed evidence from assumptions.

### Detection Strategy

```powershell
# Read-only triage: identify shell-like processes with established TCP connections
function Find-ShellNetworkCandidates {
    $candidates = foreach ($connection in (Get-NetTCPConnection -State Established -ErrorAction SilentlyContinue)) {
        $process = Get-CimInstance Win32_Process -Filter "ProcessId = $($connection.OwningProcess)" -ErrorAction SilentlyContinue
        if ($process.Name -match '^(?i:powershell|pwsh|cmd|bash|sh)\.exe$') {
            [PSCustomObject]@{
                Process = $process.Name
                PID = $process.ProcessId
                ParentPID = $process.ParentProcessId
                ExecutablePath = $process.ExecutablePath
                CommandLine = $process.CommandLine
                RemoteIP = $connection.RemoteAddress
                RemotePort = $connection.RemotePort
            }
        }
    }
    $candidates | Format-Table -Wrap -AutoSize
}

Find-ShellNetworkCandidates
```

<b>Detailed walkthrough</b>

1. <b>Connections:</b> <code>Get-NetTCPConnection -State Established</code> lists current established TCP connections and their owning PIDs.
2. <b>Process mapping:</b> For each PID, CIM retrieves the process image, parent PID, executable path and command line.
3. <b>Candidate filter:</b> The regular expression keeps common shell/interpreter process names. This is a triage heuristic; administrators and scripts can legitimately make network connections.
4. <b>Expected output:</b> Shell-like process, PID/parent PID, path/command line and remote IP/port for connections present at collection time.
5. <b>Next:</b> Validate parent process, user/token, signature/hash, DNS, destination ownership, TLS/protocol and process/network telemetry. Inspect whether the process was launched by IIS/app-pool or an Office/document process.
6. <b>If no output:</b> Connections may have closed, the process may not be a shell, permissions may limit process details or the activity may use another protocol. Use historical Sysmon Event 3/1 or EDR telemetry if configured.

<b>Limitation:</b> A shell process plus a TCP connection does not prove a reverse shell. TCP port 443 does not prove HTTPS; inspect the actual protocol/TLS metadata.

---

## ❓ Module 17 Quiz

<b>Q1:</b> What event sequence indicates a successful RDP brute force?

> Multiple Event 4625 (Logon Type 10) failures from the same IP, followed by a single Event 4624 (Logon Type 10) success from that IP.

<b>Q2:</b> What should you do first when active malware is suspected?

> Follow the incident-response playbook and notify the incident owner. Make a risk-based containment decision; preserve volatile evidence where feasible and isolate through an approved method when appropriate. Do not apply a universal disconnect/kill action without considering operational impact.

---

## ✅ Module 17 Summary

- Office/document → script interpreter → network activity is one possible execution chain; validate parent-child process and content.
- Repeated RDP failures followed by a matching success warrant investigation; do not infer compromise from counts alone.
- Event logs provide partial evidence; coverage depends on audit policy, telemetry configuration, retention and forwarding.
- Contain promptly under the incident-response playbook while preserving volatile and central evidence where feasible.
- Traffic on TCP 443 is not automatically HTTPS; inspect TLS/protocol metadata and the owning process, not the port number alone.

> ➡️ <b>Next Module:</b> Tools & Practical Setup

</details>

<details>
<summary>MODULE 18 — TOOLS & PRACTICAL LAB SETUP</summary>

<b>Use cases:</b> Build a safe Windows telemetry lab with Sysmon, Splunk and Wireshark, then validate event collection and searches.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team + Blue Team

---

## 🎯 Lab Architecture

```javascript
┌──────────────────────────────────────────────────┐
│              YOUR HOST MACHINE                       │
│                                                       │
│  ┌────────────┐   ┌────────────┐   ┌──────────┐   │
│  │ Windows 10 │   │   Splunk    │   │ Kali Linux │   │
│  │    VM      │   │    VM      │   │    VM     │   │
│  │ + Sysmon  │   │ (Free 60d) │   │ (attacker) │   │
│  │ + Winlogbeat│   │            │   │            │   │
│  └────────────┘   └────────────┘   └──────────┘   │
│       ↑ Logs forwarded            ↑ Lab attacks     │
└──────────────────────────────────────────────────┘
```

<b>How to read the lab layout:</b> Keep Windows target, attacker/test VM and SIEM on an isolated virtual network with explicit routing. Confirm which host generates events, which system collects them and where the SIEM stores them. Snapshot VMs and verify forwarding before simulation.

---

## ⚙️ Sysmon Setup

```shell
REM Step 1: Download from Microsoft Sysinternals
REM https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

REM Step 2: Install using a reviewed, version-compatible Sysmon configuration.
REM Validate the configuration and event volume before deploying it beyond the lab.
powershell -command "Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml' -OutFile C:\Tools\sysmonconfig.xml"

REM Step 3: Install Sysmon
Sysmon64.exe -i C:\Tools\sysmonconfig.xml -accepteula

REM Step 4: Verify
sc query Sysmon64
```

<b>What does it do?</b> <b>Process:</b> The first stage downloads a Sysmon configuration file; the installer then registers the Sysmon driver/service and applies the chosen event filters. The final service query checks whether the Sysmon service was created.

<b>Expected output:</b> Downloaded XML file, installer success message and a Sysmon service entry. This does not prove that every desired event is being generated or forwarded.

<b>Next:</b> Validate the configuration XML and source/version, verify service state, inspect <code>Microsoft-Windows-Sysmon/Operational</code>, and generate one harmless known event to confirm collection. Check SIEM forwarding separately.

<b>If no events:</b> Check service state, configuration validity, channel existence, event filters/exclusions, permissions and forwarding. Avoid using an unreviewed community configuration as a production baseline.

```powershell
# Verify Sysmon logs
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 5 | Format-List
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 📊 Splunk Setup

```javascript
Step 1: Download a currently supported Splunk Enterprise build and review its current license terms
  https://www.splunk.com/en_us/download/splunk-enterprise.html

Step 2: Install on Windows VM
  Default port: 8000
  Access: http://localhost:8000

Step 3: Install Splunk Universal Forwarder on target machine
  https://www.splunk.com/en_us/download/universal-forwarder.html

Step 4: Configure forwarder to send to Splunk
```

<b>How to follow the setup sequence:</b> Install Splunk Enterprise on the approved lab server, install the Universal Forwarder on the Windows endpoint, configure the receiver/output destination, add the required Windows Event Log inputs, restart only after validating the configuration, then verify events arrive in the intended index. Enterprise and Universal Forwarder are separate components; inputs collect data while outputs define where it is sent.

<b>Expected result:</b> The forwarder reports a healthy connection and Splunk searches return events with the expected host, source and sourcetype.

<b>If no data arrives:</b> Check forwarder service/logs, outputs.conf, inputs.conf, firewall/receiver port, index existence, deployment-server overrides and channel availability.

```shell
REM Configure the forwarder to send data to the Splunk receiver.
"C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add forward-server 192.168.1.100:9997
"C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" restart
```

<b>What does it do?</b> <b>Process:</b> The first command stores the Splunk receiver address/port in the Universal Forwarder's forwarding configuration. Restarting the forwarder reloads configuration and attempts to establish the forwarding connection.

<b>Expected output:</b> A confirmation that the receiver was added and the service restarted. It does not prove the receiver is reachable or that event data is indexed.

<b>Next:</b> Verify the receiver is listening on the configured port, check forwarder connectivity/status, confirm inputs are enabled and search the expected index/source in Splunk.

<b>If data is missing:</b> Check network route/firewall, receiver port, deployment-server overrides, inputs.conf syntax, index permissions and forwarder logs.

```txt
# Example inputs.conf — collect selected Windows Event Log channels.
# Place in %SPLUNK_HOME%\etc\system\local\inputs.conf or a managed app.
[WinEventLog://Security]
disabled = 0
index = windows

[WinEventLog://System]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows

# PowerShell 7 channel (only if the provider/channel is registered)
[WinEventLog://PowerShellCore/Operational]
disabled = 0
index = windows
```

<b>Process:</b> Each <code>[WinEventLog://...]</code> stanza subscribes the Universal Forwarder to one Windows Event Log channel. <code>disabled = 0</code> enables collection; <code>index = windows</code> routes events to that index, which must exist and be permitted on the Splunk side. The PowerShellCore stanza applies only when the PowerShell 7 provider/channel is registered.

<b>Expected result:</b> The forwarder reads the selected Security/System/Sysmon/PowerShell channels and sends events according to its <code>outputs.conf</code> and deployment configuration. This file alone does not configure the receiver destination.

<b>Next:</b> Validate the input stanza, receiver/output configuration, index, permissions and event channel availability. Confirm data arrival in Splunk by checking host/source/sourcetype and timestamps.

<b>If no data arrives:</b> Check the channel name, provider registration, forwarder service/logs, outputs.conf, network/firewall, index existence and deployment-server overrides. Do not restart a production forwarder without change approval.

### Splunk Key Searches for Lab

```javascript
# All Windows events
index=windows

# Sysmon events
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"

# Security events only
index=windows source="WinEventLog:Security"

# Failed logins
index=windows EventCode=4625 | stats count by Account_Name

# Process creation with command line
index=windows EventCode=4688 | table _time, Computer, Account_Name, New_Process_Name, Process_Command_Line
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 🔭 Wireshark Basics for Windows

```javascript
Capture Filters (before capture):
  tcp port 4444           - Capture only port 4444 traffic
  host 192.168.1.100      - Capture traffic to/from specific IP
  tcp port 3389           - RDP traffic

Display Filters (during/after capture):
  tcp.port == 4444        - Show C2 traffic
  http                    - HTTP traffic only
  dns                     - DNS queries only
  ip.addr == 185.220.0.1  - Traffic to/from suspicious IP
  tcp.flags.syn == 1      - SYN packets (port scans)
```

<b>How to use this block:</b> Capture filters restrict packets collected before capture; display filters change which captured packets are shown. Start with a narrow host/port filter when authorised, then inspect DNS, TCP handshake, TLS metadata and endpoints. A port filter does not decrypt TLS or prove application intent.

---

## 📚 Essential Tool List

| Tool | Purpose | Free? | Download |
| --- | --- | --- | --- |
| <b>Sysmon</b> | Advanced endpoint logging | ✅ Free | Sysinternals |
| <b>Splunk</b> | SIEM platform | ✅ Trial | [splunk.com](http://splunk.com) |
| <b>Wireshark</b> | Network packet analysis | ✅ Free | [wireshark.org](http://wireshark.org) |
| <b>Process Explorer</b> | Enhanced task manager | ✅ Free | Sysinternals |
| <b>Autoruns</b> | Autostart analysis | ✅ Free | Sysinternals |
| <b>Procmon</b> | System activity monitor | ✅ Free | Sysinternals |
| <b>Wazuh</b> | Open source SIEM/EDR | ✅ Free | [wazuh.com](http://wazuh.com) |
| <b>Volatility</b> | Memory forensics | ✅ Free | [github.com/volatilityfoundation](http://github.com/volatilityfoundation) |
| <b>x64dbg</b> | Debugger for malware analysis | ✅ Free | [x64dbg.com](http://x64dbg.com) |

---

## 🏆 Final Project: SOC Lab + Attack Simulation

### Project Requirements

<b>Setup Phase:</b>

1. Build Windows 10 VM with Sysmon (SwiftOnSecurity config)
2. Configure PowerShell Script Block Logging
3. Install Splunk and forward Windows logs

<b>Attack Simulation Phase:</b>

1. Simulate a brute force attack (generate 10+ failed logins)
2. Create a backdoor user account
3. Add a persistence Run key
4. Simulate a suspicious process chain (CMD → PowerShell)

<b>Detection Phase:</b>

1. Write Splunk queries to detect each attack step
2. Write PowerShell scripts to automate detection
3. Create a timeline of the attack from logs

<b>Report Phase:</b>

1. Write an incident report including:
   - Attack timeline
   - Indicators of Compromise (IOCs)
   - Evidence (log entries, screenshots)
   - Remediation steps taken
   - Lessons learned

---

## ❓ Module 18 Quiz

<b>Q1:</b> What is Winlogbeat and why use it with Splunk?

> Winlogbeat is an Elastic Beat that reads Windows Event Logs and normally ships them to Logstash or Elasticsearch. It is not a drop-in replacement for Splunk Universal Forwarder; sending its data to Splunk requires a supported ingestion path (for example, Logstash or Splunk HTTP Event Collector) and field/source mapping.

<b>Q2:</b> What Wireshark display filter shows only DNS traffic?

> <code>dns</code>

---

## ✅ Module 18 Summary

- A complete SOC lab needs: Windows VM + Sysmon + SIEM + Packet capture
- Sysmon with a reviewed configuration provides process, network and image-load telemetry when those event types are enabled
- Splunk licensing and trial availability vary; check current terms before building the lab
- Wireshark captures network evidence that supplements log analysis
- The final project combines every skill learned in the course into a real SOC simulation

---

## Course skills covered

This module completes the lab setup. The remaining modules cover:

- Windows internals, persistence and privilege escalation
- Post-access enumeration and incident response
- PowerShell automation and event-log analysis
- Sysmon, Splunk and network investigation
- Scenario-based detection and the final SOC capstone

Assess proficiency through successful lab execution, accurate interpretation of evidence and clear reporting—not by assigning an unsupported skill level.

</details>

<details>
<summary>MODULE 19 — AI-ERA THREATS & MODERN DEFENSES</summary>

<b>Use cases:</b> Understand AI-enabled threat patterns and use defensive analytics/Sentinel KQL to triage suspicious activity.

> <b>Level:</b> Advanced \| <b>Estimated Time:</b> 90 minutes \| <b>Track:</b> Red Team + Blue Team \| <b>Added:</b> March 2026

> ⚠️ <b>CRITICAL: Only perform these techniques in authorized lab environments with explicit written permission. Unauthorized use is illegal.</b>

---

## 🎯 Learning Objectives

- Understand how attackers use AI/LLM tools to enhance attacks on Windows systems
- Recognize AI-generated phishing, deepfake-assisted social engineering, and AI-powered malware
- Use Microsoft Copilot for Security and AI-powered SIEM to detect modern threats
- Harden Windows environments against AI-assisted attacks

---

## 🧠 How Attackers Use AI (Red Team Awareness)

### AI-Assisted Reconnaissance

Modern threat actors use LLMs to automate and scale reconnaissance:

```powershell
# What attackers automate with AI:
# 1. OSINT aggregation (LinkedIn, GitHub, job postings)
# 2. Generating convincing spear-phishing emails
# 3. Writing custom malware variants to evade signature detection
# 4. Analyzing stolen data at scale
# 5. Automating vulnerability research
```

<b>How to read this block:</b> These are examples of tasks threat actors may attempt to accelerate with AI; the lines are comments, not executable PowerShell. Treat each as a defensive hypothesis and look for evidence in identity, email, process, file, network and cloud audit telemetry.

<b>Next:</b> Validate the behaviour and context. Do not label activity as AI-generated from a command, writing style or binary appearance alone.

### AI-Generated Phishing (2026 Landscape)

| Old Phishing | AI-Assisted Phishing |
| --- | --- |
| Generic templates | Hyper-personalized per target |
| Grammar mistakes | Flawless, context-aware writing |
| Static lures | Dynamic content from victim's social media |
| One email blast | Ongoing conversation simulations |

> <b>Blue Team:</b> Grammar and template checks alone are insufficient. Combine sender authentication, URL and attachment analysis, identity signals and user-reported context.

### AI-Related Malware Claims — Defensive Context

```javascript
Possible or claimed AI-assisted patterns (not guaranteed capabilities):
─────────────────────────────────────────────────────────
1. Faster variant generation       → May increase sample volume; not guaranteed evasion
2. Environment-aware behaviour     → Can also be implemented without AI
3. Traffic adaptation               → Must be evaluated with network and endpoint evidence
4. Workflow assistance              → Human operators still validate targets and actions
```

<b>How to read the diagram:</b> AI can accelerate reconnaissance, social engineering and code generation, but defence remains evidence-based. Focus on identity, process ancestry, script content, file changes, network destinations and control effectiveness; do not label activity as AI-generated from appearance alone.

---

## 🛡️ Blue Team: AI-Powered Detection

### Microsoft Copilot for Security

Microsoft Sentinel and Copilot for Security can support investigation workflows; exact features depend on licensing, configuration and service updates:

```powershell
# Connect Microsoft Sentinel workspace
# (Run in Azure Cloud Shell or PowerShell with Az module)

# Check Sentinel workspace
Get-AzOperationalInsightsWorkspace -ResourceGroupName "SOC-RG"

# Query recent AI-flagged incidents via KQL in Sentinel:
# SecurityIncident
# | where TimeGenerated > ago(24h)
# | where ProviderName == "Microsoft Sentinel"
# | where Severity in ("High", "Medium")
# | project Title, Description, Status, Severity, CreatedTime
# | order by CreatedTime desc
```

<b>Detailed walkthrough — Azure workspace and Sentinel incident query</b>

1. <b>Workspace lookup:</b> <code>Get-AzOperationalInsightsWorkspace</code> lists Log Analytics workspaces in the named resource group. It requires the Az.OperationalInsights module, an authenticated Azure context and permission to read the workspace.
2. <b>KQL is separate:</b> The <code>SecurityIncident</code> lines are comments in this PowerShell block; PowerShell does not execute them. Copy the KQL into the Sentinel Logs query editor.
3. <b>KQL filter:</b> The query selects incidents created in the last 24 hours, filters to the specified provider and High/Medium severity, then projects selected fields and sorts newest first.

<b>Expected output:</b> Workspace metadata from PowerShell; in Sentinel Logs, a table of matching incidents. The table can be empty if there are no matching incidents or the workspace/table is not populated.

<b>Next:</b> Open an incident and validate entities, alerts, evidence, automation history and analyst actions. Treat Copilot summaries as assistance, not authoritative evidence.

<b>If no output:</b> Check Azure sign-in/context, subscription/resource group, RBAC, module availability, workspace selection, Sentinel connector/incident ingestion and KQL table/field names.

### KQL Queries for AI-Era Threat Detection

```sql
// Geographic variance triage — multiple locations are not proof of impossible travel.
SigninLogs
| where TimeGenerated > ago(1h)
| summarize Locations = make_set(Location), IPAddresses = make_set(IPAddress)
    by UserPrincipalName
| where array_length(Locations) > 1
| project UserPrincipalName, Locations, IPAddresses

// High-volume sender triage. Tune the threshold to your tenant baseline.
EmailEvents
| where Timestamp > ago(1h)
| summarize EmailCount = count() by SenderFromAddress
| where EmailCount > 50
| order by EmailCount desc

// PowerShell command-line triage in Defender XDR Advanced Hunting.
DeviceProcessEvents
| where Timestamp > ago(24h)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine has_any ("-EncodedCommand", "Invoke-Expression", "DownloadString")
| project Timestamp, DeviceName, AccountName, FileName,
          ProcessCommandLine, InitiatingProcessFileName
| order by Timestamp desc
```

<b>Detailed walkthrough — KQL threat-hunting examples</b>

1. <b>Sign-in location triage:</b> Reads <code>SigninLogs</code> for the last hour, builds sets of locations/IPs per user and returns users with more than one location. Multiple locations are a review lead, not proof of impossible travel; include session time, ASN, device and risk context.
2. <b>Sender-volume triage:</b> Counts <code>EmailEvents</code> per sender over one hour and shows senders above 50 messages. The threshold is illustrative; tune it to the tenant's normal volume and investigate legitimate bulk mail.
3. <b>PowerShell process triage:</b> Searches Defender XDR <code>DeviceProcessEvents</code> for PowerShell/pwsh processes whose command line contains selected indicators, then returns time/device/account/process/parent fields. This requires the relevant Defender for Endpoint data to be licensed and ingested.

<b>Expected output:</b> User/location summaries, high-volume sender rows and PowerShell process records that match the selected terms.

<b>Next:</b> Pivot on user/device/IP, inspect the full event and parent-child chain, compare with baseline and correlate email, identity and network telemetry.

<b>If empty:</b> Check table availability, data connector/retention, tenant time range, field names and whether the indicator string appears in the command line. A no-match result is not proof of no threat; tune the query to your schema and baseline.

### Microsoft Defender — cloud-delivered protection settings

```powershell
# Read cloud-delivered protection and network-protection preferences
Get-MpPreference | Select-Object `
    MAPSReporting,
    CloudBlockLevel,
    CloudExtendedTimeout,
    EnableNetworkProtection,
    PUAProtection

# Optional hardening example — elevated lab/test device only
# Start with cloud protection + High block level; monitor compatibility.
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -CloudBlockLevel High
Set-MpPreference -CloudExtendedTimeout 50

# Audit network protection first; change to Enabled only after review.
Set-MpPreference -EnableNetworkProtection AuditMode
# After an approved audit period, the enforcing mode is:
# Set-MpPreference -EnableNetworkProtection Enabled
```

<b>Detailed walkthrough</b>

1. <b>Read preferences:</b> <code>Get-MpPreference</code> reads local Defender preference values. <code>MAPSReporting</code> indicates cloud-delivered protection reporting; <code>CloudBlockLevel</code> controls cloud block aggressiveness; <code>EnableNetworkProtection</code> reports network-protection mode; <code>PUAProtection</code> reports potentially unwanted application protection.
2. <b>Cloud protection:</b> <code>Set-MpPreference -MAPSReporting Advanced</code> enables Advanced cloud reporting; <code>-CloudBlockLevel High</code> selects High rather than the more aggressive ZeroTolerance setting; <code>-CloudExtendedTimeout 50</code> allows the maximum extended cloud scan wait documented for the setting.
3. <b>Network protection:</b> AuditMode records would-be blocks without enforcing them. After a compatibility/audit period and change approval, the commented command can switch to Enabled (block mode).
4. <b>Expected output:</b> Current preference values and command success/error. Local command success does not prove centrally managed effective state.
5. <b>Next:</b> Verify with <code>Get-MpPreference</code>, <code>Get-MpComputerStatus</code>, Defender Operational events and the Intune/Group Policy/security portal baseline.
6. <b>If a setting does not change:</b> Check Defender module/platform, tamper protection, elevated rights, OS support and central policy. Do not apply block mode or ZeroTolerance broadly without compatibility testing.

---

## 🔴 Red Team: Modern C2 Frameworks (Lab Only)

> For educational awareness — understanding attacker tools helps Blue Teams detect them.

### Sliver C2 — defensive awareness

```javascript
Sliver C2 Framework — Defender Awareness
─────────────────────────────────────────
Feature              | What to Detect
---------------------|------------------------------------------
HTTPS C2             | Unusual SSL certs, rare domains, beaconing
DNS tunneling        | High DNS query volume, long TXT records
WireGuard pivots     | Unusual UDP traffic on port 51820
Stager generation    | Shellcode injected into legit processes
```

<b>What does it do?</b> <b>Process:</b> The cmdlet reads Defender preference/status objects exposed on the endpoint. Returned values reflect local/managed configuration and may be affected by tamper protection, edition, platform version and central policy.

<b>Expected output:</b> Real-time protection, signature/update status, exclusions, ASR rule IDs/actions and related protection properties, depending on the cmdlet.

<b>Next:</b> Compare effective settings with the approved baseline and inspect Defender Operational events/central console telemetry. Treat exclusions as high-priority review items, not automatic proof of compromise.

<b>If unavailable:</b> Check Defender module/service, OS support, permissions and whether another endpoint security product or central management controls the setting.

### Blue Team: Triage Repeated Sliver/Havoc-Like Connections

```sql
// Repeated-connection triage. This finds frequency, not periodic timing.
DeviceNetworkEvents
| where Timestamp > ago(1h)
| summarize ConnectionCount = count(),
            FirstSeen = min(Timestamp),
            LastSeen = max(Timestamp)
    by DeviceName, InitiatingProcessFileName, RemoteIP, RemotePort
| where ConnectionCount > 10
| order by ConnectionCount desc
```

<b>Detailed walkthrough</b>

1. The query selects a log source and narrows records by event type, time range or field condition.
2. Windows Event Log or the SIEM evaluates the filters and returns matching records; later pipeline/query stages select fields, group records or display results.
3. <b>Expected output:</b> timestamps, event/provider, account/process/source fields and the event message or structured fields selected by the query.
4. <b>Next:</b> Open the full event, inspect its XML/structured fields, correlate nearby process/logon/network events and build a timeline. Validate the source host and time zone.
5. <b>If empty:</b> Confirm channel/table name, event provider, audit policy, Sysmon configuration, SIEM ingestion, field names, retention and time range. Remove one filter at a time to identify which condition excludes the event.

<b>Do not infer that an action did not happen from an empty query.</b> The event may not have been enabled, collected, retained or forwarded.

---

## 🧪 Lab — AI Threat Simulation (Authorized Lab Only)

### Lab Setup Requirements

- A supported Windows client VM with current updates and a clean snapshot
- Microsoft Sentinel (free trial or Azure student account)
- Sysmon with SwiftOnSecurity config
- Optional: Defender for Endpoint trial

### Lab 1 — Simulate and Detect Encoded PowerShell

```powershell
# RED: Simulate a harmless encoded command (disposable lab VM only)
$cmd = "Write-Host 'Simulated attacker payload'"
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
powershell.exe -EncodedCommand $encoded

# BLUE 1: Inspect script-block logging (decoded script content)
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
    StartTime = (Get-Date).AddMinutes(-15)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message |
    Format-List

# BLUE 2: Inspect process creation (look for -EncodedCommand in command line)
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
    StartTime = (Get-Date).AddMinutes(-15)
} -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match '(?i)EncodedCommand|powershell(\.exe)?' } |
    Select-Object TimeCreated, Id, Message |
    Format-List

# BLUE 3: If Sysmon Event 1 is configured, inspect process command lines there
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
    StartTime = (Get-Date).AddMinutes(-15)
} -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match '(?i)EncodedCommand|powershell(\.exe)?' } |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

<b>Detailed walkthrough</b>

1. <b>Build the harmless command:</b> <code>$cmd</code> stores a simple PowerShell statement that only prints text.
2. <b>Encode it:</b> <code>GetBytes(...Unicode...)</code> converts the text to UTF-16LE bytes, which is the encoding expected by Windows PowerShell's <code>-EncodedCommand</code> parameter. <code>ToBase64String</code> converts those bytes into a Base64 string.
3. <b>Execute the test:</b> <code>powershell.exe -EncodedCommand $encoded</code> starts a child PowerShell process and asks it to decode and run that command. The expected visible result is the text “Simulated attacker payload”.
4. <b>Check Event 4104:</b> This is Script Block Logging. It records script-block content processed by PowerShell when the policy is enabled. It is useful for seeing the decoded script content; it is not the most reliable place to search for the literal parent-process argument <code>-EncodedCommand</code>.
5. <b>Check Event 4688:</b> This records process creation in the Security log. To see command-line arguments, enable <b>Audit Process Creation</b> and <b>Include command line in process creation events</b>. The latter can expose sensitive command-line data, so protect log access.
6. <b>Check Sysmon Event 1:</b> If Sysmon ProcessCreate collection is enabled, it provides process image, command line, parent process and hashes. Correlate its ProcessGuid/ParentProcessGuid where available.

<b>Expected result:</b> Event 4104 should contain the harmless decoded script block if script-block logging was already enabled. Event 4688 or Sysmon Event 1 should show the PowerShell process and may show the <code>-EncodedCommand</code> argument if command-line collection is configured.

<b>If nothing appears:</b> First confirm the test command ran in the same VM; check the last 15 minutes/time zone; confirm the PowerShell Operational channel exists; check whether Script Block Logging is enabled; check Audit Process Creation and command-line inclusion; confirm Sysmon is installed and Event 1 is not filtered out. Do not conclude that no execution occurred simply because one log source is empty.

<b>Next step:</b> Correlate process start time, parent process, user, command line and decoded script content. Record the evidence and configuration gaps.

### Lab 2 — Sysmon: Detect Process Injection Patterns

```powershell
# Sysmon Event 8: a process created a thread in another process
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 8
    StartTime = (Get-Date).AddHours(-24)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message |
    Format-List

# Sysmon Event 10: one process opened another process
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 10
    StartTime = (Get-Date).AddHours(-24)
} -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match '(?i)lsass(\.exe)?' } |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

<b>Detailed walkthrough</b>

1. <code>Get-WinEvent -FilterHashtable</code> asks the Windows Event Log service for only the named Sysmon channel, event ID and time range. This is more efficient than reading the entire log and filtering afterward.
2. <b>Event 8 (CreateRemoteThread):</b> shows a source process creating a thread in a target process. Review source image, target image, StartAddress, StartModule and StartFunction. This is a strong investigation lead, not proof of malicious injection.
3. <b>Event 10 (ProcessAccess):</b> shows one process opening another process. The filter narrows the message to LSASS references, because access to LSASS can be relevant to credential-access investigations.
4. <b>Interpret the context:</b> identify source process path, signer, user, parent process, target process, granted access and whether the activity matches approved security/diagnostic software.
5. <b>Correlate:</b> compare nearby Sysmon Event 1 (process creation), Event 3 (network connection, if enabled), Event 7 (image load, if enabled) and Windows Security events.

<b>Expected result:</b> A list of matching events with timestamps and event details. A clean result may simply mean the event type was not generated, excluded by Sysmon configuration, outside the time range or unavailable because Sysmon is not installed.

<b>If no result:</b> Check the channel with <code>Get-WinEvent -ListLog '*Sysmon*'</code>; verify Sysmon service/configuration and event filters; expand the time window; remove the LSASS text filter to inspect all Event 10 records. Event 10 can be noisy, so investigate only relevant source/target pairs.

<b>Next step:</b> Validate the process pair and access rights, then correlate surrounding activity. Do not label every Event 8 or LSASS Event 10 as an attack.

---

## 🏋️ Hardening Windows Against AI-Era Threats

```powershell
# 1. Read currently configured ASR rule IDs and action modes.
$p = Get-MpPreference
$ids = @($p.AttackSurfaceReductionRules_Ids)
$actions = @($p.AttackSurfaceReductionRules_Actions)
$count = [Math]::Min($ids.Count, $actions.Count)
$ruleRows = @()
if ($count -gt 0) {
    $ruleRows = for ($i = 0; $i -lt $count; $i++) {
        [PSCustomObject]@{ RuleId = $ids[$i]; Action = $actions[$i] }
    }
}
if ($ruleRows.Count -gt 0) {
    $ruleRows | Format-Table -AutoSize
} else {
    Write-Host 'No locally exposed ASR rule pairs were returned.'
}

# 2. Optional lab test: add two ASR rules in AUDIT mode (not block mode).
# Run elevated in a disposable VM; check central policy before changing settings.
Add-MpPreference -AttackSurfaceReductionRules_Ids @(
    'd4f940ab-401b-4efc-aadc-ad5f3c50688a',
    '9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2'
) -AttackSurfaceReductionRules_Actions @('AuditMode','AuditMode')

# 3. Review Windows LAPS Operational events; this does not retrieve passwords.
Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 20 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, LevelDisplayName, Message

# 4. Review Smart App Control in Windows Security (supported Windows 11 devices).
# Settings > Privacy & Security > Windows Security > App & Browser Control

# 5. Read the configured vulnerable-driver blocklist value, if present.
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\CI\Config' -Name VulnerableDriverBlocklistEnable -ErrorAction SilentlyContinue
```

<b>Detailed walkthrough</b>

1. <b>Read ASR configuration:</b> <code>Get-MpPreference</code> returns Defender preferences. The script converts the rule/action collections to arrays, calculates the shorter length and pairs each GUID with its corresponding action. The <code>if</code> prevents an invalid <code>0..-1</code> loop when no rules are returned.
2. <b>Audit-mode lab example:</b> <code>Add-MpPreference</code> adds the two selected rules without replacing other rule settings. Audit mode records when a rule would have blocked an action but does not enforce the block. The first GUID blocks Office applications from creating child processes; the second blocks credential stealing from LSASS. Confirm current rule documentation and central policy before applying.
3. <b>LAPS event review:</b> Reads recent Windows LAPS Operational events. This is not LAPS enablement and does not retrieve a managed password. LAPS requires supported OS, directory configuration, policy and correctly scoped password-read permissions.
4. <b>Smart App Control:</b> This is a Windows 11 feature with device and installation-state requirements. Review its state in Windows Security; the comment is a navigation path, not an enablement command.
5. <b>Driver blocklist:</b> Reads a configured registry value if present. A missing value or value of 1 alone does not prove effective enforcement on every Windows release.

<b>Expected output:</b> Existing ASR GUID/action pairs, relevant LAPS events and the driver-blocklist registry value if available.

<b>Next:</b> Compare effective settings with the approved baseline and central Intune/Group Policy policy. Review Defender Operational events for ASR audit/block events and validate LAPS permissions with the directory administrator.

<b>If no output:</b> Check Defender module/service, privileges, log-channel availability, OS support and central management. Do not use <code>Get-LapsAADPassword</code> as an enablement check; it retrieves a managed password and requires explicit read permission.

<b>Safety:</b> Audit mode first. Do not switch to block mode or change security baselines without change approval and compatibility testing.

---

## ❓ Module 19 Quiz

<b>Q1:</b> What makes AI-generated phishing harder to detect than traditional phishing?

> AI phishing is hyper-personalized using OSINT, grammatically perfect, and can simulate ongoing conversations — rendering template and grammar-based email filters ineffective.

<b>Q2:</b> Which Sysmon event is commonly used to investigate process access to LSASS?

> Event ID 10 (ProcessAccess). Review source process, target process (LSASS), granted access, call trace and user context. Event 10 is a lead; correlate with process ancestry and endpoint protection telemetry.

<b>Q3:</b> What is Smart App Control and why does it matter for AI-era malware?

> A Windows 11 application-control feature that uses Microsoft's reputation and security intelligence to help block untrusted applications on supported devices. It is not a guarantee that every unsigned or malicious application is blocked, and availability depends on device/installation state.

<b>Q4:</b> Should a detection rule identify compromise only because a known C2 framework name appears?

> No. Tool names and popularity change, and legitimate testing tools can appear in authorised environments. Detect behaviour and context: process ancestry, command line, network patterns, persistence, identity and endpoint telemetry.

---

## ✅ Module 19 Summary

- AI can accelerate reconnaissance, social engineering and code generation; it does not remove the need for evidence-based investigation.
- Security analytics and AI-assisted tools can help triage telemetry, but detections still require validation against raw events and endpoint context.
- KQL can help hunt network, process and identity activity when the relevant data is ingested.
- ASR, Smart App Control, Windows LAPS, Credential Guard and application control are controls to evaluate against the device's OS support, compatibility and organisational baseline—not a universal one-size-fits-all baseline.
- Defenders must think like AI-augmented attackers to stay ahead

> <b>Next:</b> Review the supplementary deep dives, then complete Module 23 — Final SOC Lab Capstone.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 20 — PERSISTENCE TECHNIQUES — COMPLETE DEEP GUIDE</summary>

<b>Use cases:</b> Detailed reference for detecting and auditing registry, startup, task, service, WMI and DLL-related persistence indicators.

> <b>Why this supplement is retained:</b> The source division contains a second, more detailed version of this topic. This material is preserved so no source commands, scripts, comments or examples are lost. Compare overlapping procedures with the main module and use the clearer/corrected explanation as the primary study path.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team (awareness) + Blue Team (detection) \| <b>Course:</b> Windows Cybersecurity

> ⚠️ <b>Lab environments ONLY. For educational and defense awareness purposes.</b>

---

## 🎯 What You Will Learn

- 8+ Windows persistence mechanisms with full detail
- Red Team: How each technique is implemented
- Blue Team: How to detect and remediate each one
- Sysmon event IDs for each mechanism
- Full persistence sweep automation

---

## 📍 Persistence Technique 1: Registry Run Keys

### Red Team Implementation

```shell
REM User-level (no admin)
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "LegitService" /t REG_SZ /d "C:\Temp\malware.exe" /f

REM System-level (admin required)
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "SystemHelper" /t REG_SZ /d "C:\Windows\Temp\svc.exe" /f
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

### Blue Team Detection

```powershell
# Detect non-standard Run key entries
@('HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run') | ForEach-Object {
    $key = $_
    Get-ItemProperty $key -EA SilentlyContinue | Select-Object * -ExcludeProperty PS* |
    Get-Member -MemberType NoteProperty | ForEach-Object {
        $val = (Get-ItemProperty $key).$($_.Name)
        $exe = $val -split '"?' -replace '^\s+','' | Select-Object -First 1
        $signed = (Get-AuthenticodeSignature $exe -EA SilentlyContinue).Status
        [PSCustomObject]@{ Key=$key.Split('\')[-2]; Name=$_.Name; Value=$val; Signed=$signed }
    }
} | Format-Table -AutoSize
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## 📍 Persistence Technique 2: Startup Folder

```powershell
# Red Team: Drop shortcut in startup folder
$startup = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup"
$wsh = New-Object -ComObject WScript.Shell
$shortcut = $wsh.CreateShortcut("$startup\UpdateService.lnk")
$shortcut.TargetPath = "$env:windir\System32\notepad.exe"
$shortcut.Save()

# Blue Team: Detect
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup" -Force
Get-ChildItem 'C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup' -Force
```

<b>Detailed walkthrough</b>

1. <b>Red Team lab simulation:</b> The script obtains the current user's Startup folder, creates a Windows Script Host shortcut object, sets its target to the harmless Notepad executable and saves the shortcut. At the next interactive logon, Windows may launch that target.
2. <b>Blue Team enumeration:</b> The two <code>Get-ChildItem</code> commands list the current-user and all-users Startup folders, including hidden entries.
3. <b>Expected output:</b> A <code>.lnk</code> file named <code>UpdateService.lnk</code> in the current-user Startup folder and a listing that shows it. This demonstrates a persistence location; it is not malware by itself.
4. <b>Next:</b> Resolve the shortcut target, inspect signer/hash, folder/target ACLs and correlate with process-creation events at logon.
5. <b>Cleanup:</b> Remove only the lab-created shortcut after preserving the test evidence. Confirm the exact path before deletion.

<b>If it does not appear/run:</b> Check that the current-user Startup path exists, that the shortcut was saved, and that the test is performed at an interactive logon. Policy or startup management may affect execution.

---

## 📍 Persistence Technique 3: Scheduled Tasks

```shell
REM Red Team: Create stealthy scheduled task
schtasks /create /tn "\Microsoft\Windows\UpdateOrchestrator\Reboot" ^  
  /tr "C:\Temp\payload.exe" /sc onlogon /ru SYSTEM /f

REM Query all tasks
schtasks /query /fo CSV /v > C:\all_tasks.csv

REM Blue Team: Find suspicious tasks
schtasks /query /fo LIST /v | findstr /i /C:"Task To Run" /C:"Temp" /C:"AppData"
```

<b>Detailed walkthrough</b>

- <b>Create/register:</b> Task Scheduler stores a task definition containing trigger, action, principal and run level. A task may run at logon, startup, a schedule or an event trigger.
- <b>Inspect:</b> Enumeration reads the task's action, arguments, trigger, author and run-as identity. A task name alone does not show whether it is suspicious.
- <b>Expected output:</b> Task path/name, state, trigger, action executable/arguments and principal.
- <b>Next:</b> Verify the binary/script exists, inspect its signature and ACL, check who can modify the task and correlate task creation/update events (for example, Security 4698 when auditing is enabled).
- <b>If missing/no output:</b> Check task path, hidden tasks, permissions and whether the task is registered on this host. Remove only a lab task you created and record cleanup.

```powershell
# PowerShell: Comprehensive task auditor
Get-ScheduledTask | Where-Object { $_.State -ne 'Disabled' } | ForEach-Object {
    $task   = $_
    $action = $task.Actions | Select-Object -First 1
    $trigger = $task.Triggers | Select-Object -First 1
    [PSCustomObject]@{
        Name     = $task.TaskName
        Execute  = $action.Execute
        Args     = $action.Arguments
        Trigger  = $trigger.GetType().Name
        RunLevel = $task.Principal.RunLevel
        Risky    = $action.Execute -like '*Temp*' -or $action.Execute -like '*AppData*' -or
                   $action.Execute -like '*Public*' -or $action.Execute -like '*Downloads*'
    }
} | Where-Object { $_.Risky } | Format-Table -AutoSize
```

<b>Process:</b> <code>Get-ScheduledTask</code> returns registered tasks. The pipeline excludes disabled tasks, captures each task's first action and selected principal/state fields, then filters for executable paths containing <code>Temp</code>, <code>AppData</code> or <code>Downloads</code>.

<b>Expected output:</b> Tasks whose first action path matches those strings. It does not inspect every action, task ACL or every possible persistence location.

<b>Next:</b> Review all actions/arguments, triggers, principal/run level, task permissions and target-file/parent-folder ACL. Verify publisher/hash and correlate task creation/update events.

<b>If no output:</b> It may mean no paths matched the narrow filter, not that no suspicious tasks exist. Enumerate all tasks and inspect their full action lists; check module/permissions.

---

## 📍 Persistence Technique 4: Windows Services

```shell
REM Red Team: Create malicious service
sc create MalSvc binPath= "C:\Temp\svc.exe" start= auto DisplayName= "Windows Helper Service"
sc description MalSvc "Provides system optimization services"
sc start MalSvc

REM Blue Team: Find non-standard services
sc query type= all state= all | findstr "SERVICE_NAME"
powershell -NoProfile -Command "Get-CimInstance Win32_Service | Select-Object Name,PathName,StartMode"
```

<b>Detailed walkthrough</b>

- <b>Query:</b> Reads the Service Control Manager database for service name, state, start mode, executable path and run-as identity.
- <b>State change:</b> Start/stop sends a control request to the service; create/delete/configuration commands alter the host and usually require administrative rights.
- <b>Expected output:</b> Service state/configuration or a success/error status. A service can host multiple processes or share a process with other services.
- <b>Next:</b> Map service name → PID → executable path → service account → service DACL → binary and parent-directory ACLs → dependencies and logs.
- <b>If not found/access denied:</b> Check exact service name (not display name), permissions and whether the service is installed. Do not treat the inability to query as proof of a weak service.

```powershell
# Comprehensive service audit
Get-CimInstance Win32_Service | ForEach-Object {
    [PSCustomObject]@{
        Name        = $_.Name
        DisplayName = $_.DisplayName
        Path        = $_.PathName
        StartMode   = $_.StartMode
        State       = $_.State
        StartAs     = $_.StartName
        Suspicious  = $_.PathName -and (
            $_.PathName -notlike '*\Windows\*' -and
            $_.PathName -notlike '*\Program Files*' -and
            $_.PathName -notlike '*\Program Files (x86)*'
        )
    }
} | Where-Object { $_.Suspicious } | Format-Table Name, Path, StartMode, State, StartAs -AutoSize
```

<b>What does it do?</b> <b>Process:</b> Windows queries the Service Control Manager for installed service records and selected configuration fields.

<b>Expected output:</b> Service name/display name, state, start mode, binary path and service account. Shared-process services can have the same PID; not every service has a separate executable.

<b>Next:</b> For an unusual service, verify publisher/version, map service to PID, inspect service DACL, binary/parent-folder ACL, dependencies and recent installation/state-change events.

<b>If a service is missing:</b> Confirm the exact service name and host; the service may be disabled, removed or not installed on that Windows edition.

---

## 📍 Persistence Technique 5: WMI Event Subscriptions

```powershell
# LAB ONLY: WMI permanent event subscription demonstration.
# Trigger: a Notepad process starts. Consumer: launch Calculator (harmless demo).
# Run only in a disposable VM with a snapshot; this writes to the WMI repository.

# 1. Create the event filter (WHEN the trigger occurs).
$filter = New-CimInstance -Namespace root\subscription -ClassName __EventFilter -Property @{
    Name = 'LabProcessStartFilter'
    EventNamespace = 'root\cimv2'
    QueryLanguage = 'WQL'
    Query = 'SELECT * FROM Win32_ProcessStartTrace WHERE ProcessName="notepad.exe"'
}

# 2. Create the event consumer (WHAT action to request).
$consumer = New-CimInstance -Namespace root\subscription -ClassName CommandLineEventConsumer -Property @{
    Name = 'LabProcessStartConsumer'
    CommandLineTemplate = "$env:windir\System32\calc.exe"
}

# 3. Bind the filter and consumer (connect WHEN to WHAT).
$binding = New-CimInstance -Namespace root\subscription -ClassName __FilterToConsumerBinding -Property @{
    Filter = $filter
    Consumer = $consumer
}

# 4. Blue Team: inventory the subscription objects.
Get-CimInstance -Namespace root\subscription -ClassName __EventFilter |
    Select-Object Name, EventNamespace, QueryLanguage, Query | Format-Table -Wrap
Get-CimInstance -Namespace root\subscription -ClassName CommandLineEventConsumer |
    Select-Object Name, CommandLineTemplate | Format-Table -Wrap
Get-CimInstance -Namespace root\subscription -ClassName ActiveScriptEventConsumer |
    Select-Object Name, ScriptingEngine, ScriptText | Format-Table -Wrap
Get-CimInstance -Namespace root\subscription -ClassName __FilterToConsumerBinding |
    Select-Object Filter, Consumer | Format-List

# 5. Cleanup in the same session: remove binding FIRST, then consumer and filter.
if ($binding) { Remove-CimInstance -InputObject $binding }
if ($consumer) { Remove-CimInstance -InputObject $consumer }
if ($filter) { Remove-CimInstance -InputObject $filter }
```

<b>Detailed walkthrough</b>

1. <b>Filter (WHEN):</b> <code>New-CimInstance</code> creates an <code>__EventFilter</code> in <code>root\subscription</code>. Its WQL query watches process-start events in <code>root\cimv2</code> and matches Notepad.
2. <b>Consumer (WHAT):</b> Creates a <code>CommandLineEventConsumer</code> that launches Calculator when the filter matches. This is a harmless demonstration action, not a payload.
3. <b>Binding (CONNECT):</b> Creates the association between the filter and consumer. Without the binding, the filter and consumer are not connected as a permanent subscription.
4. <b>Expected output:</b> Three CIM instances are created and appear in the inventory queries. Starting Notepad in the disposable VM should trigger Calculator if the subscription is valid and policy permits it.
5. <b>Next:</b> Verify the filter, consumer and binding names; inspect WMI-Activity Operational events and process-creation telemetry. Preserve the evidence before cleanup.
6. <b>Cleanup:</b> Remove the binding first, then the consumer and filter. Verify that all three objects are gone.

<b>If creation fails:</b> Check elevated permissions, namespace/class availability, WQL syntax, CIM provider support and whether an object with the same name already exists. Use <code>Get-CimClass</code> to inspect class properties; do not switch to legacy WMI v1 cmdlets in PowerShell 7.

<b>Security note:</b> Permanent WMI subscriptions are a persistence mechanism. Keep this test isolated and remove every created object before restoring the VM snapshot.

---

## 📍 Persistence Technique 6: DLL Hijacking

```javascript
DLL Search Order for Persistence:
1. App's own directory          ← PLANT HERE!
2. C:\Windows\System32
3. C:\Windows\System
4. C:\Windows
5. Current directory
6. Directories in %PATH%

Example: If app.exe in C:\Program Files\App\ uses version.dll,
         place malicious version.dll in C:\Program Files\App\
         → App loads malware on every start!
```

<b>How to read the diagram:</b> A DLL hijack requires a target process to search a location an untrusted user can modify and then load the attacker-controlled library. Verify the actual load path with Process Monitor or configured Sysmon image-load events; inspect ACLs, signature and process identity.

```shell
REM Find DLL hijacking opportunities (Blue Team diagnostic)
REM Look for applications loading DLLs from their own dir
REM Use Process Monitor and filter for: Result = NAME NOT FOUND AND Path ends with .dll
```

<b>How to use the diagnostic note:</b> Process Monitor's <code>NAME NOT FOUND</code> result can reveal a failed DLL lookup, but it does not prove hijacking. Correlate the application launch, actual subsequent DLL load, search path, user-writable directory and process identity. Confirm with image-load telemetry and file signature/ACL review.

---

## 🕵️ Complete Persistence Hunt Script

```powershell
function Complete-PersistenceHunt {
    $results = [System.Collections.ArrayList]::new()
    Write-Host '`n' + '='*55 -ForegroundColor Red
    Write-Host '  COMPLETE PERSISTENCE HUNT  ' -ForegroundColor Red
    Write-Host '='*55 + '`n' -ForegroundColor Red

    # 1. Registry
    '==[1] REGISTRY RUN KEYS==' | Write-Host -ForegroundColor Cyan
    @(
        'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
        'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce',
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
    ) | ForEach-Object {
        $key = $_
        try {
            $v = Get-ItemProperty $key -EA Stop
            $v.PSObject.Properties | Where-Object Name -notlike 'PS*' | ForEach-Object {
                Write-Host "  [RUN] $($_.Name) = $($_.Value)" -ForegroundColor Yellow
                [void]$results.Add("RUN KEY: $($_.Name) = $($_.Value)")
            }
        } catch {}
    }

    # 2. Startup folders
    '`n==[2] STARTUP FOLDERS==' | Write-Host -ForegroundColor Cyan
    @(
        "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup",
        'C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup'
    ) | ForEach-Object {
        Get-ChildItem $_ -Force -EA SilentlyContinue | ForEach-Object {
            Write-Host "  [STARTUP] $($_.FullName)" -ForegroundColor Yellow
            [void]$results.Add("STARTUP: $($_.FullName)")
        }
    }

    # 3. Scheduled tasks
    '`n==[3] SUSPICIOUS SCHEDULED TASKS==' | Write-Host -ForegroundColor Cyan
    Get-ScheduledTask | Where-Object { $_.State -ne 'Disabled' } | ForEach-Object {
        $a = $_.Actions | Select-Object -First 1
        if ($a.Execute -like '*Temp*' -or $a.Execute -like '*AppData*') {
            Write-Host "  [TASK] $($_.TaskName) -> $($a.Execute)" -ForegroundColor Red
            [void]$results.Add("TASK: $($_.TaskName) -> $($a.Execute)")
        }
    }

    # 4. Services
    '`n==[4] NON-STANDARD SERVICES==' | Write-Host -ForegroundColor Cyan
    Get-CimInstance Win32_Service | Where-Object {
        $_.PathName -and $_.PathName -notlike '*\Windows\*' -and
        $_.PathName -notlike '*\Program Files*'
    } | ForEach-Object {
        Write-Host "  [SVC] $($_.Name): $($_.PathName)" -ForegroundColor Yellow
        [void]$results.Add("SERVICE: $($_.Name) -> $($_.PathName)")
    }

    # 5. WMI
    '`n==[5] WMI SUBSCRIPTIONS==' | Write-Host -ForegroundColor Cyan
    $wmif = Get-CimInstance -Namespace root\subscription -Class __EventFilter -EA SilentlyContinue
    if ($wmif) {
        Write-Host "  WMI Filters: $($wmif.Count) found!" -ForegroundColor Red
        $wmif | ForEach-Object { [void]$results.Add("WMI: $($_.Name)") }
    } else { Write-Host '  No WMI filters' -ForegroundColor Green }

    # 6. IFEO
    '`n==[6] IFEO DEBUGGER HIJACKS==' | Write-Host -ForegroundColor Cyan
    Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options' -EA SilentlyContinue |
        ForEach-Object {
            $d = (Get-ItemProperty $_.PsPath -EA SilentlyContinue).Debugger
            if ($d) {
                Write-Host "  [IFEO] $($_.PSChildName) -> $d" -ForegroundColor Red
                [void]$results.Add("IFEO: $($_.PSChildName) -> $d")
            }
        }

    Write-Host '`n==[RESULTS SUMMARY]==' -ForegroundColor Green
    Write-Host "Total persistence indicators found: $($results.Count)"
    $results | Export-Csv 'C:\PersistenceReport.csv' -NoTypeInformation
    Write-Host 'Report: C:\PersistenceReport.csv' -ForegroundColor Green
}

Complete-PersistenceHunt
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## ❓ Module 12 Quiz

<b>Q1: Which persistence technique requires no admin rights at all?</b>

> Registry Run keys under HKCU and the user's Startup folder (<code>%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup</code>) both require no admin rights. Any standard user or malware running as that user can use them.

<b>Q2: Why is WMI persistence the stealthiest mechanism?</b>

> WMI persistence is stored in the WMI repository (a binary database, not a file), not in registry Run keys or startup folders. Standard persistence scanners won't find it. It requires no files on disk (scriptable consumers), survives reboots, and only appears in Sysmon Events 19/20/21 or direct WMI namespace queries.

<b>Q3: How does DLL hijacking differ from DLL injection?</b>

> Hijacking exploits Windows' DLL search order — the malicious DLL already exists on disk in a path Windows searches before the legitimate location. Injection actively forces a running process to load a DLL using Windows API calls (CreateRemoteThread + LoadLibrary). Hijacking is passive and more persistent; injection is active and targets running processes.

---

## ✅ Module Summary

- 6+ persistence techniques exist — attackers use multiple simultaneously
- Run keys (no admin), Startup folder (no admin), Tasks/Services/WMI (admin)
- WMI = stealthiest: no disk files, survives reboots, Sysmon 19-21 only evidence
- Always run the complete hunt script during incident response
- After removing one persistence mechanism, always scan ALL others

> ➡️ <b>Next Module:</b> Privilege Escalation

</details>

<details>
<summary>SUPPLEMENTARY MODULE 21 — WINDOWS INTERNALS FOR SECURITY — SUPPLEMENTARY NOTES</summary>

<b>Use cases:</b> Additional process/DLL/token inspection examples and Sysinternals workflows; use this to deepen Module 11.

> <b>Why this supplement is retained:</b> The source division contains a second, more detailed version of this topic. This material is preserved so no source commands, scripts, comments or examples are lost. Compare overlapping procedures with the main module and use the clearer/corrected explanation as the primary study path.

> <b>Level:</b> Advanced \| <b>Track:</b> Red Team + Blue Team

---

## 🧠 DLLs (Dynamic Link Libraries)

DLLs are shared code libraries loaded into processes at runtime.

### Real-World Analogy

> DLLs are like <b>shared kitchen appliances in an apartment building</b> — a blender (DLL) shared by multiple residents (processes). Each resident uses it without owning their own copy.

### Security Context

```javascript
DLL Security Issues:
├─ DLL Hijacking: Process looks for DLL in wrong location → attacker plants malicious DLL
├─ DLL Injection: Attacker forces DLL into legitimate process memory
├─ Reflective DLL Loading: DLL loaded from memory, never touches disk (fileless!)
└─ DLL Side-Loading: Legitimate app + malicious DLL with same name
```

<b>How to read the diagram:</b> Security context combines identity, groups, privileges, integrity and logon/session information used during access checks. When permission results are unexpected, compare the process token and target object's ACL rather than relying on the username alone.

```powershell
# List DLLs loaded by a process
Get-Process -Name "notepad" | Select -ExpandProperty Modules | Select ModuleName, FileName

# Find unsigned DLLs (suspicious)
Get-Process | ForEach-Object {
    $proc = $_
    $_.Modules | ForEach-Object {
        $sig = Get-AuthenticodeSignature $_.FileName -ErrorAction SilentlyContinue
        if ($sig.Status -ne 'Valid' -and $_.FileName -like "*.dll") {
            [PSCustomObject]@{
                Process = $proc.Name
                DLL = $_.FileName
                SignatureStatus = $sig.Status
            }
        }
    }
} | Where-Object {$_.DLL -like "*Temp*" -or $_.DLL -like "*AppData*"}
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## 🔑 Security Tokens

Every process and thread has a <b>security token</b> containing:

- User SID (who you are)
- Group SIDs (what groups you belong to)
- Privileges (what you can do)
- Integrity level (trust level)

### Integrity Levels

```javascript
Integrity Level   | What runs there
────────────────────────────────────────────────
System            | SYSTEM processes, kernel
High              | Administrator processes (elevated)
Medium            | Standard user processes (default)
Low               | Protected processes (IE Enhanced Mode)
Untrusted         | Highly restricted
```

<b>How to use this block:</b> Integrity levels (Low, Medium, High, System) influence write access between processes/objects. They are separate from group membership and privileges. Compare the process integrity label with the target object's label and ACL; an Administrator account may still run a Medium-integrity process.

```powershell
# Check integrity level of running processes
Get-CimInstance Win32_Process | ForEach-Object {
    $proc = Get-Process -Id $_.ProcessId -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Name = $_.Name
        PID = $_.ProcessId
        CommandLine = $_.CommandLine
    }
} | Format-Table
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## 🔍 Sysinternals Tools

### Process Explorer

- Enhanced task manager showing process trees, DLLs, handles
- Run as admin to see all processes
- Check against VirusTotal (right-click → Check VirusTotal)

### Process Monitor (Procmon)

- Real-time file, registry, network activity monitoring
- Filter by process name, operation type
- Essential for malware analysis

### Autoruns

- Shows everything that starts automatically
- Highlights unsigned entries in yellow
- Red = missing file (broken persistence)

```shell
REM Download Sysinternals Suite
REM https://learn.microsoft.com/en-us/sysinternals/

REM Use via command line
psexec.exe \\remotepc cmd      REM Remote shell
handle.exe -p processname      REM Show process handles
listdlls.exe processname       REM List DLLs
strings.exe malware.exe        REM Extract strings from binary
```

<b>How to use this block:</b> Autoruns inventories Windows auto-start extension points (logon entries, services, tasks, drivers and more). Review entry location, publisher/signature, image path, command line, user context and file ACL. Verify remaining entries rather than assuming they are malicious.

---

## 🧪 Lab — Analyze Running Processes

```powershell
# Comprehensive process integrity analyzer
function Invoke-ProcessAudit {
    Write-Host "=== Process Security Audit ==" -ForegroundColor Cyan

    Get-CimInstance Win32_Process | ForEach-Object {
        [PSCustomObject]@{
            PID = $_.ProcessId
            Name = $_.Name
            PPID = $_.ParentProcessId
            Path = $_.ExecutablePath
            CommandLine = $_.CommandLine
            Owner = $_.GetOwner().User
        }
    } | Where-Object {
        # Flag suspicious indicators
        $_.Path -like "*Temp*" -or
        $_.Path -like "*AppData*" -or
        ($_.Name -like "svchost*" -and $_.Path -notlike "*System32*") -or
        $_.Path -eq $null
    } | Format-Table PID, Name, Path, Owner -AutoSize
}

Invoke-ProcessAudit
```

<b>Detailed walkthrough</b>

- Windows enumerates current process objects and returns identifiers and available metadata such as image name, PID, parent PID, owner, path and command line.
- <b>Expected output:</b> One row/object per process. Some properties may be blank or inaccessible without elevated rights; short-lived processes may exit before collection.
- <b>Next:</b> For an unusual process, verify full path, signature/hash, parent process, user/integrity context, loaded modules, network connections and recent process-creation events.
- <b>If a process is absent:</b> Check timing, permissions and whether the process exited. Use Security 4688 or Sysmon Event 1 for historical process creation if configured.

---

## ❓ Module 11 Quiz

<b>Q1:</b> What is DLL hijacking?

> When a process searches for a DLL and an attacker places a malicious DLL with the same name in a directory that the process searches before the legitimate location. The process loads the malicious DLL instead.

<b>Q2:</b> What Sysinternals tool shows everything that starts automatically and highlights suspicious entries?

> Autoruns — it shows all autostart locations and highlights unsigned entries, making it essential for persistence detection.

---

## ✅ Module 11 Summary

- DLLs are shared code libraries — hijacking and injection are major attack vectors
- Security tokens control what a process can do — token theft enables privilege escalation
- Integrity levels enforce trust separation between processes
- Sysinternals (Process Explorer, Procmon, Autoruns) are essential SOC tools
- Always verify process paths — legitimate Windows processes have known, standard locations

> ➡️ <b>Next Module:</b> Persistence Techniques

</details>

<details>
<summary>SUPPLEMENTARY MODULE 22 — WINDOWS REGISTRY — DEEP SECURITY GUIDE</summary>

<b>Use cases:</b> Expanded registry query, permission and startup-location review for investigation and hardening.

> <b>Why this supplement is retained:</b> The source division contains a second, more detailed version of this topic. This material is preserved so no source commands, scripts, comments or examples are lost. Compare overlapping procedures with the main module and use the clearer/corrected explanation as the primary study path.

> <b>Level:</b> Intermediate \| <b>Track:</b> Red Team + Blue Team \| <b>Course:</b> Windows Cybersecurity

---

## 🎯 What You Will Learn

- Complete registry hive structure with security context
- All major attacker persistence locations
- Registry-based credential storage locations
- Full detection and hardening guide
- CMD + PowerShell commands

---

## 🏗️ Complete Registry Structure

```javascript
REGISTRY ROOT HIVES
├─ HKEY_LOCAL_MACHINE (HKLM)          Physical file: SYSTEM, SAM, SECURITY, SOFTWARE
│   ├─ SAM          ← Password hashes for local accounts
│   ├─ SECURITY     ← LSA secrets, cached domain credentials
│   ├─ SOFTWARE     ← Installed software, machine-wide settings
│   └─ SYSTEM       ← Device drivers, services, boot config
├─ HKEY_CURRENT_USER (HKCU)           Physical file: NTUSER.DAT (per user)
├─ HKEY_USERS (HKU)                   All user profile hives
├─ HKEY_CLASSES_ROOT (HKCR)           File associations + COM registration
└─ HKEY_CURRENT_CONFIG (HKCC)         Current hardware profile
```

<b>How to read the diagram:</b> Identify the correct hive, key and value. Distinguish per-user from machine-wide settings and note 32-bit/64-bit registry views. Record value name, type and data; a key's presence does not prove the related feature is enabled or active.

---

## 💻 Essential Registry Commands

```shell
REM ===== QUERYING =====
reg query HKLM\SOFTWARE                              REM List keys
reg query HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run  REM Run keys
reg query HKLM /s /f "password"                       REM Search ALL for 'password'
reg query HKCU /s /f "password"
reg query HKLM /s /f "VNC"                            REM Search for VNC creds

REM ===== ADDING =====
reg add "HKCU\SOFTWARE\TestKey" /v MyValue /t REG_SZ /d "MyData" /f

REM ===== DELETING =====
reg delete "HKCU\SOFTWARE\TestKey" /f

REM ===== BACKUP / RESTORE =====
reg export HKLM C:\backup_hklm.reg          REM Full HKLM backup
reg export "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" C:\run_backup.reg
reg import C:\run_backup.reg
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

```powershell
# ===== QUERY =====
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
Get-Item 'HKLM:\SYSTEM\CurrentControlSet\Services'

# Search registry for keywords (attacker technique)
Get-ChildItem -Path 'HKCU:' -Recurse -ErrorAction SilentlyContinue |
  Get-ItemProperty -ErrorAction SilentlyContinue |
  Where-Object { $_ -like '*password*' }

# ===== ADD VALUE =====
New-ItemProperty -Path 'HKCU:\SOFTWARE\TestKey' -Name 'TestVal' -Value 'TestData' -PropertyType String -Force

# ===== REMOVE =====
Remove-ItemProperty -Path 'HKCU:\SOFTWARE\TestKey' -Name 'TestVal'
Remove-Item -Path 'HKCU:\SOFTWARE\TestKey' -Recurse -Force

# ===== MONITOR CHANGES (Blue Team) =====
$watcher = New-Object System.Management.ManagementEventWatcher
$watcher.Query = "SELECT * FROM RegistryValueChangeEvent WHERE Hive='HKEY_LOCAL_MACHINE' AND KeyPath='SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run'"
$watcher.Start()
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## 🔥 All Attacker-Favored Registry Locations

### Persistence — Run Keys

```javascript
[USER LEVEL — No admin needed]
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServices

[SYSTEM LEVEL — Admin required]
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run
```

<b>How to use this block:</b> Inspect common Run/RunOnce locations in HKCU and HKLM, including 32-bit/64-bit views where relevant. For each value, capture name, type, data, target file, signer/hash, write permissions and owner. If a value points to a missing file, preserve the reference and investigate before removing it.

### Persistence — Winlogon

```javascript
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
  Userinit   = C:\Windows\system32\userinit.exe,   [LEGITIMATE]
  Shell      = explorer.exe                         [LEGITIMATE]

  ATTACK: Userinit = C:\Windows\system32\userinit.exe,C:\Temp\backdoor.exe
  ATTACK: Shell    = explorer.exe,C:\malware\shell.exe
```

<b>How to use this block:</b> Winlogon values affect interactive logon components and are security-sensitive. Compare Shell/Userinit and related values with the baseline for that OS build; record registry view/data, verify referenced binaries and ACLs, and correlate changes with registry auditing/Sysmon. Do not change these values on production endpoints.

### Persistence — Image File Execution Options

```javascript
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options
  ATTACK: \notepad.exe → Debugger = C:\Temp\malware.exe
  Effect: Every time notepad.exe runs, malware runs instead!
```

<b>How to read the diagram:</b> Image File Execution Options (IFEO) can influence how a named executable starts. Review the exact image-name subkey, values such as debugger settings, write permissions and modifying process. Validate legitimate debugging/monitoring software before classifying as persistence.

### Credential Storage

```javascript
HKLM\SAM\SAM\Domains\Account\Users   ← Password hashes (requires SYSTEM)
HKLM\SECURITY\Policy\Secrets          ← LSA secrets, service account passwords
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\DefaultPassword  ← AutoLogon!

Check AutoLogon credentials:
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultPassword
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultUserName
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## 🛡️ Red Team: Add Persistence

```shell
REM ⚠️ Lab VM only!
REM Create fake batch script
echo @echo off > C:\Temp\update.bat
echo echo Running update... >> C:\Temp\update.bat

REM Add to Run key
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "WindowsUpdateHelper" /t REG_SZ /d "C:\Temp\update.bat" /f

REM Verify
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

REM Cleanup!
reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "WindowsUpdateHelper" /f
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🛡️ Blue Team: Full Registry Persistence Detector

```powershell
function Invoke-RegistryPersistenceDetector {
    Write-Host '=== REGISTRY PERSISTENCE SCANNER ===' -ForegroundColor Red

    # All persistence key locations
    $locations = @{
        'HKCU Run'        = 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
        'HKCU RunOnce'    = 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
        'HKLM Run'        = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
        'HKLM RunOnce'    = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
        'HKLM Run WOW64'  = 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run'
    }

    foreach ($name in $locations.Keys) {
        Write-Host "`n[$name]" -ForegroundColor Yellow
        try {
            $props = Get-ItemProperty $locations[$name] -EA Stop
            $props.PSObject.Properties | Where-Object { $_.Name -notlike 'PS*' } | ForEach-Object {
                $filePath = $_.Value -replace '"', '' -split ' ' | Select-Object -First 1
                $exists   = Test-Path $filePath -EA SilentlyContinue
                $signed   = if ($exists) { (Get-AuthenticodeSignature $filePath -EA SilentlyContinue).Status } else { 'FileNotFound' }

                $color = if ($signed -eq 'Valid') { 'Green' } elseif (!$exists) { 'Red' } else { 'Yellow' }
                Write-Host "  $($_.Name) = $($_.Value)" -ForegroundColor $color
                Write-Host "    Signed: $signed | Exists: $exists" -ForegroundColor $color
            }
        } catch { Write-Host '  (empty)' -ForegroundColor Gray }
    }

    # Check Winlogon
    Write-Host "`n[Winlogon]" -ForegroundColor Yellow
    $wl = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -EA SilentlyContinue
    Write-Host "  Userinit: $($wl.Userinit)"
    Write-Host "  Shell:    $($wl.Shell)"

    # Check AutoLogon password stored (bad!)
    $autoPass = (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -EA SilentlyContinue).DefaultPassword
    if ($autoPass) { Write-Host '  !! AutoLogon password stored in registry!!' -ForegroundColor Red }

    # Check IFEO
    Write-Host "`n[Image File Execution Options - Debuggers]" -ForegroundColor Yellow
    Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options' -EA SilentlyContinue |
      ForEach-Object {
        $d = (Get-ItemProperty $_.PsPath -EA SilentlyContinue).Debugger
        if ($d) { Write-Host "  $($_.PSChildName) => $d" -ForegroundColor Red }
      }
}

Invoke-RegistryPersistenceDetector
```

<b>Detailed walkthrough</b>

- Windows opens the requested hive/key and returns matching subkeys or values that the current identity is allowed to read.
- <b>Expected output:</b> Key path, value name, registry type (for example REG\_SZ, REG\_DWORD or REG\_EXPAND\_SZ) and data. A missing value can mean it is not configured; it does not always mean the feature is absent.
- <b>Next:</b> Record the exact hive, key, value name/type/data and registry view. For a startup-related value, resolve the referenced executable/script, inspect its signature/hash and file ACL, and identify who can modify the registry key.
- <b>If no output/access denied:</b> Check path spelling, hive, 32-bit/64-bit view, current-user vs machine scope, permissions and whether the key exists. Use <code>reg query</code> or <code>Get-ItemProperty</code> for an alternative read-only view.
- <b>Caution:</b> Registry values can be centrally managed by Group Policy or MDM. Do not edit/delete a value before identifying its purpose and preserving evidence.

---

## ❓ Module 04 Quiz

<b>Q1: Which registry key stores local Windows password hashes?</b>

> <code>HKLM\SAM</code> — specifically under <code>SAM\Domains\Account\Users</code>. Only the SYSTEM account can read it by default. Attackers use tools like <code>reg save HKLM\SAM</code> to extract it for offline cracking.

<b>Q2: What makes HKCU persistence require no admin rights?</b>

> HKCU (HKEY\_CURRENT\_USER) maps to the current user's profile. Any user has full write access to their own hive. Malware running as a standard user can add a Run key to HKCU to execute at every login without needing admin elevation.

<b>Q3: How does IFEO (Image File Execution Options) hijacking work?</b>

> By adding a <code>Debugger</code> value under an executable's IFEO registry key, Windows will run the specified debugger instead of (or in addition to) the target executable. Attackers set malware as the debugger for a legitimate process, ensuring the malware runs whenever that process starts.

---

## ✅ Module Summary

- Registry is the central config database — every persistence mechanism leaves a registry trail
- SAM and SECURITY hives contain credentials — protect with tight ACLs
- Run/RunOnce keys, Winlogon, and IFEO are the top persistence locations
- AutoLogon passwords in plaintext registry are a critical misconfiguration
- Always use the full registry persistence scanner during incident response

> ➡️ <b>Next Module:</b> Users, Groups & Privileges

</details>

<details>
<summary>MODULE 23 — FINAL SOC LAB CAPSTONE & ATTACK-SIMULATION PROJECT</summary>

<quote color="yellow_bg">
<b>Use case:</b> Apply the course in a disposable Windows VM: prepare telemetry, run controlled local simulations, collect events, correlate evidence and write an incident report.

<b>Safety boundary:</b> This source project includes account creation, registry autorun changes, encoded PowerShell simulation and cleanup commands. Run only on a disposable VM you own, snapshot it first, disconnect it from production networks, and verify every cleanup step. Never use the simulation against a real user, third-party system or production endpoint.
</blockquote>

> <b>Level:</b> Advanced \| <b>Course:</b> Windows for Cybersecurity

> ⚠️ <b>Authorized lab environments ONLY.</b>

---

## 🎯 Project Goal

Build an isolated SOC lab, simulate selected Windows attack behaviours, detect the telemetry that is enabled in the lab, and produce an evidence-based incident report.

---

## 🖥️ Lab Infrastructure

```javascript
┌──────────────────────────────────────────────┐
│   YOUR HOST MACHINE (VirtualBox / VMware)       │
│                                                  │
│  ┌────────────┐  ┌────────────┐   │
│  │ Windows 10 │  │   Splunk   │   │
│  │ Target VM  │  │ (optional) │   │
│  │ + Sysmon   │  │ localhost  │   │
│  │ + PS Logs  │  │ :8000      │   │
│  └────────────┘  └────────────┘   │
└──────────────────────────────────────────────┘
```

<b>How to read the lab layout:</b> Confirm VM roles, virtual network boundaries, IP addressing, time synchronisation and log-collection path. Test that benign events reach the SIEM before generating test activity. Keep snapshots and a cleanup checklist.

---

## 🛠️ Phase 1 — Environment Setup

```powershell
# Full lab setup script
# Run as Administrator on your Windows 10 VM

Write-Host '=== SOC LAB SETUP ===' -ForegroundColor Cyan

# 1. Install Sysmon
Write-Host '[1/5] Installing Sysmon...' -ForegroundColor Yellow
if (!(Test-Path 'C:\Tools')) { New-Item -ItemType Directory -Path 'C:\Tools' | Out-Null }
# Download Sysmon from https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
# Then run: Sysmon64.exe -i sysmonconfig.xml -accepteula
if (Get-Service 'Sysmon64' -EA SilentlyContinue) {
    Write-Host '  Sysmon: INSTALLED' -ForegroundColor Green
} else {
    Write-Host '  Sysmon: NOT INSTALLED - download and install manually' -ForegroundColor Red
}

# 2. Enable PowerShell Script Block Logging
Write-Host '[2/5] Enabling PowerShell logging...' -ForegroundColor Yellow
$sbPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item -Path $sbPath -Force | Out-Null
Set-ItemProperty -Path $sbPath -Name 'EnableScriptBlockLogging' -Value 1
Write-Host '  PowerShell Script Block Logging: ENABLED' -ForegroundColor Green

# 3. Enable Process Creation auditing
Write-Host '[3/5] Enabling process auditing...' -ForegroundColor Yellow
auditpol /set /subcategory:'Process Creation' /success:enable /failure:enable | Out-Null
Write-Host '  Process Creation auditing: ENABLED' -ForegroundColor Green

# 4. Enable Account Management auditing
Write-Host '[4/5] Enabling account auditing...' -ForegroundColor Yellow
auditpol /set /category:'Account Management' /success:enable /failure:enable | Out-Null
Write-Host '  Account Management auditing: ENABLED' -ForegroundColor Green

# 5. Increase log sizes
Write-Host '[5/5] Increasing log sizes...' -ForegroundColor Yellow
wevtutil sl Security /ms:1073741824
wevtutil sl System   /ms:536870912
Write-Host '  Log sizes increased' -ForegroundColor Green

Write-Host '`n=== SETUP COMPLETE ===' -ForegroundColor Green
Write-Host 'Your lab is ready for the attack simulation!' -ForegroundColor Cyan
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🔴 Phase 2 — Attack Simulation

### Stage 1: Reconnaissance

```shell
REM Attacker simulates reconnaissance after gaining initial shell
systeminfo
whoami /all
net user
net localgroup Administrators
ipconfig /all
netstat -ano
```

<b>Detailed walkthrough</b>

- Windows resolves the current logon token or queries the local account database, then returns the requested user/group/privilege fields.
- <b>Expected output:</b> Account name/SID, group names/SIDs, enabled/disabled privileges and sometimes account status or last-logon metadata.
- <b>Interpretation:</b> Group membership is not identical to effective access. Nested groups, deny rights, UAC filtering, local/domain scope and token state can change what the account can do.
- <b>Next:</b> If the identity is privileged, verify whether the current process is elevated; inspect effective group membership and the target object's ACL before concluding access.
- <b>If missing/denied:</b> Check whether the cmdlet is available on this OS, whether the account is local or domain-based, and whether you have read permissions. Use <code>whoami /all</code>, <code>net user</code> or <code>Get-LocalUser</code> as appropriate.

### Stage 2: Credential Attack (Brute Force Simulation)

```shell
REM Generate failed logins (simulates brute force)
net use \\localhost\IPC$ /user:Administrator BadPass001
net use \\localhost\IPC$ /user:Administrator BadPass002
net use \\localhost\IPC$ /user:Administrator BadPass003
net use \\localhost\IPC$ /user:Administrator BadPass004
net use \\localhost\IPC$ /user:Administrator BadPass005
```

<b>How to use this block:</b> This is a lab scenario, not a command to run against real accounts. Generate only a small controlled set of failed logons against an isolated test account, then identify event source, account, source address, logon type and time pattern. Stop if lockout thresholds or production identities are involved.

### Stage 3: Malware Execution

```powershell
# Simulate a harmless PowerShell command.
# Event 4104 requires Script Block Logging; Sysmon Event 1 requires Sysmon
# to be installed and configured to collect process-creation events.
$payload = 'Write-Host "[SIM] Payload executed" -ForegroundColor Red; Start-Sleep 2'
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($payload))
powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -EncodedCommand $encoded
```

<b>Detailed walkthrough</b>

1. <b>Payload:</b> <code>$payload</code> contains a harmless command that prints a marker and waits briefly. It does not download a file or change system configuration.
2. <b>Encoding:</b> <code>GetBytes(...Unicode...)</code> converts the text to UTF-16LE bytes; <code>ToBase64String</code> encodes those bytes for the PowerShell <code>-EncodedCommand</code> parameter.
3. <b>Launch:</b> <code>powershell.exe</code> starts a child PowerShell process. <code>-WindowStyle Hidden</code> and <code>-ExecutionPolicy Bypass</code> are included to create observable command-line indicators for the lab; they are not recommended settings for normal administration.
4. <b>Expected output:</b> The visible marker may not appear because the child window is hidden. The process should exit after the short sleep.
5. <b>Next:</b> Check Event 4104 for processed script-block content if Script Block Logging was enabled. Check Security 4688 or Sysmon Event 1 for the process command line if collection was configured.
6. <b>If no events:</b> Verify the command ran, time range and channel; confirm Script Block Logging, process-creation auditing/command-line inclusion and Sysmon Event 1 collection. A missing event does not prove the command did not run.

<b>Safety:</b> Run only in a disposable, isolated VM. Restore the snapshot after collecting evidence.

### Stage 4: Persistence

```shell
REM Create a temporary lab account (Event 4720).
REM Adding it to the local Administrators group generates Event 4732
REM when the relevant account-management auditing is enabled.
net user proj_svc * /add
net localgroup Administrators proj_svc /add

REM Registry persistence (generates Sysmon Event 13)
reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "SvcUpdate" /t REG_SZ /d "C:\Temp\update.bat" /f
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

### Stage 5: Lateral Movement Simulation

```shell
REM Simulates network authentication (generates 4624 Type 3)
net use \\127.0.0.1\IPC$ /user:proj_svc *
net use \\127.0.0.1\IPC$ /delete
```

<b>How to use this block:</b> Treat this as a lab-only model of remote administration. Identify protocol/service, authenticated account, source/destination hosts, remote process/service/task and resulting event trail. Validate permissions and telemetry; do not execute against hosts outside the lab.

### Stage 6: Lab cleanup

```shell
net user proj_svc /delete
reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "SvcUpdate" /f
```

<b>Detailed walkthrough</b>

- <b>Read/query:</b> Windows opens the requested registry key and returns values/subkeys permitted to the current identity. A missing key/value can mean it is not configured, not that the feature is absent.
- <b>Write/create/delete:</b> Changes persistent configuration. Run-key, service, Winlogon and policy locations have different purposes and access requirements; a change can affect logon or system startup.
- <b>Expected output:</b> Key/value names, data types and values; write operations may return little or no output on success.
- <b>Next:</b> Re-query the exact key, confirm the value type/data, check both 32-bit and 64-bit registry views where relevant, and inspect the process/account responsible for changes.
- <b>If access denied/missing:</b> Check hive, path, elevation requirement, registry view and whether Group Policy/MDM manages the setting. Do not modify production policy as a troubleshooting step.

---

## 🔍 Phase 3 — Detection & Investigation

```powershell
# Full attack detection script
$simStart = Read-Host 'Enter simulation start time (yyyy-MM-dd HH:mm:ss)'
$startTime = [datetime]::ParseExact($simStart, 'yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
$outputDir = "C:\ProjectIR_$(Get-Date -Format 'yyyyMMdd_HHmmss')"
New-Item -ItemType Directory -Path $outputDir | Out-Null

Write-Host '=== COLLECTING WINDOWS TRIAGE EVIDENCE ===' -ForegroundColor Cyan

# Failed logon evidence (not a brute-force verdict by itself)
$bruteForce = Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4625; StartTime=$startTime
} -EA SilentlyContinue
Write-Host "Failed logon events (4625): $($bruteForce.Count)" -ForegroundColor Yellow
$bruteForce | Select-Object TimeCreated, Message | Export-Csv "$outputDir\brute_force.csv" -NoTypeInformation

# Evidence source 1: PowerShell script-block content (Event 4104).
# Event 4104 contains processed script content, not necessarily the original
# powershell.exe -EncodedCommand argument. Treat keyword matches as leads.
$scriptIndicators = 'DownloadString|Invoke-Expression|\bIEX\b|FromBase64String|Start-BitsTransfer|Invoke-WebRequest'
$scriptChannels = @('Microsoft-Windows-PowerShell/Operational', 'PowerShellCore/Operational')
$allScriptEvents = foreach ($channel in $scriptChannels) {
    if (Get-WinEvent -ListLog $channel -ErrorAction SilentlyContinue) {
        Get-WinEvent -FilterHashtable @{ LogName=$channel; Id=4104; StartTime=$startTime } -ErrorAction SilentlyContinue
    }
}
$scriptEvents = @($allScriptEvents | Where-Object { $_.Message -match $scriptIndicators })
Write-Host "PowerShell script-block leads: $($scriptEvents.Count)" -ForegroundColor Yellow
$scriptEvents | Select-Object TimeCreated, Id, Message | Export-Csv "$outputDir\powershell_scriptblocks.csv" -NoTypeInformation

# Evidence source 2: Process creation (Event 4688), including command line
# only when process-creation auditing and command-line inclusion are enabled.
$processEvents = Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4688; StartTime=$startTime
} -ErrorAction SilentlyContinue
$encodedLaunches = foreach ($event in $processEvents) {
    $xml = [xml]$event.ToXml()
    $fields = @{}
    foreach ($item in $xml.Event.EventData.Data) {
        $fields[[string]$item.Name] = [string]$item.'#text'
    }
    if ($fields.NewProcessName -match '(?i)\\(powershell|pwsh)\.exe$' -and
        $fields.CommandLine -match '(?i)-enc(odedcommand)?\b') {
        [PSCustomObject]@{ TimeCreated=$event.TimeCreated; User=$fields.SubjectUserName;
            Image=$fields.NewProcessName; CommandLine=$fields.CommandLine }
    }
}
Write-Host "Encoded PowerShell process-launch leads: $(@($encodedLaunches).Count)" -ForegroundColor Yellow
$encodedLaunches | Export-Csv "$outputDir\encoded_process_launches.csv" -NoTypeInformation

# Evidence source 3: Account and group changes. These event IDs have
# different meanings; review the event fields before classifying an action.
$accountChanges = Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4720,4726,4728,4732; StartTime=$startTime
} -ErrorAction SilentlyContinue
Write-Host "Account/group change events: $($accountChanges.Count)" -ForegroundColor Yellow
$accountChanges | Select-Object TimeCreated, Id, Message | Export-Csv "$outputDir\account_group_events.csv" -NoTypeInformation

# Evidence source 4: Sysmon Registry value-set events (Event 13).
# This is available only when Sysmon is installed and this event is included.
$regEvents = Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'; Id=13; StartTime=$startTime
} -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match '(?i)CurrentVersion\\Run|\\Winlogon|\\Services' }
Write-Host "Registry persistence review leads: $($regEvents.Count)" -ForegroundColor Yellow
$regEvents | Select-Object TimeCreated, Id, Message | Export-Csv "$outputDir\registry_events.csv" -NoTypeInformation

# Evidence source 5: Successful network logons (4624, LogonType 3).
# Parse structured EventData rather than matching rendered message text.
$networkLogons = foreach ($event in (Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4624; StartTime=$startTime
} -ErrorAction SilentlyContinue)) {
    $xml = [xml]$event.ToXml()
    $logonType = ($xml.Event.EventData.Data | Where-Object Name -eq 'LogonType').'#text'
    if ([string]$logonType -eq '3') {
        [PSCustomObject]@{ TimeCreated=$event.TimeCreated; Id=$event.Id; Message=$event.Message }
    }
}
Write-Host "Successful network logons (Type 3): $(@($networkLogons).Count)" -ForegroundColor Yellow
$networkLogons | Export-Csv "$outputDir\network_logons.csv" -NoTypeInformation

Write-Host "`nAll evidence exported to: $outputDir" -ForegroundColor Green
```

<b>Detailed walkthrough — detection script</b>

1. <b>Time window:</b> <code>ParseExact</code> validates the requested timestamp using a fixed format; the timestamp is then used to filter every event query. The output folder is created with a unique timestamp.
2. <b>Failed logons:</b> Event 4625 records failed logons. The count is not automatically a brute-force verdict; inspect account, source, logon type and failure status.
3. <b>PowerShell:</b> Event 4104 contains processed script-block content when logging is enabled. The script searches selected suspicious strings; these are investigation leads, not proof. The original <code>-EncodedCommand</code> argument is better checked in Event 4688 or Sysmon Event 1 when command-line collection is configured.
4. <b>Process creation:</b> The script parses Event 4688 XML and checks PowerShell process image/command-line fields. If command-line inclusion was not enabled before the event, the field may be empty.
5. <b>Account/group changes:</b> 4720 = user created; 4726 = user deleted; 4728 = member added to a global security group; 4732 = member added to a local security group. Review event fields before calling an account a backdoor.
6. <b>Registry/network:</b> Sysmon 13 is a registry value-set event and depends on Sysmon configuration. Security 4624 LogonType 3 is a successful network logon, not proof of lateral movement.

<b>Expected output:</b> CSV files in the timestamped folder. A file may be empty if no matching event occurred, the source was not enabled, or the event has rolled out of retention.

<b>Next:</b> Validate each lead in the raw event record. Correlate timestamp, account, source/destination, process and host. Record confirmed facts separately from hypotheses.

<b>If no results:</b> Check the start time/time zone, event channel, permissions, audit policy, command-line inclusion, Sysmon installation/configuration and retention. An empty result does not prove the activity did not occur.

<b>Scope limitation:</b> This script collects selected telemetry; it does not automatically detect all simulated stages, determine intent or prove compromise. Reconnaissance must be assessed from the available process/command telemetry.

---

## 📝 Phase 4 — Incident Report

```javascript
════════════════════════════════════════════════════
FINAL PROJECT INCIDENT REPORT
════════════════════════════════════════════════════

Incident ID   : IR-FINAL-PROJECT-001
Analyst       : [Your Name]
Date          : [Date]
Target System : [Your VM hostname]
Severity      : [Assigned severity after evidence review]

EXECUTIVE SUMMARY
────────────────────────────────────────────────────
A controlled lab simulation was conducted on [hostname]. For each stage, record one status: DETECTED / NOT DETECTED / INCONCLUSIVE / NOT COLLECTED. Cite the exact event source, event ID, timestamp and supporting fields. Do not claim successful detection unless the evidence was actually observed.

ATTACK TIMELINE
────────────────────────────────────────────────────
[Time] Recon: systeminfo, whoami, netstat run
[Time] Brute Force: [N] x Event 4625 (failed logins)
[Time] Execution: process creation shows -EncodedCommand (Security 4688 or Sysmon 1, if command-line collection is enabled); Event 4104 contains processed script-block content
[Time] Persistence: proj_svc account created (Event 4720)
[Time] Persistence: reg Run key added (Sysmon Event 13)
[Time] Lateral: Network logon (Event 4624 Type 3)
[Time] Cleanup: Account deleted (Event 4726)

KEY FINDINGS
────────────────────────────────────────────────────
1. Failed logons: [count, logon type, account, source, interpretation]
2. PowerShell: [4104 script-block findings and/or 4688/Sysmon 1 process evidence]
3. Account/group changes: [event ID, subject, target, action, validation]
4. Registry: [Sysmon 13 finding, target path/value, validation]
5. Network logons: [4624 type, source/destination, account, context]

REMEDIATION STEPS TAKEN
────────────────────────────────────────────────────
1. [ ] Account/group cleanup completed and verified (record exact account and event evidence)
2. [ ] Test Run value removed and re-queried (lab only)
3. [ ] Credentials rotated if required by the exercise owner
4. [ ] Persistence review completed within the defined scope; list checks and limitations
5. [ ] Evidence preserved and cleanup verified

LESSONS LEARNED
────────────────────────────────────────────────────
1. [What telemetry worked, and what was not enabled?]
2. [Which event fields supported or contradicted the hypothesis?]
3. [What evidence gaps or false positives were identified?]
4. [What control or collection improvement is justified by the findings?]
════════════════════════════════════════════════════
```

<b>Detailed walkthrough</b>

- <b>Configuration commands</b> read interface addresses, DNS servers and gateway settings; route commands show how Windows chooses a next hop.
- <b>Connection commands</b> show TCP state, local/remote endpoints and often the owning PID. A listening socket means a process is accepting connections; an established socket means a connection currently exists.
- <b>Expected output:</b> Interface/IP rows, route entries, DNS values, TCP states and process IDs. A port number alone does not identify the service.
- <b>Next:</b> For a listening port, map PID → process path/command line → service/account → firewall rule → executable ACL. For an outbound connection, map PID → process → parent → destination → DNS and event telemetry.
- <b>If no output:</b> Check local permissions, correct host, address family (IPv4/IPv6), connection state and whether the socket existed at collection time. Re-run promptly because connections can be short-lived.

---

## 🏆 Project Grading

| Task | Points |
| --- | --- |
| Lab setup verified (Sysmon + PS logging + auditing) | 20 |
| All 6 attack stages simulated | 20 |
| Brute force detected with event IDs cited | 15 |
| PowerShell execution evidence correlated across script/process telemetry | 15 |
| Account/group changes correctly identified and validated | 10 |
| Registry persistence detected | 10 |
| Incident report complete and professional | 10 |
| <b>TOTAL</b> | <b>100</b> |

---

## Capstone completion

> This capstone brings together the Windows administration, enumeration, detection and incident-response topics covered in the course. Use the submitted evidence and report to demonstrate what you completed in the lab.

| Skill area | Capstone evidence |
| --- | --- |
| Windows enumeration | Host, identity, process, service and network output |
| Authentication monitoring | Relevant failed and successful logon events |
| Persistence investigation | Registry and startup artefact review |
| PowerShell telemetry | Script-block and process-creation evidence when enabled |
| SIEM analysis | Saved searches and correlated event timeline |
| Incident response | Containment rationale, cleanup record and incident report |

<i>Always use these skills ethically, only in authorized environments.</i>

</details>

<details>
<summary>SUPPLEMENTARY MODULE 24 — WINDOWS ACTIVE DIRECTORY ENUMERATION & KERBEROS</summary>

<b>Purpose:</b> Add Windows-domain assessment paths from the separate eCPPT notes that were missing from the main Windows reference. Repeated local service, scheduled-task, token and registry checks remain in the existing modules.

> <b>Scope:</b> Use only an authorised domain lab. Commands marked Kali run from the assessment workstation; Windows commands run on a domain-joined host.

## 1. Confirm domain context

```powershell
whoami /upn
whoami /groups
$env:USERDNSDOMAIN
nltest /dsgetdc:$env:USERDNSDOMAIN
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

<b>Process:</b> <code>whoami /upn</code> returns the current user's UPN when available; <code>whoami /groups</code> lists token group SIDs; <code>$env:USERDNSDOMAIN</code> reads the logon domain variable; <code>nltest</code> asks Windows locator for a domain controller; CIM reports the computer's join state.

<b>Expected output:</b> UPN (or none for a local account), group list, DNS domain, DC details and <code>PartOfDomain</code>.

<b>Next:</b> Record the domain/forest and DC, then follow the approved AD enumeration path. Compare the logon domain with the computer's joined domain.

<b>If blank/error:</b> A local account/workgroup host may have no domain value/DC. Check DNS, VPN, secure channel, time synchronisation and permissions.

## 2. SMB enumeration

```bash
nxc smb TARGET
nxc smb TARGET -u USER -p 'PASSWORD' --shares
smbclient -L //TARGET/ -U USER
```

<b>Process:</b> <code>nxc smb TARGET</code> fingerprints the SMB service; the second command authenticates with the supplied lab account and requests share enumeration; <code>smbclient -L</code> provides an independent share-listing view.

<b>Expected output:</b> Host/SMB details and share names with access indications. A listed share does not prove every folder/file is readable or writable.

<b>Next:</b> Validate only approved shares and paths, then assess share permissions and NTFS ACLs as separate layers. Record which account was used; do not copy unnecessary sensitive files.

<b>If authentication/listing fails:</b> Check target/port, DNS, SMB dialect/signing, credentials, lockout policy and whether anonymous listing is disabled. Do not try guessed passwords.

<b>Review:</b> Share name, access level, sensitive files, write permissions and whether guest/anonymous access is permitted.

## 3. LDAP enumeration

```bash
ldapsearch -x -H ldap://DC_IP -b 'DC=DOMAIN,DC=LOCAL' '(objectClass=user)' sAMAccountName
```

<b>Process:</b> <code>ldapsearch</code> connects to the LDAP server, searches beneath the base DN, applies <code>(objectClass=user)</code> and requests <code>sAMAccountName</code>. The <code>-x</code> switch selects simple authentication mode; without bind credentials this is an anonymous query attempt.

<b>Expected output:</b> Matching directory entries/account names, or a bind/permission error.

<b>Next:</b> Replace the sample base DN with the target domain's actual DN and use only the authentication method permitted by the lab.

<b>If no entries/error:</b> Check DC reachability, port 389/636, base DN, bind requirements, TLS settings and search permissions. Anonymous bind may be disabled by design.

## 4. Kerberos assessment

### AS-REP roasting

```bash
GetNPUsers.py DOMAIN/ -dc-ip DC_IP -usersfile users.txt -format hashcat
```

<b>Process:</b> Impacket sends Kerberos requests for the supplied usernames to the specified DC. Accounts configured without pre-authentication may return AS-REP response material.

<b>Expected output:</b> Usernames and response material only for accounts meeting that configuration condition. No output may simply mean none were found in the supplied list.

<b>Next:</b> Record the affected account/configuration and recommend enabling pre-authentication. Protect any returned material as sensitive evidence; password testing requires explicit authorisation.

<b>If no output/error:</b> Verify domain format, DC IP, DNS/time, user-list quality, tool version and network reachability. An empty result does not prove all accounts are secure.

### Kerberoasting

```bash
GetUserSPNs.py DOMAIN/USER:'PASSWORD' -dc-ip DC_IP -request
```

<b>Process:</b> Impacket authenticates with the supplied lab account, queries AD for SPN-bearing accounts and requests service tickets for eligible SPNs.

<b>Expected output:</b> SPN/account details and ticket material for matching service accounts. An SPN alone does not prove a weak password or privilege path.

<b>Next:</b> Review service-account ownership, password management (prefer gMSA), privileges and whether the SPN is still required. Protect ticket material; offline password testing requires explicit approval.

<b>If no output/error:</b> Check credentials, domain/DC details, SPN presence, permissions, DNS/time and tool compatibility. The domain may have no eligible SPN-bearing accounts.

<b>Important distinctions</b>

- AS-REP roasting targets accounts with Kerberos pre-authentication disabled.
- Kerberoasting targets service accounts with registered SPNs; it does not require the service-account password to be known.
- A returned hash/ticket is not a plaintext password. Protect it as sensitive evidence.
- A successful offline crack does not automatically grant access; validate the account, scope and permitted service.

## 5. Password policy

```bash
nxc smb TARGET -u USER -p 'PASSWORD' --pass-pol
```

<b>Process:</b> NetExec queries the SMB/domain policy interface using the authorised account. It does not test passwords or change policy.

<b>Expected output:</b> Domain password and lockout policy fields where the account and server permit disclosure.

<b>Next:</b> Record minimum length/history/age and lockout threshold/duration. Align any approved authentication test with those limits.

<b>If unavailable:</b> Check DC reachability, authentication and permissions; use an approved AD policy query/RSAT method. Do not guess passwords to work around access denial.

## 6. BloodHound collection and path validation

```bash
bloodhound-python -u USER -p 'PASSWORD' -d DOMAIN -ns DC_IP -c All
```

<b>Process:</b> The collector authenticates to the domain, queries supported directory objects/relationships and writes collection files for BloodHound. <code>-c All</code> requests the collector's broad collection set; actual coverage depends on version and permissions.

<b>Expected output:</b> Collection files and status messages. Collection does not prove that every graph edge is exploitable.

<b>Next:</b> Import into a compatible BloodHound version, review high-impact paths and manually verify each edge against current ACLs, group membership, delegation and host reachability.

<b>If collection fails:</b> Check DNS/DC discovery, credentials, LDAP/SMB/RPC reachability, clock sync, tool compatibility and read permissions. Do not broaden permissions just to force collection.

<b>Assessment sequence</b>

```txt
Domain and DC
→ users, groups and computers
→ SMB shares and LDAP data
→ SPNs and Kerberos configuration
→ ACLs and delegation
→ BloodHound relationship review
→ shortest plausible path
→ validate each permission edge
→ test only the confirmed lab path
```

<b>How to follow the flow:</b> Confirm domain/DC first; enumerate identities and computers; inspect SMB/LDAP/Kerberos; review ACLs/delegation; then use BloodHound to prioritise plausible relationships. Validate every edge against current permissions and prerequisites before testing.

<b>Expected result:</b> A documented path with principal, target object, exact right, required context, reachable host and impact. A graph relationship alone is not proof of exploitation.

<b>What to verify in a graph</b>

- Which principal has the permission?
- What exact object or right does the edge represent?
- Are there prerequisites such as group membership, a logon right or a reachable host?
- Does the path still exist after checking current group membership and ACLs?
- A graph edge is a lead to verify, not proof that exploitation will work.

## 7. Remote access checks

```bash
nxc winrm TARGET -u USER -p 'PASSWORD'
nxc rdp TARGET -u USER -p 'PASSWORD'
```

<b>Process:</b> NetExec attempts authentication against WinRM and RDP using the supplied lab account. These are authentication checks; they do not by themselves create a shell or prove authorisation to administer the host.

<b>Expected output:</b> Service availability and whether the account authenticated, subject to protocol/policy.

<b>Next:</b> Verify allowed groups, endpoint/session rights, NLA/MFA, source restrictions and audit events. Use only the explicitly authorised account/host pair.

<b>If it fails:</b> Separate network/service failure from authentication failure and authorisation denial. Check lockout policy and stop repeated attempts.

## 8. Pass-the-Hash and Pass-the-Ticket

- <b>Pass-the-Hash (PtH):</b> Uses NTLM hash material for authentication where the target protocol and account permit it; the hash is not converted into a plaintext password.
- <b>Pass-the-Ticket (PtT):</b> Uses Kerberos ticket material in the matching logon/session context.
- Both require valid material, a compatible authentication path and explicit lab authorisation. Document the source and scope of the material.

## 9. Local Windows enumeration tools

- <b>WinPEAS:</b> Automated Windows configuration checks that produce privilege-escalation leads.
- <b>Seatbelt:</b> Focused collection of Windows host and security configuration information.
- Treat both as lead generators. Confirm service permissions, executable paths, ACLs, token privileges and policy settings with native Windows commands before reporting a finding.

## 10. Evidence checklist

- Domain name, domain controller and current identity
- SMB hosts, share names and actual read/write access
- LDAP query scope and returned account attributes
- SPNs and Kerberos pre-authentication findings
- BloodHound collection time and the exact relationship path
- Remote-access protocol and authentication result
- Evidence of each prerequisite and the final impact

<b>Source alignment:</b> Consolidated from [07 — Windows Privilege Escalation](https://app.notion.com/p/42d7cb933e3180a6b42df5af1e71ed6a), [08 — Active Directory](https://app.notion.com/p/42d7cb933e3180ba9225fb6738e0400f) and [09 — Post-Exploitation](https://app.notion.com/p/42d7cb933e3180d8b801ced9e8335d89) under abt\_linux\_and\_exploits. Repeated local checks remain in the existing Windows modules.

<b>Credential handling:</b> The password strings in examples are placeholders only. Avoid putting real passwords in shell history or command-line arguments; use a supported prompt or secure credential method where available.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 25 — WINDOWS WEB SERVER & IIS SECURITY</summary>

<b>Purpose:</b> Add the Windows-specific web-server and application testing material from OWASP Web Security Testing Guide (WSTG) v4.2. Focus on IIS, Windows path handling, application-pool identity, uploads, command execution and Microsoft SQL Server integration.

> <b>Scope:</b> Assess only the assigned lab application and hosts. Use harmless test files and non-destructive validation. Do not retrieve real secrets or run destructive commands.

## 1. Identify IIS and the application surface

```powershell
Get-Service W3SVC,WAS -ErrorAction SilentlyContinue
Get-ChildItem 'C:\inetpub' -Force -ErrorAction SilentlyContinue
& "$env:windir\System32\inetsrv\appcmd.exe" list site
& "$env:windir\System32\inetsrv\appcmd.exe" list app
& "$env:windir\System32\inetsrv\appcmd.exe" list apppool
```

<b>Process:</b> <code>Get-Service</code> checks the IIS World Wide Web Publishing Service (W3SVC) and Windows Process Activation Service (WAS). <code>Get-ChildItem</code> inventories the default IIS content root. <code>appcmd list</code> queries configured sites, applications and application pools.

<b>Expected output:</b> Service state, visible <code>C:\inetpub</code> entries, site bindings/IDs, application paths and pool names.

<b>Next:</b> Map each site to its physical path and application pool; then inspect the pool identity, configuration and NTFS ACLs. Do not assume the default web root is in use.

<b>If missing/no output:</b> Check whether IIS is installed, whether <code>appcmd.exe</code> exists, whether the shell is elevated enough to read configuration and whether custom site paths are configured.

<b>Common locations</b>

| Location | Why it matters |
| --- | --- |
| <code>C:\inetpub\wwwroot</code> | Common default web root; actual site paths may differ |
| <code>%windir%\System32\inetsrv\config\applicationHost.config</code> | IIS server-level configuration |
| Site-specific <code>web.config</code> | [ASP.NET](http://ASP.NET) application configuration; may contain sensitive settings |
| <code>%SystemDrive%\inetpub\logs\LogFiles</code> | Common default IIS log location |
| <code>C:\Windows\System32\inetsrv\</code> | IIS administration binaries and configuration |

Do not assume these defaults are in use. Confirm the configured physical path, virtual directories and log directory for each site.

## 2. Application-pool identity and NTFS permissions

```powershell
& "$env:windir\System32\inetsrv\appcmd.exe" list apppool /text:*
icacls 'C:\inetpub\wwwroot'
icacls 'C:\inetpub\wwwroot\web.config'
```

<b>Process:</b> <code>appcmd list apppool /text:*</code> returns detailed pool settings. <code>icacls</code> reads NTFS permissions for the example web root and its <code>web.config</code>; it does not show the complete effective access across all parent folders or share layers.

<b>Expected output:</b> Pool identity/runtime settings and ACL entries (principal, rights and inheritance) for the two paths.

<b>Next:</b> Compare pool identity with required file access. Check parent-folder ACLs, upload directories, application binaries and whether low-privileged users can modify content executed by IIS.

<b>If path missing:</b> Resolve the actual physical path from the site configuration. Do not assume the default path.

<b>Review</b>

- Identify the application-pool identity (for example, an ApplicationPoolIdentity virtual account or a configured service account).
- Determine whether the pool has only the file and directory rights it needs.
- Check whether low-privileged users can modify the web root, application binaries, scripts or configuration.
- Check write permissions on parent directories as well as individual files.
- Separate upload/storage directories from executable application content.

<b>Finding rule:</b> A writable web directory alone is not automatically remote code execution. Confirm which identity can write, what content is written, whether IIS maps it to an executable handler and whether the file can be requested.

## 3. Review IIS and [ASP.NET](http://ASP.NET) configuration safely

```powershell
$paths = @(
    "$env:windir\System32\inetsrv\config\applicationHost.config",
    'C:\inetpub\wwwroot\web.config'
)
$paths | ForEach-Object {
    if (Test-Path -LiteralPath $_) {
        Get-Item -LiteralPath $_ |
            Select-Object FullName, Length, LastWriteTime
        Get-Acl -LiteralPath $_ |
            Select-Object Owner, AccessToString
    }
}
```

<b>Process:</b> The loop tests each candidate path. If present, <code>Get-Item</code> returns metadata and <code>Get-Acl</code> reads owner/access rules. It intentionally does not print file contents, which may contain secrets.

<b>Expected output:</b> Full path, size, last-write time, owner and access rules for each existing file.

<b>Next:</b> Review configuration through an approved secure process for authentication, authorization, app-pool identity, handlers, request filtering, debug settings and secret references. Protect any copied configuration.

<b>If no output:</b> Confirm the actual IIS config/site path and access permissions. A custom deployment may not use the sample paths.

<b>Review the configuration for</b>

- Authentication mode: Anonymous, Windows Authentication or other configured providers.
- Authorization rules: which identities and roles can access each path or function.
- Application-pool identity and any impersonation setting.
- Handler mappings and which file extensions IIS is configured to execute.
- Request filtering, allowed HTTP methods, upload limits and directory browsing.
- Debug/error settings and whether detailed errors expose stack traces or paths.
- Connection strings, API keys or credentials stored in configuration; report exposure without copying secrets into notes.

<b>Authentication is not authorization:</b> A successful Windows-integrated logon does not prove that the user is allowed to access every application function or record.

## 4. Windows authentication and access control

When IIS uses Windows Authentication, the deployment may negotiate Kerberos or NTLM depending on configuration and environment. Verify the actual provider and identity rather than assuming which protocol was used.

Check:

- Whether Anonymous Authentication is enabled where it is not required.
- Whether Windows Authentication is enabled only for the intended applications.
- Whether application authorization rules enforce role and resource-level access.
- Whether impersonation is enabled and what identity the application uses for file/database access.
- Whether authentication is protected by HTTPS and whether cookies/session controls are appropriate.

## 5. Windows path traversal and file access

Windows path handling differs from Linux. Relevant path forms include drive-letter paths, backslash separators, UNC paths and device-namespace paths. OWASP WSTG v4.2 discusses Windows path variants, including UNC and device-namespace examples.

<b>Review path-handling logic for</b>

- Dot-dot traversal with backslash separators and mixed slash/backslash input.
- URL-encoded and double-encoded input where decoding occurs more than once.
- Drive-letter paths such as <code>C:\...</code>.
- UNC paths such as <code>\\server\share\...</code>, which may cause access to a remote share if the application identity can reach it.
- Device namespace forms such as <code>\\?\</code> or <code>\\.\</code>; behaviour is context-dependent and these are not universal bypasses.
- Canonicalisation, symbolic links/reparse points and checks that the final resolved path remains inside the approved storage directory.

<b>Defensive rule:</b> Resolve and canonicalise the path, enforce an allow-listed base directory, reject unexpected path forms and verify the final path after normalisation. Do not rely only on removing the string <code>..</code>.

## 6. Windows command injection

A web application may become vulnerable when user-controlled input is concatenated into a command executed by <code>cmd.exe</code>, PowerShell or another process-launching component.

<b>Windows command-interpreter characters to recognise</b>

| Character / operator | Relevance |
| --- | --- |
| <code>&</code> | Separates commands in CMD |
| <code>&&</code> | Runs the next command when the previous command succeeds |
| OR chaining | Runs the next command when the previous command fails |
| Pipeline | Sends one command's output to another command |
| <code>></code> / <code><</code> | Output/input redirection |
| <code>^</code> | CMD escape character in relevant contexts |
| <code>%VAR%</code> | CMD environment-variable expansion |
| <code>!VAR!</code> | Delayed expansion when enabled |
| <code>()</code> | CMD command grouping; interpretation depends on context |

PowerShell has its own parsing and quoting rules. Do not reuse CMD escaping assumptions for PowerShell.

<b>Safe assessment sequence</b>

```txt
Identify a user-controlled parameter
→ establish a normal baseline request
→ review server-side code or process telemetry where available
→ use a harmless, approved lab-only proof
→ identify the process and execution identity
→ confirm impact and prerequisites
→ document and stop
```

<b>How to follow the flow:</b> Identify one input that reaches server-side processing; establish a normal response baseline; review source/telemetry to understand how the value is handled; then use only a harmless proof permitted by the test scope. Identify the server process and service identity before assessing impact.

<b>Expected result:</b> Evidence that the input is safely handled or that it reaches a command-execution sink. A changed response alone is not proof of OS command execution.

<b>Next:</b> Document the exact parameter, request, server-side path, identity and safe proof. Recommend parameterised APIs and avoiding shell concatenation.

<b>Code-review red flags:</b> Shell invocation with concatenated input, such as <code>cmd.exe /c</code>, <code>powershell.exe -Command</code>, or application APIs that start a process using untrusted strings.

<b>Remediation:</b> Prefer APIs that pass executable arguments separately without invoking a shell. Use strict allow-lists, fixed executable paths, least-privileged service identities and server-side validation. Character blocklists alone are not reliable.

## 7. Microsoft SQL Server — application-to-OS boundary

OWASP WSTG v4.2 has a SQL Server-specific injection section. SQL injection runs with the permissions of the database connection; it does not automatically mean operating-system access.

<b>Review these conditions</b>

- Is user input concatenated into dynamic SQL?
- Which database principal does the application use?
- Does that principal have excessive database roles or server-level privileges?
- Is <code>xp_cmdshell</code> enabled?
- If enabled, which SQL Server service account or configured proxy context would execute the command?
- Are database and web-server roles separated, or do both services run on the same host?

<b>Important:</b> <code>xp_cmdshell</code> is a high-risk SQL Server feature that can invoke an operating-system command shell when enabled and properly authorised. Its execution context depends on the caller and configured proxy/service-account context. Do not assume it runs as SYSTEM. Older WSTG examples also discuss legacy procedures; do not treat deprecated procedures as current techniques.

## 8. File-upload security on IIS

OWASP WSTG separates unexpected file types from malicious-file testing. For Windows/IIS, verify:

- The application allow-lists business-required extensions and validates file content, not just the browser-supplied MIME type.
- Uploaded files receive server-generated names and are stored outside the executable web root where possible.
- Upload directories do not have script execution handlers enabled.
- The application-pool identity cannot modify application code or configuration.
- File size, archive extraction and image/document processing are constrained.
- Files are not served with unsafe content types or inline execution behaviour.

<b>Safe test path</b>

```txt
Confirm allowed file types
→ submit a harmless test file
→ inspect the stored name and physical location
→ verify access and download behaviour
→ confirm the upload directory cannot execute scripts
→ verify rejection of an unapproved type
→ record evidence and remove the test file
```

<b>How to follow the flow:</b> Use a harmless file explicitly allowed by the test scope; observe the stored name/path and retrieval behaviour; verify the upload directory's ACL and execution settings; then confirm a disallowed type is rejected. Remove the test file after evidence is captured.

<b>Expected result:</b> A record of accepted/rejected types, storage location, access behaviour and whether the upload path can execute server-side code.

<b>Next:</b> Check extension/content validation, generated filenames, size limits, malware scanning, storage outside the web root and execution restrictions.

## 9. IIS logs and investigation

```powershell
$logRoot = "$env:SystemDrive\inetpub\logs\LogFiles"
Get-ChildItem -LiteralPath $logRoot -Directory -ErrorAction SilentlyContinue
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    StartTime = (Get-Date).AddHours(-24)
} -MaxEvents 100 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName
```

<b>Process:</b> Builds the default IIS log path and lists its log subdirectories. The second command retrieves up to 100 recent Security events from the last 24 hours; it does not read IIS request-log files.

<b>Expected output:</b> IIS site log folders and Security event timestamps/IDs/providers. The request logs normally contain fields such as client IP, method, URI, status/substatus and user-agent according to the site's W3C logging configuration.

<b>Next:</b> Identify the correct site ID/folder, parse IIS request logs, and correlate request time/client IP/URI with application, process and Security events.

<b>If no output:</b> Check the actual configured IIS log path, site logging state, log retention, Security log permissions and time zone. Do not treat absence in one source as absence of activity.

Correlate, when available:

- IIS request time, client IP, method, URI, status/substatus and user-agent.
- Application-pool identity and relevant application events.
- Windows process-creation telemetry (Security 4688 or Sysmon Event 1, if configured).
- PowerShell logging, service events and network connections.
- The exact site, application and host involved.

Logging is configuration-dependent. Absence of an event does not prove that an action did not occur.

## 10. Windows web assessment workflow

```txt
Identify IIS/site and application
→ fingerprint server and framework
→ map endpoints and authentication
→ inspect IIS/app-pool configuration
→ review NTFS permissions and backup files
→ test authorisation and Windows path handling
→ assess uploads and command-execution boundaries
→ review SQL Server integration
→ correlate IIS and Windows telemetry
→ validate impact and report
```

<b>How to follow the flow:</b> Identify the specific IIS site and application first; fingerprint the server/framework; map endpoints and authentication; inspect app-pool identity/configuration and file ACLs; then test authorisation, path handling, uploads and database/OS boundaries within scope. Correlate web requests with host telemetry before reporting.

<b>Expected result:</b> A site-specific assessment record linking each tested surface to evidence, impact, prerequisites and remediation. A server banner or isolated error is not a vulnerability by itself.

## OWASP WSTG v4.2 source map

| WSTG topic | Windows relevance |
| --- | --- |
| 4.1.2 — Fingerprint Web Server | Identify IIS and exposed server/framework details |
| 4.2.2 — Application Platform Configuration | Review IIS, application handlers and deployment settings |
| 4.2.4 — Backup and Unreferenced Files | Check exposed backups and configuration copies |
| 4.2.5 — Admin Interfaces | Identify exposed IIS/application administration surfaces |
| 4.2.6 — HTTP Methods | Verify enabled methods and whether they are required |
| 4.2.9 — File Permission | Assess web-root, upload and configuration ACLs |
| 4.5.1 — Directory Traversal / File Include | Test Windows path normalisation and access boundaries |
| 4.7.5.3 — SQL Server | Review SQL injection and SQL Server-specific impact |
| 4.7.12 — Command Injection | Assess OS command invocation and Windows shell parsing |
| 4.10.8–4.10.9 — File Upload | Validate accepted file types and safe handling |

<b>Source and attribution:</b> Adapted from OWASP <i>Web Security Testing Guide v4.2</i>, OWASP Foundation (CC BY-SA 4.0). Relevant material includes server fingerprinting (printed p. 55), Windows path variants in directory traversal (printed pp. 172–173), SQL Server-specific injection (printed pp. 259–263), Windows command-injection character handling (printed pp. 310–311), and the file-upload test cases (WSTG 4.10.8–4.10.9). This is a Windows/IIS-focused study adaptation, not official OWASP guidance. If you republish this adapted section on GitHub, retain OWASP attribution, identify your changes and apply the required share-alike terms to the adapted material.

## 11. Additional IIS and web-application controls

### TLS certificates and HTTPS bindings

```powershell
Import-Module WebAdministration -ErrorAction SilentlyContinue
Get-WebBinding -Protocol https -ErrorAction SilentlyContinue
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject, Thumbprint, NotAfter, HasPrivateKey
```

<b>Process:</b> Imports the IIS WebAdministration module, reads HTTPS site bindings and lists certificates in the LocalMachine personal store. <code>HasPrivateKey</code> indicates whether the certificate object has an associated private key; it does not prove the key is accessible to the IIS identity.

<b>Expected output:</b> HTTPS binding information and certificate subject, thumbprint, expiry and private-key presence.

<b>Next:</b> Map the binding's certificate hash to the certificate store entry; validate hostname/SAN, chain, expiry, key permissions and approved TLS protocol/cipher baseline.

<b>If no bindings/certificates:</b> Check IIS module availability, actual site binding configuration, certificate store location and permissions. Some sites terminate TLS at a reverse proxy/load balancer.

### Host header and virtual-host handling

- Confirm each site has the intended host name, port and IP binding.
- Test whether an unexpected Host header reaches a default or sensitive site.
- Ensure absolute URLs, password-reset links and redirects use a trusted canonical host.
- Do not trust the client-supplied Host header when generating security-sensitive links.

### Session and cookie security

Review session cookies for Secure, HttpOnly and an appropriate SameSite setting. Regenerate session identifiers after authentication and privilege changes. Enforce server-side expiration and logout invalidation. Do not store secrets or authorization decisions only in client-side cookies.

### CSRF and CORS

- <b>CSRF:</b> verify state-changing requests require an unpredictable anti-CSRF token or an equivalent robust control; SameSite is defence-in-depth, not a universal replacement.
- <b>CORS:</b> allow only required origins, methods and headers. Do not reflect arbitrary Origin values or combine credentialed requests with a wildcard origin.
- Confirm that CORS is not being mistaken for authentication or authorization.

### SSRF and outbound access

Review server-side URL fetchers, image importers, webhooks and document converters. Validate scheme/host/port, resolve and re-check destination addresses, block loopback/link-local/private ranges unless explicitly required, prevent redirects to prohibited destinations, and apply outbound network restrictions. DNS resolution and redirect behaviour must be considered.

### HTTP request smuggling

Request smuggling can occur when a proxy, load balancer and backend disagree about HTTP message boundaries (for example, conflicting length/transfer-encoding handling). Inventory every intermediary, keep components patched, normalise/reject ambiguous requests and test only in an authorised environment. Do not run disruptive smuggling tests against production.

### [ASP.NET](http://ASP.NET) deserialization

Identify whether the application deserializes untrusted data. Review serializer choice, type handling, trust boundaries and framework version. Avoid unsafe polymorphic/type-name deserialization of attacker-controlled data. Prefer constrained formats and explicit type allow-lists.

<b>Module 25 addition summary:</b> IIS testing must include transport security, host routing, session controls, cross-origin policy, server-side request behaviour and deserialization—not only file permissions and command execution.

</details>

<details>
<summary>REFERENCE — COURSE OVERVIEW & MODULE INDEX</summary>

<blockquote>
<b>Mission:</b> Build practical Windows knowledge for authorised penetration testing, host investigation and defensive monitoring.

<b>Study order:</b> Start with the Operator Playbook for decision flows. Complete Modules 01–19 in sequence, review Modules 20–22 as supplementary deep dives, finish Module 23 capstone, then study Modules 24–29 as targeted AD, IIS, privilege-escalation, credential, forensic and defensive appendices. Return to the playbook during practical labs to choose the next step.

<b>Lab rule:</b> Use isolated virtual machines that you own or are authorised to test. Snapshot before state-changing exercises and verify cleanup afterward.
</blockquote>

## Who this course is for

| Stage | Main focus |
| --- | --- |
| Beginner | Windows fundamentals, file systems, users and permissions |
| Intermediate | Networking, CMD, PowerShell and event logs |
| Advanced | Windows internals, persistence, privilege escalation and post-access enumeration |
| Applied | SOC workflows, automation, real-world scenarios and lab tooling |

## Ordered module index

### Foundation — Modules 01–05

1. Module 01 — Windows Fundamentals
2. Module 02 — Windows File System Deep Dive
3. Module 03 — Processes, Services & Memory
4. Module 04 — Windows Registry
5. Module 05 — Users, Groups & Privileges

### Networking and command-line skills — Modules 06–10

6. Module 06 — Networking Fundamentals in Windows
7. Module 07 — Advanced Networking & Troubleshooting
8. Module 08 — CMD Deep Dive
9. Module 09 — PowerShell Deep Dive
10. Module 10 — Windows Logs & Monitoring

### Windows internals and security — Modules 11–15

11. Module 11 — Windows Internals: DLLs, Tokens & Handles
12. Module 12 — Persistence Techniques
13. Module 13 — Windows Privilege Escalation
14. Module 14 — Windows for Pentesting: Post-Access
15. Module 15 — Windows for Blue Team: SOC

### Applied security — Modules 16–19

16. Module 16 — Automation & Scripting for Security
17. Module 17 — Real-World Scenarios
18. Module 18 — Tools & Practical Lab Setup
19. Module 19 — AI-Era Threats & Modern Defenses

### Supplementary deep dives and capstone — Modules 20–29

20. Supplementary Module 20 — Persistence Techniques: Complete Deep Guide
21. Supplementary Module 21 — Windows Internals for Security
22. Supplementary Module 22 — Windows Registry: Deep Security Guide
23. Module 23 — Final SOC Lab Capstone & Attack-Simulation Project
24. Supplementary Module 24 — Windows Active Directory Enumeration & Kerberos
25. Supplementary Module 25 — Windows Web Server & IIS Security
26. Supplementary Module 26 — Advanced Windows Privilege Escalation
27. Supplementary Module 27 — Advanced Active Directory Attack Paths
28. Supplementary Module 28 — Windows Credential Architecture & Lateral Movement
29. Supplementary Module 29 — Windows Forensic Artefacts & Defensive Hardening

## Skills covered

| Skill area | Red Team understanding | Blue Team application |
| --- | --- | --- |
| Windows internals | Understand process, token and DLL abuse concepts | Inspect process behavior and integrity boundaries |
| PowerShell and CMD | Understand command execution and scripting tradecraft | Automate checks and investigate command activity |
| Registry and persistence | Recognise common auto-start mechanisms | Audit and detect unexpected persistence |
| Windows logs | Understand which actions generate telemetry | Query, correlate and preserve event evidence |
| Networking | Understand routes, services and command-and-control concepts | Investigate connections, DNS and firewall activity |
| Privileges | Assess permission boundaries and misconfigurations | Harden accounts, tokens and service permissions |
| AI-era threats | Understand emerging attacker use cases | Apply telemetry-driven detection and response |

## Technical references

Use current vendor documentation when a command, event ID, policy or feature depends on the Windows build or product version.

- [Microsoft Learn — Sysmon events](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events)
- [Microsoft Sysinternals — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Learn — PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1)
- [Microsoft Learn — Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)

## Source-version notes

The imported source describes Windows 11 24H2, AI-assisted threat scenarios, Sliver/Havoc command-and-control awareness and Microsoft Sentinel. These are retained as source context, not independently verified compatibility or current-product guidance. Check vendor documentation before relying on version-specific steps.

<blockquote>
<b>Original source page:</b> [temp — Complete Course: Penetration Testing + Blue Teaming](https://app.notion.com/p/4227cb933e3180d49a49fa759b5c112e)

<b>Attribution:</b> This reference preserves the useful course scope and source context while removing the old roadmap graphic and duplicate overview wording.
</blockquote>

## Remaining depth gaps — advanced follow-up

These topics are introduced in the appendices, but still need dedicated practical workflows/labs before treating them as fully mastered:

1. <b>Windows privilege escalation:</b> Named-pipe impersonation, primary vs impersonation tokens, token duplication and the exact prerequisites/mitigations for high-impact privileges.
2. <b>Active Directory:</b> Read-only ACL enumeration and effective-right validation; DCSync/replication-right review; trust-direction/cross-domain paths; practical SMB signing, LDAP signing/channel-binding and NTLM-relay prerequisite checks.
3. <b>Credential architecture:</b> DPAPI master-key lifecycle, cached domain logons, LSA Secrets, Protected Users, Credential Manager and Windows LAPS password-read auditing.
4. <b>Lateral movement:</b> Evidence-led detection workflows for service/PsExec execution, remote scheduled tasks, WMI/DCOM, WinRM, RDP and OpenSSH, including source/destination correlation.
5. <b>Forensic analysis:</b> Parsing and correlating MFT/USN, Prefetch, Amcache, Shimcache, SRUM, Registry and EVTX artefacts with a defensible timeline and collection/chain-of-custody procedure.
6. <b>IIS/web testing:</b> Safe, request-by-request labs for CSRF, CORS, SSRF, HTTP request smuggling and [ASP.NET](http://ASP.NET) deserialization; the current appendix gives the assessment concepts and controls, not a complete test playbook.

<b>Study rule:</b> Treat these as depth gaps, not proof that the topics are absent. Build each lab in an isolated environment, document expected telemetry and cleanup, and only then promote the workflow into the main Operator Playbook.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 26 — ADVANCED WINDOWS PRIVILEGE ESCALATION</summary>

<b>Purpose:</b> Extend Module 13 with service permissions, token security, named pipes, UAC, DLL loading and kernel/driver assessment.

> <b>Lab scope:</b> Read-only checks first. Use a disposable VM for configuration changes. Never load an untrusted driver or alter production service permissions.

## 1. Prove the escalation chain

A finding needs: current identity and token → weak permission/configuration → privileged process that consumes it → reachable trigger/prerequisites → demonstrated impact. A suspicious setting alone is not proof.

## 2. Service DACLs versus file ACLs

Service DACLs control service actions (query, start, stop, change configuration, delete and change security). Binary/parent-directory ACLs control file replacement. The service account determines execution identity. These are separate controls.

```powershell
sc.exe query state= all
sc.exe qc Spooler
sc.exe sdshow Spooler
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName, PathName
```

<b>Process:</b> <code>sc.exe query</code> enumerates service states; <code>sc.exe qc</code> reads the selected service's configuration; <code>sc.exe sdshow</code> returns its service security descriptor (SDDL); CIM provides a structured inventory of service name, state, start mode, account and binary path.

<b>Expected output:</b> Service records plus an SDDL string. The SDDL must be decoded to identify the trustee and granted service-specific rights.

<b>Next:</b> Check <code>SERVICE_CHANGE_CONFIG</code>, write-DACL/owner rights, executable and parent-folder ACLs, dependencies and service account. A start/stop right alone is not equivalent to configuration control.

<b>If no service/permission denied:</b> Confirm service name and local host, check read permissions and preserve the exact SDDL. Do not modify the service to test the finding.

Check who can change service configuration, who can modify the binary or parent path, the service account, dependencies and DLL paths. SERVICE\_START or SERVICE\_STOP alone is not equivalent to SERVICE\_CHANGE\_CONFIG. Decode the access mask and ACE before concluding.

## 3. Tokens, named pipes and impersonation

| Token type | Meaning |
| --- | --- |
| Primary | Security context assigned to a process |
| Impersonation | Security context a thread uses while acting for a client |
| Identification | Identifies a client but does not permit full impersonation |
| Restricted | Removes or restricts rights for a process or thread |

Token duplication creates another token object. Its usefulness depends on token type, impersonation level, privileges, access checks and the API operation.

Named pipes are IPC channels. A server may impersonate a client after connection/authentication. SeImpersonatePrivilege is relevant, but its presence alone does not prove escalation. Verify client identity, impersonation level, server context and protections.

## 4. High-impact privileges

| Privilege | Security significance |
| --- | --- |
| SeImpersonatePrivilege | May permit impersonation of an authenticated client |
| SeAssignPrimaryTokenPrivilege | May permit assigning a primary token in supported operations |
| SeBackupPrivilege | Supports backup-style access beyond ordinary file ACL checks |
| SeRestorePrivilege | Supports restore operations and certain ownership/ACL changes |
| SeTakeOwnershipPrivilege | Allows taking ownership of securable objects |
| SeDebugPrivilege | Can allow debugging other processes, subject to protections |
| SeLoadDriverPrivilege | Allows loading drivers under defined conditions |

```shell
whoami /all
whoami /priv
```

<b>Process:</b> <code>whoami /all</code> displays the current security principal, SID, group SIDs, privilege list and integrity label. <code>whoami /priv</code> focuses on privileges and their current enabled/disabled state.

<b>Expected output:</b> User/group SIDs, integrity level (for example Medium or High) and privilege states.

<b>Next:</b> Compare a normal process with an explicitly elevated lab process. For a suspected escalation path, verify that the privilege is enabled and that all documented prerequisites and protected-process boundaries apply.

<b>If output is unexpected:</b> Check which shell/process is being queried; a new elevated process has a different token from an already-open non-elevated shell.

## 5. UAC and integrity levels

UAC commonly gives administrators a filtered token for ordinary activity. Elevation creates a higher-integrity process with an administrative token. Membership in Administrators does not mean the current process is elevated. Medium-integrity processes cannot normally write to high-integrity objects.

```shell
whoami /groups
whoami /priv
```

<b>Process:</b> <code>whoami /groups</code> lists group SIDs and attributes, including the mandatory integrity label. <code>whoami /priv</code> lists privileges and whether each is enabled.

<b>Expected output:</b> Group membership/attributes, integrity label and privilege states for the current process token.

<b>Next:</b> Compare a standard session with a deliberately elevated lab session and note which groups/privileges change. Do not infer elevation from account name alone.

<b>If the token looks unchanged:</b> Open a new shell using the intended logon/elevation context and rerun; existing processes keep their existing tokens.

## 6. DLL search order

A DLL search-order issue exists when a privileged application may load a library from a location an untrusted user can modify. Identify the process/account, library name, search order, writable searched directories and whether fully qualified paths/safe search settings are used. A writable directory alone is not proof.

## 7. Kernel and driver triage

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
Get-CimInstance Win32_SystemDriver |
    Select-Object Name, State, StartMode, PathName
Get-HotFix | Sort-Object InstalledOn -Descending |
    Select-Object -First 20 HotFixID, InstalledOn
```

<b>Process:</b> The first CIM query reads OS caption/version/build/architecture; the second inventories installed driver services and their state/start mode/path; <code>Get-HotFix</code> lists hotfix records exposed by Windows.

<b>Expected output:</b> OS build context, driver names/paths/states and a list of recent hotfix identifiers/dates.

<b>Next:</b> Match the exact build, architecture, component and driver version to a vendor security advisory. Verify signature/publisher and applicable driver blocklist/application-control policy.

<b>If incomplete:</b> Check permissions, CIM availability and whether the driver is represented as a system-driver service. Hotfix listings alone do not prove every component is patched.

Match the exact build, architecture and component to a vendor advisory. Verify driver version, publisher, signature and load configuration. Check applicable vulnerable-driver blocklists and application-control policy. Hotfix listings alone may not prove every component's patch state.

## 8. Evidence and remediation

Record hostname/build, identity, token state, object path, exact ACL/SDDL, privileged consumer, inheritance, prerequisites, impact and confidence. Recommend least privilege, protected executable directories, corrected service/task ACLs, signed/patched drivers and removal of unnecessary privileges.

<b>Module summary:</b> Service DACLs differ from file ACLs; token type and impersonation level matter; UAC and protected processes affect access; DLL/kernel findings require a demonstrated path and exact version match.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 27 — ADVANCED ACTIVE DIRECTORY ATTACK PATHS</summary>

<b>Purpose:</b> Extend Module 24 with AD permissions, delegation, AD CS, GPOs, gMSA, LAPS, replication rights, trusts and relay prerequisites.

> <b>Scope:</b> Read-only review in an authorised AD lab or assessment. Do not modify production ACLs, templates or trust settings during enumeration.

## 1. AD object permissions

An AD object security descriptor contains a DACL. Important rights include:

| Right | Meaning / risk |
| --- | --- |
| GenericAll | Broad control over an object |
| GenericWrite | Write access to permitted attributes |
| WriteDACL | Can modify the object's DACL |
| WriteOwner | Can change owner under applicable rules |
| ForceChangePassword / Reset Password | Can reset a target password if the extended right is effective |
| Replication rights | May permit directory replication and exposure of credential material |

Validate principal, target, inheritance, attribute scope, nested group membership and target sensitivity. BloodHound paths are leads; validate important edges against the actual AD security descriptor.

## 2. Kerberos delegation

| Type | Meaning | Review |
| --- | --- | --- |
| Unconstrained | Service may receive forwardable user credentials for delegation | Broad exposure if the service host is compromised |
| Constrained | Delegation limited to configured services | Allowed SPNs, protocol transition and account control |
| Resource-based constrained delegation (RBCD) | Resource controls which principals may delegate to it | Who can modify the resource object's delegation attribute |

```powershell
Get-ADComputer -Filter * -Properties TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo |
    Select-Object Name, TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo
Get-ADUser -Filter * -Properties TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo |
    Select-Object SamAccountName, TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo
```

<b>Process:</b> The two AD cmdlets query computer and user objects separately, request the delegation-related attributes and select only those fields for display. The ActiveDirectory module and domain read access are required.

<b>Expected output:</b> Accounts/computers with their unconstrained/constrained delegation flags and allowed-to-delegate SPNs. Empty values are common and not necessarily errors.

<b>Next:</b> Determine delegation type, target SPNs, account sensitivity, who can modify the attributes and whether the configuration is required. Assess resource-based constrained delegation separately; this query does not enumerate every RBCD edge.

<b>If no output/error:</b> Check domain connectivity, module import, permissions and whether the domain contains matching objects. Use a scoped filter on a large domain.

## 3. AD Certificate Services (AD CS)

AD CS issues certificates that can authenticate users, computers and services. Templates define enrollment rights, subject information, key usage and application policies.

Review who can enroll/modify templates; requester-controlled subject or alternative-name fields; client-authentication purpose; approval/signature requirements; CA ownership/private-key protection; enrollment-agent permissions; and auditing.

```shell
certutil -config - -ping
certutil -template
```

<b>Process:</b> <code>certutil -config - -ping</code> discovers/pings enterprise certification authorities available to the host. <code>certutil -template</code> queries certificate-template information.

<b>Expected output:</b> CA configuration/availability and template names/details that the current host can enumerate.

<b>Next:</b> Review template enrollment/modify rights, subject/SAN control, EKUs (especially client authentication), approval/signature requirements, CA permissions and private-key protection. Validate a complete abuse path before reporting.

<b>If no CA/templates appear:</b> Check domain membership, DNS, RPC/AD connectivity, permissions and whether AD CS is deployed. No output may simply mean no enterprise CA is available to that host.

## 4. Group Policy Objects (GPOs)

A GPO has a Group Policy Container (GPC) in AD and a Group Policy Template (GPT) in SYSVOL. Review who can edit the GPO, change its DACL or link it; which systems receive it; scripts/tasks it configures; and SYSVOL file permissions.

```powershell
Get-GPO -All | Select-Object DisplayName, Id, GpoStatus
Get-GPPermission -All -Guid '<GPO-GUID>' -DomainName '<domain.example>'
```

<b>Process:</b> <code>Get-GPO -All</code> lists GPO display names, GUIDs and status. <code>Get-GPPermission</code> queries the principals and permission levels on the specified GUID; it requires the GroupPolicy module (normally installed through RSAT/GPMC).

<b>Expected output:</b> GPO inventory and trustees/permission levels for the selected GPO.

<b>Next:</b> Review who can edit the GPO, change its DACL or link it to an OU/domain; separately inspect the corresponding SYSVOL files and which computers/users receive the policy.

<b>If command/module fails:</b> Import/check GroupPolicy, use a valid GPO GUID and domain FQDN, confirm DC connectivity and read rights. This command does not show every GPO link or SYSVOL ACL.

## 5. gMSA and Windows LAPS

```powershell
Get-ADServiceAccount -Filter * -Properties Enabled, PrincipalsAllowedToRetrieveManagedPassword, ServicePrincipalNames |
    Select-Object Name, Enabled, PrincipalsAllowedToRetrieveManagedPassword, ServicePrincipalNames
```

<b>Process:</b> <code>Get-ADServiceAccount</code> queries group Managed Service Account objects and requests enabled state, allowed password-retrieval principals and SPNs. It does not retrieve the managed password.

<b>Expected output:</b> gMSA names, enabled state, allowed retrieval principals and associated SPNs.

<b>Next:</b> Confirm each retrieval principal is an authorised service host, remove stale/broad access through change control, and review service ownership and SPN necessity. Review Windows LAPS policy and password-read permissions separately; LAPS is not a gMSA.

<b>If no results:</b> Check AD module/domain connectivity, object existence and read permissions. A domain may not use gMSAs.

Windows LAPS manages and backs up local administrator passwords to supported directory services. Review deployment health, password-access groups, retrieval/expiration auditing, and whether legacy Microsoft LAPS and Windows LAPS are distinguished. LAPS reduces shared local-password reuse; it does not replace least privilege.

## 6. DCSync and replication rights

DCSync abuses directory replication permissions to request directory data as though the requester were a domain controller. Review principals with Replicating Directory Changes, Replicating Directory Changes All and (where relevant) Replicating Directory Changes In Filtered Set. Check direct/nested group assignments, inheritance and domain scope. Restrict these rights to authorised replication identities.

## 7. Domain trusts

A trust establishes an authentication relationship; it does not grant every user access to every resource. Review trust direction/type, transitivity, selective authentication, SID filtering, cross-domain group membership, delegation paths and monitoring of trust changes. Validate with Active Directory Domains and Trusts or approved inventory tooling.

## 8. SMB signing, LDAP signing/channel binding and NTLM

| Control | Assessment question |
| --- | --- |
| SMB signing | Is signing required on relevant clients and servers? |
| LDAP signing | Are unsigned/simple binds blocked where required? |
| LDAP channel binding | Is channel binding enforced compatibly? |
| NTLM restrictions | Where is NTLM still required, and is usage audited? |

Relay feasibility depends on authentication protocol, signing/channel-binding requirements, target configuration, name-resolution paths and credential exposure. NTLM being enabled alone does not prove relayability.

## 9. AD evidence checklist

Record domain/forest scope, high-value identities, ACL findings (principal/target/right/inheritance), delegation type and SPNs, AD CS template/CA permissions, GPO edit/link/SYSVOL permissions, gMSA retrieval principals, LAPS permissions, replication rights, trust configuration, SMB/LDAP signing, NTLM policy, impact and remediation.

<b>Module summary:</b> AD attack paths often involve object permissions and control-plane settings, not just passwords. Assess delegation, AD CS, GPOs, gMSA, LAPS, replication rights and trust boundaries together.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 28 — WINDOWS CREDENTIAL ARCHITECTURE & LATERAL MOVEMENT</summary>

<b>Purpose:</b> Explain where Windows authentication material is handled, which protections apply, and how to assess remote-administration paths.

> <b>Scope:</b> Use read-only checks and approved accounts. Do not dump LSASS, export credential stores, extract hashes or reuse credentials outside the authorised lab.

## 1. Credential stores and components

| Component | Role | Assessment focus |
| --- | --- | --- |
| SAM hive | Local account database information | Protect hive files and backups |
| SYSTEM hive | System configuration and boot-key-related material | Restrict offline access |
| SECURITY hive | Local security policy and LSA-related secret material | Protect hive files and backups |
| LSASS | Local Security Authority and authentication functions | Enable supported process/credential protections |
| LSA Secrets | Certain service/system secrets | Limit privileged access |
| Credential Manager / Windows Vault | Saved credentials | Review saved targets and profile access |
| DPAPI | Protects application/user secrets using user or machine context | Protect profiles, master keys and backups |
| Cached domain logons | Supports sign-in when a DC is unavailable | Apply policy for endpoint risk |
| Kerberos tickets | Support Kerberos authentication | Review lifetime, delegation and privileged logons |

Treat SAM, SYSTEM and SECURITY copies/backups as credential-bearing material. Routine assessment verifies protection and ACLs; it does not extract contents.

## 2. LSA protection and Credential Guard

LSA protection helps prevent unprotected processes from reading/injecting into LSASS. Credential Guard uses virtualization-based security to isolate selected secrets. Hardware, Secure Boot and OS support affect availability. Credential Guard does not protect every credential type, protocol or application, and does not neutralise a compromised logged-on session.

```powershell
Get-CimInstance -Namespace 'root\Microsoft\Windows\DeviceGuard' -ClassName Win32_DeviceGuard -ErrorAction SilentlyContinue |
    Select-Object VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name RunAsPPL -ErrorAction SilentlyContinue
```

<b>Process:</b> Queries the Device Guard WMI/CIM class for virtualization-based security state and configured/running security services, then reads the <code>RunAsPPL</code> registry value if present.

<b>Expected output:</b> VBS status, configured/running security-service indicators and the LSA protection configuration value where exposed.

<b>Next:</b> Compare configured and running state, OS/hardware support, Secure Boot and the organisation's baseline. Validate with the supported Windows Security/Device Guard status and relevant event records.

<b>If no output:</b> Check whether the Device Guard namespace/class exists on this OS, privileges and whether the feature is supported. A missing registry value or configured value alone does not prove effective protection.

## 3. Credential Manager and Kerberos review

```shell
cmdkey /list
klist
klist sessions
```

<b>Process:</b> <code>cmdkey /list</code> lists saved credential target entries; <code>klist</code> displays Kerberos tickets in the current logon session; <code>klist sessions</code> lists logon sessions.

<b>Expected output:</b> Credential target names/metadata, ticket principals/SPNs, validity times and session identifiers. Output depends on the current user/session.

<b>Next:</b> Confirm whether saved targets and tickets are expected for the account and host. Correlate privileged logons with endpoint trust and delegation policy.

<b>If empty:</b> The current session may have no saved targets/tickets. Check the correct logon session and permissions; do not infer that the machine has no credentials.

Review whether saved targets are required, whether credentials are privileged, whether tickets are expected, and whether privileged users sign in to lower-trust endpoints.

## 4. DPAPI and authentication protocols

DPAPI protects application secrets using Windows-managed cryptography tied to a user or machine context. An encrypted blob is not itself a vulnerability. Review plaintext copies in logs/config/temp files, profile-backup ACLs and service identity use. Do not copy master keys or decrypted secrets into notes.

| Protocol | Purpose | Security note |
| --- | --- | --- |
| Kerberos | Ticket-based domain authentication | Review delegation, SPNs and ticket exposure |
| NTLM | Challenge-response authentication | Legacy use can create relay/credential-exposure risks |
| Negotiate | Selects an available package, commonly Kerberos or NTLM | Verify which protocol was actually negotiated |
| CredSSP | Delegates credentials to a remote host | Treat delegation and host trust as sensitive |
| Local account | Authenticates against local account database | Avoid shared passwords; use Windows LAPS |

NTLM is not automatically relayable. Evaluate SMB signing, LDAP signing/channel binding, Extended Protection, target configuration and the actual authentication flow.

## 5. Lateral movement — remote execution surface

| Method | Component | What to review |
| --- | --- | --- |
| SMB administration | SMB shares/admin shares | Share and NTFS ACLs, firewall scope |
| Service-based execution | Service Control Manager | Who can create/change services and run-as account |
| WMI/DCOM | WMI and RPC/DCOM | Namespace permissions, firewall and account rights |
| Scheduled tasks | Task Scheduler | Remote task ACL, principal, action and audit events |
| WinRM / PowerShell remoting | WS-Management | Listener scope, auth, endpoint ACL and JEA |
| RDP | Remote Desktop Services | Allowed groups, NLA, MFA and logon events |
| OpenSSH | SSH Server | Keys, allowed users/groups, host keys and logs |

```powershell
Test-WSMan -ComputerName '<lab-host>'
Get-SmbConnection
Get-SmbShare -ErrorAction SilentlyContinue
```

<b>Process:</b> <code>Test-WSMan</code> sends a WS-Management identification request to the named remote host. <code>Get-SmbConnection</code> lists SMB client sessions from the current computer; <code>Get-SmbShare</code> lists shares hosted locally.

<b>Expected output:</b> WSMan protocol/identity information (if reachable), current SMB client sessions and local share definitions.

<b>Next:</b> For WinRM, validate authentication and endpoint authorisation separately. For SMB, map remote connections to the target and review share plus NTFS permissions.

<b>If empty/error:</b> Check DNS, route, firewall, listener/service, authentication and cmdlet availability. These SMB cmdlets show local client/server views, not a remote server's full share list.

```shell
qwinsta
query user
net use
```

<b>Process:</b> <code>qwinsta</code> and <code>query user</code> display Remote Desktop/terminal sessions on the local host; <code>net use</code> lists mapped or connected network resources.

<b>Expected output:</b> Session names/IDs/users/states and network share mappings.

<b>Next:</b> Correlate unexpected sessions with Security 4624 logon type/source and approved remote-administration activity. A session listing does not prove malicious access.

<b>If no output/access denied:</b> Check whether the host supports the command, whether sessions exist and whether permissions permit querying remote sessions.

## 6. Telemetry and hardening

| Evidence | Indicator |
| --- | --- |
| Security 4624 / 4625 | Successful/failed logons; inspect logon type/source |
| Security 4648 | Explicit-credential logon |
| Security 4672 | Special privileges assigned to a logon |
| Security 4697 / System 7045 | Service installation, if audited |
| Security 4698 | Scheduled task created |
| Security 4688 | Process creation, if enabled |
| PowerShell 4103 / 4104 | Module/script-block logging, if configured |
| WinRM / TerminalServices logs | Remote-management and RDP activity |
| Sysmon 1 / 3 | Process creation/network connection, if configured |

Correlate time, account, source/destination host, process and service/task. Event availability varies by version and audit configuration.

Hardening: unique local admin passwords with LAPS; dedicated admin workstations; LSA protection/Credential Guard where compatible; staged NTLM reduction; SMB signing; LDAP signing/channel binding; management-network restrictions for WinRM/RDP/WMI/SMB; JEA; monitoring of service/task changes and remote logons.

<b>Module summary:</b> Know where credentials are handled, understand protection limits, distinguish Kerberos/NTLM/Negotiate/CredSSP, and treat remote administration as a legitimate capability requiring strong access controls and telemetry.

</details>

<details>
<summary>SUPPLEMENTARY MODULE 29 — WINDOWS FORENSIC ARTEFACTS & DEFENSIVE HARDENING</summary>

<b>Purpose:</b> Practical reference for Windows endpoint artefacts, event evidence and defensive controls.

> <b>Evidence rule:</b> Preserve original evidence. Record host, time zone, collection time, command, operator and hash where applicable. Do not clear logs or alter timestamps during investigation.

## 1. Core forensic artefacts

| Artefact | What it can help establish | Limitation |
| --- | --- | --- |
| \$MFT | NTFS file records, names, metadata and timestamps | Timestamps can be altered |
| \$UsnJrnl | NTFS file create/delete/rename change records | Records roll over; not a full audit trail |
| Prefetch | Evidence an application may have executed and loading details | May be disabled/absent |
| Amcache | Application inventory and execution-related metadata | Not definitive proof of execution |
| Shimcache | Compatibility-related application path metadata | Entry alone is not proof of execution |
| SRUM | Resource-usage and application/network records | OS, retention and collection affect coverage |
| EVTX | Authentication, process, service, task and system events | Only configured providers record activity |
| PowerShell history | Interactive command history | Can be incomplete; separate from script-block logging |
| Registry hives | User, system, service, startup and configuration state | Current state may differ from historical state |
| Volume Shadow Copies | Previous versions of files and some historical state | May be absent or incomplete |
| Recycle Bin | Deleted-file metadata/content | Not every deletion uses it |

## 2. Common locations

| Artefact | Common location |
| --- | --- |
| Prefetch | C:\\Windows\\Prefetch |
| Amcache | C:\\Windows\\AppCompat\\Programs\\Amcache.hve |
| SRUM | C:\\Windows\\System32\\sru\\SRUDB.dat |
| PowerShell history | %APPDATA%\\Microsoft\\Windows\\PowerShell\\PSReadLine\\ConsoleHost\_history.txt |
| Event logs | C:\\Windows\\System32\\winevt\\Logs |
| Recycle Bin | C:\$Recycle.Bin |
| User NTUSER.DAT | User profile root |
| SYSTEM/SOFTWARE/SAM/SECURITY | C:\\Windows\\System32\\config |
| USN Journal | NTFS volume metadata |

Paths vary by OS, profile and configuration. Confirm the actual location before collection.

## 3. Safe artefact discovery

```powershell
$paths = @(
    "$env:windir\Prefetch",
    "$env:windir\AppCompat\Programs\Amcache.hve",
    "$env:windir\System32\sru\SRUDB.dat",
    "$env:windir\System32\winevt\Logs",
    "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"
)
foreach ($path in $paths) {
    Get-Item -LiteralPath $path -Force -ErrorAction SilentlyContinue |
        Select-Object FullName, Length, LastWriteTime
}
```

<b>Process:</b> Builds a list of common Prefetch, Amcache, SRUM, EVTX and PSReadLine history paths. For each path, <code>Get-Item -Force</code> attempts to read metadata; <code>-ErrorAction SilentlyContinue</code> suppresses missing-path/access errors.

<b>Expected output:</b> Existing path, size and last-write time. Missing paths are omitted and do not prove the artefact never existed.

<b>Next:</b> Record the host, collection time/time zone and file metadata; use a forensically sound acquisition workflow before parsing or copying evidence.

<b>If no output:</b> Check OS version, actual profile path, artefact availability, permissions and whether the source volume is NTFS. Remove error suppression during troubleshooting.

```shell
fsutil usn queryjournal C:
vssadmin list shadows
wevtutil el
```

<b>Process:</b> <code>fsutil usn queryjournal</code> reads USN Journal metadata for the volume; <code>vssadmin list shadows</code> lists available Volume Shadow Copies; <code>wevtutil el</code> lists registered event-log channels.

<b>Expected output:</b> Journal ID/size/range information, shadow-copy entries and event-log names. These commands do not export the full journal, shadow contents or EVTX data.

<b>Next:</b> Preserve relevant volumes/logs using approved forensic acquisition procedures, record retention/rollover limits and hash collected files.

<b>If no results:</b> Check NTFS volume, journal availability, shadow-copy configuration, privileges and whether the system has retained the data.

## 4. Event-log triage

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625, 4648, 4672, 4688, 4697, 4698
    StartTime = (Get-Date).AddHours(-24)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName, MachineName
```

<b>Process:</b> <code>Get-WinEvent -FilterHashtable</code> asks the Windows Event Log service for Security events with the selected IDs and a start time 24 hours before execution. <code>Select-Object</code> displays time, ID, provider and host; the full event message is not selected.

<b>Expected output:</b> Matching event records from the current Security log. No record may mean no event, disabled auditing, rollover, access denial or a different time window.

<b>Next:</b> Open the raw event/XML to inspect account, logon type, source address, process and target fields; correlate related events into a timeline.

<b>If no output/error:</b> Check Security log access, audit policy, retention, system clock/time zone and the exact event IDs. Do not treat an empty result as proof of no activity.

## 5. PowerShell and script telemetry

| Control | Purpose |
| --- | --- |
| Module logging | Records configured module/pipeline activity |
| Script-block logging | Records processed script-block content |
| Transcription | Records session input/output to configured locations |
| AMSI | Interface for antimalware scanning of supported content |
| PSReadLine history | Stores interactive command history |
| PowerShell Operational log | Stores PowerShell provider events |

PSReadLine history is not a replacement for script-block logging. AMSI is not a complete event log. Configure logging centrally and protect transcript locations.

## 6. Defender and Attack Surface Reduction (ASR)

```powershell
Get-MpComputerStatus |
    Select-Object AntivirusEnabled, RealTimeProtectionEnabled,
        BehaviorMonitorEnabled, IoavProtectionEnabled,
        IsTamperProtected, AntivirusSignatureLastUpdated
Get-MpPreference |
    Select-Object AttackSurfaceReductionRules_Ids,
        AttackSurfaceReductionRules_Actions,
        ExclusionPath, ExclusionProcess, ExclusionExtension
```

<b>Process:</b> <code>Get-MpComputerStatus</code> reads Defender protection/status properties; <code>Get-MpPreference</code> reads preference values including ASR rule IDs/actions and configured exclusions.

<b>Expected output:</b> Antivirus/real-time protection state, signature update time, ASR identifiers/actions and exclusion lists where supported.

<b>Next:</b> Compare effective configuration with the approved baseline and central Intune/Group Policy policy. Investigate broad or unexplained exclusions and review Defender Operational events.

<b>If cmdlets are missing/blocked:</b> Check Defender platform/module, OS support, privileges, tamper protection and whether another endpoint security product or central policy controls the settings. Local preference output may not show every centrally enforced state.

Review real-time/tamper protection, narrow and justified exclusions, ASR audit/block mode, and central monitoring. Broad or unexplained exclusions reduce visibility and protection.

## 7. AppLocker and WDAC

| Technology | Purpose |
| --- | --- |
| AppLocker | Allows/denies apps and scripts based on rules and identity |
| WDAC / App Control for Business | Controls which applications and drivers are trusted |

```powershell
Get-AppLockerPolicy -Effective -Xml
```

<b>Process:</b> <code>Get-AppLockerPolicy -Effective -Xml</code> reads the effective AppLocker policy applied to the host and emits it as XML. It is a read-only policy query.

<b>Expected output:</b> XML rule collections for executable, script, Windows Installer, DLL and packaged-app rules where configured.

<b>Next:</b> Determine whether enforcement is active or audit-only; inspect default/exception rules, publisher/path/hash conditions, writable allowed directories and AppLocker event logs. Assess WDAC separately.

<b>If empty/error:</b> Check edition/support, AppLocker service/policy configuration, permissions and whether the policy is managed centrally. An empty policy is not evidence that WDAC is disabled.

## 8. Audit policy and Sysmon

```shell
auditpol /get /category:*
```

<b>Process:</b> <code>auditpol /get /category:*</code> queries the current system's Advanced Audit Policy subcategories and reports success/failure auditing settings.

<b>Expected output:</b> A list of audit categories/subcategories with Success, Failure or No Auditing states.

<b>Next:</b> Compare relevant subcategories (logon, account management, process creation, policy change, privilege use) with the logging requirements; validate by generating a benign test event and checking the log.

<b>If access is denied:</b> Run from an approved administrative context or record the access limitation. Also check whether Group Policy/MDM refreshes the effective audit settings.

High-value areas: logon/account logon; account and group management; process creation; file-share/object access where justified; policy changes; privilege use; service installation and scheduled-task changes.

Sysmon is an optional Sysinternals service/driver. Common event categories include process creation, network connections, driver/image loads, file creation and registry changes. Coverage depends on configuration. Review version, exclusions, event volume, retention and forwarding.

## 9. Defensive control matrix

| Control | Purpose | Validation evidence |
| --- | --- | --- |
| Defender | Endpoint malware/behaviour protection | Status, detections and policy |
| ASR | Reduce common attack behaviours | Rule IDs, audit/block actions |
| AppLocker / WDAC | Application and driver control | Effective policy and events |
| Credential Guard | Isolate selected secrets using VBS | Device Guard status |
| LSA protection | Protect LSASS from unprotected access | Effective state and events |
| Windows LAPS | Unique managed local admin passwords | Policy, directory ACL and retrieval audit |
| Windows Firewall | Restrict host network exposure | Effective profiles/rules/logs |
| Advanced Audit Policy | Generate security telemetry | auditpol output and event validation |
| PowerShell logging | Improve script visibility | Policy and Operational events |
| Sysmon | Detailed endpoint telemetry | Configuration and event stream |

## 10. Incident-triage sequence

```txt
Confirm scope and preserve system state
→ record host identity, time zone and clock context
→ identify users, sessions and privileged accounts
→ preserve Security, System, PowerShell and Sysmon logs
→ inventory services, tasks, drivers and network connections
→ identify relevant file-system and registry artefacts
→ correlate events into a timeline
→ document gaps, confidence and alternative explanations
→ recommend containment/remediation through the incident owner
```

<b>How to follow the sequence:</b> Establish scope and time context first; identify identities/sessions; preserve relevant central and local logs; inventory volatile process/network/service/task state; collect file-system/Registry artefacts; then correlate into a timeline. Containment and eradication decisions belong to the incident owner and must account for evidence preservation and business impact.

<b>Expected result:</b> A timeline with source references, confidence levels, collection gaps and a documented containment/remediation recommendation.

<b>If evidence is missing:</b> Record the source, policy, retention or access limitation. Do not infer that an event did not happen simply because the artefact is unavailable.

<b>Module summary:</b> Artefacts have different evidentiary value and limitations. Preserve before remediation. Validate Defender, ASR, AppLocker/WDAC, LAPS, Credential Guard and logging through effective state and telemetry. A missing event does not prove an action did not occur.

</details>
