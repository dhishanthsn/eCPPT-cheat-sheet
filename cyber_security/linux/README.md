# Linux Study Index

Linux-only study material for eCPPT preparation. Use this page as the entry point, then open the consolidated notes or jump directly to the module you need.

> **Scope:** Linux reconnaissance, enumeration, web assessment, initial access, Linux credentials, privilege escalation, post-exploitation, pivoting, automation, and assessment workflow. Windows and Active Directory material belongs in the separate [Windows study area](../windows/README.md).

## Quick access

<details>
<summary><strong>Open the complete Linux reference</strong></summary>

[**All-in-One Linux Notes**](./all_in_one_linux.md)

The consolidated reference contains collapsible modules, topic-level lessons, related-concept links, and the integrated IF/ELSE assessment workflow.

</details>

## Learning path

Follow this order for a complete assessment workflow:

**Discover → Enumerate → Assess → Validate access → Identify the host → Escalate → Re-enumerate → Pivot when justified → Verify → Report**

## Module navigation

Open the All-in-One Linux file and use these direct links to jump to a module.

### Phase 1 — Discovery and enumeration

1. [01 — Reconnaissance and OSINT](./all_in_one_linux.md#linux-module-01-reconnaissance-and-osint)
2. [02 — Scanning and Service Enumeration](./all_in_one_linux.md#linux-module-02-scanning-and-service-enumeration)

### Phase 2 — Application assessment

3. [03 — Web Application Testing](./all_in_one_linux.md#linux-module-03-web-application-testing)

### Phase 3 — Initial access and credentials

4. [04 — Exploitation and Initial Access](./all_in_one_linux.md#linux-module-04-exploitation-and-initial-access)
5. [05 — Linux Credential Attacks and Secrets](./all_in_one_linux.md#linux-module-05-credential-attacks-and-secrets)

### Phase 4 — Privilege escalation

6. [06 — Linux Privilege Escalation](./all_in_one_linux.md#linux-module-06-privilege-escalation)

### Phase 5 — Post-exploitation and internal access

7. [09 — Linux Post-Exploitation and Internal Enumeration](./all_in_one_linux.md#linux-module-09-post-exploitation-and-internal-enumeration)
8. [10 — Linux Pivoting and Tunneling](./all_in_one_linux.md#linux-module-10-pivoting-and-tunneling)

### Phase 6 — Automation and integrated workflow

9. [11 — Linux Automation and Tooling](./all_in_one_linux.md#linux-module-11-automation-and-tooling)
10. [12 — Linux Assessment Workflow](./all_in_one_linux.md#linux-module-12-assessment-workflow)

## Which module should I open?

| If your task is... | Start here |
|---|---|
| Discovering domains, hosts, and public information | [01 — Reconnaissance](./all_in_one_linux.md#linux-module-01-reconnaissance-and-osint) |
| Finding open ports and identifying services | [02 — Scanning](./all_in_one_linux.md#linux-module-02-scanning-and-service-enumeration) |
| Investigating an HTTP/HTTPS application | [03 — Web Testing](./all_in_one_linux.md#linux-module-03-web-application-testing) |
| Validating a possible entry point | [04 — Initial Access](./all_in_one_linux.md#linux-module-04-exploitation-and-initial-access) |
| Reviewing Linux passwords, keys, and secrets | [05 — Credentials](./all_in_one_linux.md#linux-module-05-credential-attacks-and-secrets) |
| Assessing a Linux privilege boundary | [06 — Privilege Escalation](./all_in_one_linux.md#linux-module-06-privilege-escalation) |
| Enumerating a host after access | [09 — Post-Exploitation](./all_in_one_linux.md#linux-module-09-post-exploitation-and-internal-enumeration) |
| Reaching an in-scope internal service | [10 — Pivoting](./all_in_one_linux.md#linux-module-10-pivoting-and-tunneling) |
| Automating repeatable checks | [11 — Automation](./all_in_one_linux.md#linux-module-11-automation-and-tooling) |
| Choosing the next step in an assessment | [12 — Assessment Workflow](./all_in_one_linux.md#linux-module-12-assessment-workflow) |

## IF / ELSE workflow

Use the [Module 12 Assessment Workflow](./all_in_one_linux.md#linux-module-12-assessment-workflow) as the decision-making guide.

- **IF** the target is not authorised or is outside scope → **STOP**.
- **ELSE IF** a service is exposed → enumerate that service and validate what it reveals.
- **ELSE IF** a weakness is supported by evidence → validate prerequisites and impact before proceeding.
- **ELSE IF** a shell is obtained → identify the operating system, user, groups, privileges, and network context.
- **ELSE IF** the host is Linux → follow the Linux privilege-escalation workflow.
- **ELSE IF** privileges or host access change → re-enumerate from the new context.
- **ELSE IF** an in-scope internal service requires a pivot → select and verify an approved tunnel.
- **ELSE** record the evidence, return to the relevant enumeration branch, or stop when scope/objectives require it.

**Core rule:** Every new shell, privilege level, or reachable host requires a fresh enumeration cycle. Do not treat a tool alert as proof; validate the finding manually.

## Study and navigation tips

- Expand one module at a time in the main notes to keep the page readable.
- Use the module's related-concept links to move between dependent topics.
- Learn the command purpose, options, expected output, interpretation, and limitations.
- Practise in an isolated lab or on systems you are explicitly authorised to assess.
- Keep host-specific evidence separate from reusable study notes.

[Return to Cybersecurity Index](../README.md) · [Return to Repository Home](../../README.md)
