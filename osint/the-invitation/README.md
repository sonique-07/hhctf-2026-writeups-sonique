# The Invitation

- **Category:** OSINT
- **Artifact:** `CHALLENGE2.png`
- **Flag:** `HHCTF{60sek}`

<kbd>
  <img src="0b318ee5-6e35-4979-ab78-60085f77aaa1.png" alt="The Invitation challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="48a40e38-521a-44d7-a644-7b7fb78e8fec.jpg" alt="HHCTF 2026 botanical garden invitation card" width="600">
</kbd>

## Overview

The challenge provides an invitation image (`CHALLENGE2.png`) for **HHCTF 2026** (*Capture The Flag — 11 December 2026*) with the prompt: *"You have been invited to visit the botanical gardens. At first glance, the invitation appears ordinary, decorated with beautiful botanical illustrations and a few carefully chosen words. Your visit begins here, but before you can start this quest you first must uncover the location of your destination and reveal the cost of entering the Tropical Greenhouse."*

## Investigation Steps

1. **Identify the Host & Destination Botanical Garden**
   - The CTF host is **HHCTF** (Halmstad / Swedish university CTF series, hosted on `ctfeh.hh.se`), pointing to a Swedish botanical garden—specifically **The Botanical Garden at Uppsala University** (*Botaniska trädgården*), which features the **Tropical Greenhouse** (*Tropiska växthuset*).

2. **Check Admission Fees for the Tropical Greenhouse**
   - Checking Uppsala University's official Botanical Garden admission page (*The Linnaean Gardens of Uppsala — Admission and tickets*) lists the adult entrance fee for **The Tropical Greenhouse** as **60 SEK** (`SEK 60`).

3. **Format the Flag**
   - Formatting the admission price in lowercase inside the flag wrapper gives `HHCTF{60sek}`.

## Flag

`HHCTF{60sek}`

## References

- [Admission and tickets — The Botanical Garden, Uppsala University](https://www.uu.se/en/botanical-garden/visit-us/admission-and-tickets)
