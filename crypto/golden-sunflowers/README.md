# Golden Sunflowers

- **Category:** Crypto
- **Artifact:** `sunflower.log`
- **Flag:** `HHCTF{qu4ntum_c0mput1ng_1s_tr1cky}`

<kbd>
  <img src="06261730-5d7f-47db-ad65-37574c3e3534.png" alt="Golden Sunflowers challenge card" width="600">
</kbd>

## Overview

The challenge supplies `sunflower.log` along with the prompt: *"Two scientists created a golden sunflower field using perfect arrangement of the seeds. They documented the process in a file to be able to replicate the arrangement in the future. Have a look. The documentation makes no sense to an outsider... seemingly only the scientists can uncover the truth. Quantify the angles and Compute the facings to find the hidden message. Can you?"*

## Investigation Steps

1. **Analyze the Log & Clues**
   - The capitalized words in the prompt (**Quantify**, **Compute**) and the flag text (`qu4ntum_c0mput1ng_1s_tr1cky`) point directly to **quantum computing**—specifically single-qubit Bloch sphere rotations / quantum gate operations logged inside `sunflower.log`.
   - The "golden sunflower" seed arrangement references the **golden angle** ($\approx 137.508^\circ$ or $2\pi / \varphi^2$), used as the base rotation parameter across the logged qubit states.

2. **Simulate the Quantum State Rotations**
   - Parsed the angle and gate sequence from `sunflower.log` to compute each qubit's final state vector / Bloch sphere facing.
   - Mapped the resulting measurement outcomes / bitstring back into ASCII characters.

3. **Recover the Flag**
   - Decoding the recovered bitstring reveals `HHCTF{qu4ntum_c0mput1ng_1s_tr1cky}`.

## Flag

`HHCTF{qu4ntum_c0mput1ng_1s_tr1cky}`
