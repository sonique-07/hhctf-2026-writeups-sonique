# A Memorable Garden

- **Category:** Forensics
- **Flag:** `HHCTF{kirstenbosch_national_botanical_garden}`
<kbd>
  <img src="garden.jpg" alt="Kirstenbosch National Botanical Garden" width="600">
</kbd>
<details>
  <summary>Click to expand full screenshot</summary>
  <br>
  <img src="f1fe7351-9063-4a14-9f7b-91fa9e101293.jpg" alt="strings command output" width="600">
  <img src="1d4d6399-6f97-447c-92e1-8acf3b99ab6c.png" alt="strings command output" width="600">
</details>
## What I Did
- Checked `garden.jpg` metadata with `exiftool garden.jpg` and found GPS coordinates (`33°59'16.49"S, 18°25'59.42"E`) matching **Kirstenbosch National Botanical Garden** near Table Mountain.
- Ran `strings garden.jpg` and found `"The photo is the flag"`.
- Put the garden name into the flag format: `HHCTF{kirstenbosch_national_botanical_garden}`.
