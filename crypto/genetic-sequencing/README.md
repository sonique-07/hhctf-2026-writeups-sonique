# Genetic Sequencing

- **Category:** Crypto
- **Artifact:** `sequencing_report.txt`
- **Flag:** `HHCTF{b0t4n1c4l_dn4_s3qu3nc3}`

<kbd>
  <img src="09bfd631-14a8-4141-b4bd-f7caf92cff34.png" alt="Genetic Sequencing challenge card" width="600">
</kbd>

## Overview

The challenge provides `sequencing_report.txt` with the prompt: *"An anomalous botanical specimen was quarantined in Sector 4. Analyze the lab's sequencing report to recover the hidden sequence."*

## Investigation Steps

1. **Inspect the Sequencing Report Structure**
   - Opening `sequencing_report.txt` reveals a `[SEQUENCED DATA - COMPLEMENTARY STRAND]` section populated with 4-base DNA quartets (`[ACGT]{4}`).
   - Since the data is recorded as the **complementary strand**, each base must first be paired back to its original template strand (`A ↔ T`, `C ↔ G`).

2. **Convert DNA Quartets to Binary & ASCII**
   - Mapped each nucleotide pair to 2-bit binary (`A = 00`, `C = 01`, `G = 10`, `T = 11`), turning every 4-base quartet into an 8-bit ASCII byte:

```python
import re

text = open("sequencing_report.txt").read().split("[SEQUENCED DATA - COMPLEMENTARY STRAND]")[1]
quartets = re.findall(r"[ACGT]{4}", text)
comp = str.maketrans("ACGT", "TGCA")
bits = {"A": "00", "C": "01", "G": "10", "T": "11"}

print("".join(chr(int("".join(bits[b] for b in q.translate(comp)), 2)) for q in quartets))
