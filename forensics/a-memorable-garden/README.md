# A Memorable Garden

- **Category:** Forensics
- **Flag:** `HHCTF{kirstenbosch_national_botanical_garden}`
<kbd>
  <img src="forensics/a-memorable-garden/garden.jpg" alt="Kirstenbosch National Botanical Garden" width="600">
</kbd>
<details>
  <summary>Click to expand full screenshot</summary>
  <br>
  <img src="forensics/a-memorable-garden/strings-output.png" alt="strings command output" width="900">
</details>
## What I Did
- Checked `garden.jpg` metadata with `exiftool garden.jpg` and found GPS coordinates (`33°59'16.49"S, 18°25'59.42"E`) matching **Kirstenbosch National Botanical Garden** near Table Mountain.
- Ran `strings garden.jpg` and found `"The photo is the flag"`.
- Put the garden name into the flag format: `HHCTF{kirstenbosch_national_botanical_garden}`.
