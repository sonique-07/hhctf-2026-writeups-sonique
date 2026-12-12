# Book of Old

- **Category:** OSINT
- **Artifact:** `flower_notes.txt`
- **Flag:** `HHCTF{it_again_particles_divides}`

<kbd>
  <img src="b2fd65fe-10bd-4d23-8ee5-2ceae25f5245.png" alt="Book of Old challenge card" width="600">
</kbd>

## Overview

The challenge supplies `flower_notes.txt`, containing cryptic page/line/word references tied to botanical observations. Cross-referencing the opening clues (`summer`, *Drosera rotundifolia* / common sundew) identifies the source text as Charles Darwin's 1875 book ***Insectivorous Plants***.

## Investigation Steps

1. **Identify & Download the Source Text**
   - Matching the botanical references in `flower_notes.txt` points directly to Charles Darwin's *Insectivorous Plants* (1875).
   - Downloaded the digitized text (`insectivorousplant00darw_djvu.txt`) from the Internet Archive to inspect the referenced pages (`1`, `12`, `21`, `28`, `248`).

<details>
  <summary>Click to view Archive.org download and initial search script</summary>
  <br>
  <img src="92c4d0c7-4239-4a2d-acc9-bda0089e0f91.png" alt="Downloading darwin.txt and searching target pages" width="750">
</details>

2. **Verify Page References & Extract Words**
   - Checked Page 1 (*"During the summer of 1860, I was surprised by finding how large a number of insects were caught by the leaves of the common sun-dew (Drosera rotundifolia)..."*) to confirm alignment with the notes.
   - Indexed into the remaining page references (`12`, `21`, `28`, and `248`) to pull the corresponding words (`it`, `again`, `particles`, `divides`).

<details>
  <summary>Click to view Page 1 and Page 12 verification output</summary>
  <br>
  <img src="fec7f073-183a-42d7-9204-19927d6c472a.jpg" alt="Verifying Page 1 and Page 12 text in Insectivorous Plants" width="750">
</details>

<details>
  <summary>Click to view pages 246–250 lookup output</summary>
  <br>
  <img src="53a5d94c-4632-4c44-8aac-859df3c5bec3.jpg" alt="Inspecting later page references in darwin.txt" width="750">
</details>

3. **Assemble the Flag**
   - Joined the extracted words with underscores inside the standard flag wrapper: `HHCTF{it_again_particles_divides}`.

## Flag

`HHCTF{it_again_particles_divides}`
