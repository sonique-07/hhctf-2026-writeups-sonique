# The Digital Footprint

- **Category:** OSINT
- **URL:** `https://digital-footprint.ctfeh.hh.se/`
- **Artifact:** `secret_archive.zip`
- **Flag:** `HHCTF{digital_footprint_master}`

<kbd>
  <img src="71ff495f-b46c-4834-8670-99ed0c465ca8.png" alt="The Digital Footprint challenge card" width="600">
</kbd>

## Overview

Following a security incident at the Botanical Garden, IT recovered an encrypted ZIP archive (`secret_archive.zip`) linked to former employee **Thomas Verhaegen**. Using clues from his public digital footprint (`https://digital-footprint.ctfeh.hh.se/`), we reconstruct a targeted wordlist to recover the archive password.

## Investigation Steps

1. **Gather OSINT Clues & Build a Targeted Wordlist**
   - Investigating Thomas Verhaegen's public profile and posts reveals key personal details: his interest in **Monstera** plants, the year **2021**, **Nox**, and locations (**Amsterdam**, **Namur**).
   - Generated a custom permutation wordlist (`thomas_wordlist.txt`) combining these keywords with common separators and trailing punctuation.

2. **Crack the ZIP Archive Password**
   - Extracted the PKZIP hash from `secret_archive.zip` and ran `john --wordlist=thomas_wordlist.txt hash.txt`.
   - John the Ripper recovered the password: `Monstera2021Nox!`.

<details>
  <summary>Click to view wordlist generation and John the Ripper output</summary>
  <br>
  <img src="20572dd1-a8af-4af6-b9fd-da2e2ae46805.png" alt="Generating custom wordlist and cracking secret_archive.zip with John the Ripper" width="750">
</details>

3. **Extract & Inspect the Recovered Files**
   - Decrypted the archive using `unzip -P 'Monstera2021Nox!' secret_archive.zip`, inflating `flag.txt`, `incident_report.txt`, and `private_notes.txt`.
   - Reading `flag.txt` reveals the flag: `HHCTF{digital_footprint_master}`.

<details>
  <summary>Click to view archive extraction output</summary>
  <br>
  <img src="2692a22f-8a6a-4dd0-a26e-0c26e5cf27b3.jpg" alt="Unzipping secret_archive.zip with recovered password" width="750">
</details>

<kbd>
  <img src="719cd5dd-c000-43f0-9389-3d0e2f7cdabf.png" alt="Recovered flag HHCTF{digital_footprint_master} and internal incident report" width="750">
</kbd>

## Flag

`HHCTF{digital_footprint_master}`
