# The Forbidden Garden

- **Category:** OSINT
- **Connection:** `ncat ctfeh.hh.se 7007`
- **Artifact:** `forbidden-gate.png`
- **Flag:** `HHCTF{THE_GARDEN_REMEMBERS}`

<kbd>
  <img src="challenge-card.png.png" alt="The Forbidden Garden challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="forbidden-gate.png" alt="The Poison Garden gate warning: These plants can kill you" width="600">
</kbd>

## Overview

The challenge provides an illustration of the Poison Garden gate (`forbidden-gate.png`) bearing the warning *"THESE PLANTS CAN KILL YOU"* and connects to an interactive investigation terminal (`ncat ctfeh.hh.se 7007`) consisting of five OSINT fragments.

## Investigation Steps

### 1. Archive Fragment 01 // The Stone Wall (`MEMORIAL NAME`)
- The gate illustration references **The Poison Garden at The Alnwick Garden**, whose visitor wall commemorates famous poisoners from history.
- Matching the epithet referring to a drinking vessel ("The Teacup Poisoner") identifies **Graham Young**.
- **Input:** `Graham Young`

<details>
  <summary>Click to view Fragment 01 terminal screenshot</summary>
  <br>
  <img src="fragment-01.png" alt="Fragment 01 solved with Graham Young" width="750">
</details>

---

### 2. Archive Fragment 02 // The Day of Verdict (`RECORD DATE`)
- Following Graham Young's 1972 trial at St Albans Crown Court, a statement was entered into the UK parliamentary record (Hansard) on the verdict's final day, **29 June 1972**.
- **Input:** `29/06/1972`

<details>
  <summary>Click to view Fragment 02 terminal screenshot</summary>
  <br>
  <img src="Screenshot 2026-12-12 005552.png" alt="Fragment 02 solved with 29/06/1972" width="750">
</details>

---

### 3. Archive Fragment 03 // The Sealed Report (`REPORT NAME`)
- The subsequent Home Office review into the discharge and supervision of restricted psychiatric patients became known after its chair, Sir Carl Aarvold, as the **Aarvold** Report.
- **Input:** `Aarvold`

<details>
  <summary>Click to view Fragment 03 terminal screenshot</summary>
  <br>
  <img src="Screenshot 2026-12-12 005738.png" alt="Fragment 03 solved with Aarvold" width="750">
</details>

---

### 4. Archive Fragment 04 // The Maker's Mark (`MANUFACTURER`)
- Tracing the photographic/technical record to a national collection entry identifies the camera manufacturer **John Hadland** (pinned to Hertfordshire in the catalogue record).
- **Input:** `John Hadland`

<details>
  <summary>Click to view Fragment 04 terminal screenshot</summary>
  <br>
  <img src="Screenshot 2026-12-12 005818.png" alt="Fragment 04 solved with John Hadland" width="750">
</details>

---

### 5. Archive Fragment 05 // The Misplaced County (`LOCAL NAME + ELEMENT`)
- Medical literature records the outbreak at Graham Young's workplace (John Hadland Laboratories in Bovingdon, Hertfordshire—sometimes misattributed to another county) as the **Bovingdon bug**, caused by **thallium** poisoning.
- **Input:** `Bovingdon bug_thallium`

<kbd>
  <img src="Screenshot 2026-12-12 005901.png" alt="Fragment 05 solved and final flag HHCTF{THE_GARDEN_REMEMBERS}" width="750">
</kbd>

## Flag

`HHCTF{THE_GARDEN_REMEMBERS}`
