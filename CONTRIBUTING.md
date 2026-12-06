# Study Notes Maintenance Guide

This guide keeps the repository consistent, readable, and easy to navigate as the study material grows.

## Repository structure

Keep content inside the correct operating-system folder:

- `cyber_security/linux/` — Linux-only commands, concepts, assessment workflows, and Linux privilege escalation.
- `cyber_security/windows/` — Windows-only commands, concepts, CMD, PowerShell, and Windows security workflows.
- `cyber_security/README.md` — index for the operating-system study areas.
- Root `README.md` — the single entry point for the entire repository.

Do not mix operating-system-specific instructions in the same lesson. If a workflow crosses operating systems, explain the transition and link to the relevant OS notes.

## File roles

- **README.md:** Navigation only. Explain what the folder contains, where to start, and link to the detailed notes.
- **All-in-One notes:** Consolidated reference, organised into ordered modules and collapsible topics where useful.
- **Dedicated course notes:** Detailed, beginner-to-advanced explanations, guided examples, and practical exercises.
- **CONTRIBUTING.md:** Standards for adding and maintaining content.

Avoid creating multiple files that explain the same topic. Keep one authoritative explanation and link to it from other locations.

## Naming and organisation

- Use lowercase snake_case for new general Markdown filenames, for example `linux_network_enumeration.md`.
- Preserve existing filenames when renaming would break established links; update every reference if a rename is necessary.
- Use numbered module titles when learning order matters.
- Keep headings descriptive and consistent. Avoid vague headings such as "Other", "Misc", or "Useful stuff".
- Place content in the folder that matches its operating system and purpose.

## Writing standard

- Keep explanations point-to-point and beginner-friendly.
- Expand acronyms on first use, for example, **ACL (Access Control List)**.
- Explain what a command does, why it is used, important options, and when it is appropriate.
- For complex commands, explain the process step by step, expected output, how to interpret it, limitations, and common errors.
- Use concise tables for quick comparisons and fenced code blocks with language identifiers for commands.
- Use collapsible `<details>` sections for long lessons, not for every short paragraph.
- Keep module summaries and navigation visible outside collapsed sections.
- Use relative Markdown links for files and heading links for sections. When changing a heading, check and update links that target it.
- Prefer cross-links over duplicated explanations.

## Technical quality checks

Before committing an update:

1. Verify command syntax and tool availability for the stated operating-system/tool version.
2. Check prerequisites, permissions, and expected output.
3. Distinguish an observation from a confirmed finding.
4. Check spelling, formatting, code fences, tables, and collapsible-section pairs.
5. Verify internal links and relative file paths.
6. Confirm the content belongs in the correct OS folder.
7. Avoid adding credentials, private data, real target information, or unnecessary sensitive output.

## Reporting an issue

If you find an incorrect command, outdated explanation, broken link, or unclear section, open an issue and include:

- The file and heading.
- What appears incorrect or unclear.
- The corrected behaviour or a reliable reference, if available.
- The operating-system or tool version, where relevant.

## Responsible use

All examples must support education and authorised security testing. Test only systems you own or have explicit permission to assess. Respect scope, exclusions, testing windows, and stop conditions. Do not contribute secrets, personal data, or material that encourages unauthorised access.
