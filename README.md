# eCPPT Study Repository

A structured, practical knowledge base for preparing for the **INE Certified Professional Penetration Tester (eCPPT)** certification.

This repository is organised for quick navigation, progressive learning, and focused revision. Start from the relevant index below instead of browsing files manually.

## Start here

| Study area | Open the index | Main reference |
|---|---|---|
| **Linux** | [Linux Study Index](./cyber_security/linux/README.md) | [All-in-One Linux Notes](./cyber_security/linux/all_in_one_linux.md) |
| **Windows** | [Windows Study Index](./cyber_security/windows/README.md) | [All-in-One Windows Notes](./cyber_security/windows/all_in_one_windows.md) |
| **Windows command line** | [Windows Study Index](./cyber_security/windows/README.md) | [PowerShell and CMD Course](./cyber_security/windows/WINDOWS_POWERSHELL.md) |

**Recommended starting point:** Open the index for your operating system. Each index explains what each document contains and where to go next.

## Repository map

```text
eCPPT-cheat-sheet/
├── README.md                         # Main entry point and repository map
├── CONTRIBUTING.md                   # Standards for maintaining the notes
└── cyber_security/
    ├── README.md                     # Cybersecurity study-area index
    ├── linux/
    │   ├── README.md                 # Linux learning path and module shortcuts
    │   └── all_in_one_linux.md       # Linux-only consolidated notes
    └── windows/
        ├── README.md                 # Windows learning path and resource guide
        ├── all_in_one_windows.md    # Consolidated Windows reference
        └── WINDOWS_POWERSHELL.md    # Detailed CMD and PowerShell course
```

## How the material is divided

- **Operating-system separation:** Linux and Windows content live in separate folders. Use the matching folder for the host you are assessing.
- **Index before detail:** Each folder has a `README.md` that acts as its navigation page.
- **Quick reference vs. deep learning:** Use the All-in-One file for consolidated revision. Use the dedicated course document when you need a deeper, guided explanation.
- **Workflow-led practice:** Follow the assessment sequence and decision points instead of running commands randomly.
- **No duplicate topic dumps:** When a concept is already explained in detail, link to it rather than copying the same explanation into another file.

## Suggested study routine

1. Choose Linux or Windows based on the current assessment context.
2. Open that operating system's index and follow its recommended learning order.
3. Learn the concept before memorising the command.
4. Practise in an isolated lab or on systems explicitly authorised for testing.
5. Record observations and evidence separately from the general reference notes.
6. Use the All-in-One notes for revision and the detailed course for topics that need more explanation.

## Responsible use

This repository is for education, certification preparation, and authorised security testing. Test only systems you own or have explicit permission to assess. Respect the agreed scope, exclusions, testing window, and stop conditions.

## Maintenance

The notes are maintained as a personal study resource. Technical behaviour can vary by operating-system version, configuration, privilege level, and tool version. Verify commands safely in your lab before relying on them.

For correction and formatting standards, see [CONTRIBUTING.md](./CONTRIBUTING.md).
