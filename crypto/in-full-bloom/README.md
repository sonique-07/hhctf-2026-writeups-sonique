# In Full Bloom

- **Category:** Crypto
- **Artifact:** `in_full_bloom.jpeg`
- **Flag:** `HHCTF{zeckendorf_no_neighbours}`

<kbd>
  <img src="02227783-c11f-47db-9da6-237c0110fd3c.jpg" alt="In Full Bloom challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="fa2e52c8-c0c8-4985-8b74-23d3c16036f3.png" alt="in_full_bloom.jpeg showing 4x6 sunflower beds and Golden Sunflower Field sign" width="750">
</kbd>

## Overview

The challenge provides `in_full_bloom.jpeg` along with the prompt: *"The seeds were documented long ago. Now the Golden Sunflower Field stands in full bloom on the east side of the island, and Sean could not stop talking about it at breakfast. 'Every flower grew exactly as nature intended,' he said. 'No more, no less'. When I walked between the beds that afternoon, something felt off. No two beds looked the same, and the flowers never seemed to have just any number of petals. By the edge of the field, an old wooden sign left by the two scientists carried the name of the field. Back at the mansion I made a careful drawing of the field from the balcony. I am sure someone has hidden another message in it. Nature only counts in certain numbers..."*

## Investigation Steps

1. **Count Sunflower Petals per Bed (Fibonacci / Zeckendorf Representation)**
   - The field is arranged in a **4 × 6 grid** of 24 garden beds, with a wooden sign at the bottom reading **`Golden Sunflower Field`**.
   - Every flower in each bed has a **Fibonacci** number of petals (`1, 2, 3, 5, 8, 13, 21`), with no two consecutive Fibonacci numbers appearing together in the same bed (**Zeckendorf's theorem**):
     - **Row 1:** `[5, 1]`, `[13, 5, 1]`, `[13, 1]`, `[13, 1]`, `[8, 1]`, `[1]`
     - **Row 2:** `[21, 1]`, `[8, 1]`, `[5]`, `[8, 3]`, `[]`, `[21, 3, 1]`
     - **Row 3:** `[3]`, `[]`, `[8, 2]`, `[8, 1]`, `[21, 5]`, `[8, 3, 1]`
     - **Row 4:** `[13, 3]`, `[5, 1]`, `[21, 5]`, `[21, 3]`, `[21, 3]`, `[5, 2]`

<details>
  <summary>Click to view garden bed crops & row-by-row breakdown</summary>
  <br>
  <img src="56b6068c-8b80-4f91-be7b-626f79c04576.jpg" alt="4x6 grid of Bed (1,1) to Bed (4,6)" width="750">
  <br><br>
  <img src="d0347da1-9306-4a64-8cb8-e31f8748c1ff.png" alt="Row 4 bed breakdown (R4C1 to R4C6)" width="750">
  <br><br>
  <img src="819139a6-2c90-47b0-8a81-a6883ca62656.png" alt="Row 3 bed breakdown (R3C1 to R3C6)" width="750">
  <br><br>
  <img src="1535adbb-54db-472f-b7c2-0c2b79f749b3.png" alt="Row 2 bed breakdown (R2C1 to R2C6)" width="750">
  <br><br>
  <img src="b988e44a-cd06-4105-9e78-c1d66a33e376.png" alt="Row 1 bed breakdown (R1C1 to R1C6)" width="750">
  <br><br>
  <img src="eb9fd151-364c-450b-8098-191fc76f35db.jpg" alt="Indexed 4x6 grid of Bed (1,1) [idx=0] to Bed (4,6) [idx=23]" width="750">
</details>

2. **Convert Bed Sums via A1Z26 & Decrypt with Vigenère**
   - Summing the Fibonacci petal counts in each bed (`0` = empty bed / word separator) maps directly to **A1Z26** letters (`1 = A` … `26 = Z`), yielding the intermediate ciphertext: `FSNNIAVIEK YC JIZLPFZXXG`.
   - Decrypting with a **Vigenère cipher** using the wooden sign text `GOLDENSUNFLOWERFIELD` as the key (advancing the key index on letters only) recovers the plaintext:

```python
beds = [
    # Row 1
    [5, 1], [13, 5, 1], [13, 1], [13, 1], [8, 1], [1],
    # Row 2
    [21, 1], [8, 1], [5], [8, 3], [], [21, 3, 1],
    # Row 3
    [3], [], [8, 2], [8, 1], [21, 5], [8, 3, 1],
    # Row 4
    [13, 3], [5, 1], [21, 5], [21, 3], [21, 3], [5, 2]
]

# 1. Zeckendorf sum -> A1Z26 (0 = space)
ciphertext = "".join(chr(sum(b) + 64) if b else " " for b in beds)
print("A1Z26 Ciphertext:", ciphertext)

# 2. Vigenere decrypt (advancing key index on letters only)
key = "GOLDENSUNFLOWERFIELD"
plaintext = []
k_idx = 0
for ch in ciphertext:
    if ch == " ":
        plaintext.append("_")
    else:
        p = (ord(ch) - ord(key[k_idx % len(key)])) % 26 + 65
        plaintext.append(chr(p))
        k_idx += 1

print("Decrypted Flag: HHCTF{" + "".join(plaintext).lower() + "}")
