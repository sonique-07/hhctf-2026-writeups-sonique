# The Notebook Page

- **Category:** Crypto
- **Artifact:** `Notebook_page.pdf`
- **Flag:** `HHCTF{Catharanthus_Roseus_Cure_Illness}`

<kbd>
  <img src="fae1b036-765f-4707-a2c4-44019dc76412.png" alt="The Notebook Page challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="600d45e3-f498-4bfd-89a4-bb0d7ea4fc06.jpg" alt="Notebook_page.pdf showing encoded strings 1 and 2 signed by S" width="600">
</kbd>

## Overview

The challenge provides `Notebook_page.pdf` with the prompt: *"While wandering the outskirts of the maze a piece of paper stuck in between the thick greenery catches your eye. It looks to be a torn out piece from an old notebook, it's signed off with the letter S. Could this be a page from Sean's notebook? And what is this finding that is mentioned?"*

Inside the document, Sean writes that he decided to *"encode my finding i two's"* (a hint for **Base64 + Hex / Base16** two-layer encoding) and provides two encoded strings labeled `1.` and `2.`:
- **1.** `NDMgNjEgNzQgNjggNjEgNzIgNjEgNmUgNzQgNjggNzUgNzMgNWYgNTIGnmYgNzMgNjUgNzUgNzM=`
- **2.** `NDMgNzUgNzIgNjUgNWYgNDkgNmMgNmMgNmUgNjUgNzMgNzM=`

## Investigation Steps

1. **Identify the Two-Layer Encoding**
   - Both strings end with `=`, indicating **Base64** encoding.
   - Base64-decoding the strings produces two-digit hexadecimal ASCII bytes (`43 61 74 68 ...`), confirming the *"encode my finding i two's"* clue (Base64 → Hex).

2. **Decode String 1 & String 2**
   - Piped both Base64 strings through `base64 -d | xxd -r -p` in the terminal:

```bash
echo "NDMgNjEgNzQgNjggNjEgNzIgNjEgNmUgNzQgNjggNzUgNzMgNWYgNTIGnmYgNzMgNjUgNzUgNzM=" | base64 -d | xxd -r -p; echo
# Output: Catharanthus_Roseus

echo "NDMgNzUgNzIgNjUgNWYgNDkgNmMgNmMgNmUgNjUgNzMgNzM=" | base64 -d | xxd -r -p; echo
# Output: Cure_Illness
