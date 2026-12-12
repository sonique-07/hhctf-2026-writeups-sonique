# Where It All Started

- **Category:** OSINT
- **Artifact:** `bamboo.jpeg`
- **Flag:** `HHCTF{Kikugashima}`

<kbd>
  <img src="7d39f8d1-eef9-44f3-b009-18df8ff551b6.png" alt="Where It All Started challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="7c7f293a-4bce-40a5-b263-719cd247558f.jpg" alt="Bamboo forest artifact image" width="600">
</kbd>

## Overview

The challenge supplies `bamboo.jpeg` with the prompt: *"In a drawer in Sean's study I found an old photo of a bamboo forest. No name, no date. On the back he had only written: 'Where it all started.' Sean never talks about his travels. Maybe the photo will."*

## Investigation Steps

1. **Inspect EXIF Metadata**
   - Ran `exiftool bamboo.jpeg` to inspect embedded image metadata.
   - Found two key clues inside the EXIF fields:
     - **User Comment:** `They named the smaller island after a flower. I named mine after myself. HHCTF{its_japanese_name}`
     - **GPS Position:** `35 deg 1' 0.46" N, 135 deg 40' 16.67" E`
     - **GPS Dest Bearing / Distance:** `32°` at `1.5 km`

<details>
  <summary>Click to view exiftool metadata output</summary>
  <br>
  <img src="c9720625-c7aa-409d-b623-2258326e77db.png" alt="exiftool output showing User Comment and GPS coordinates" width="750">
</details>

2. **Geolocate the Coordinates & Bearing**
   - Plotting `35°01'00.46"N, 135°40'16.67"E` places the photo at the **Arashiyama Bamboo Grove** along the Katsura River in Kyoto, Japan.
   - Following the **GPS Dest Bearing** (`32°` northeast) for **1.5 km** leads to the islands in the river—specifically **Kikugashima** (*"Chrysanthemum Island"*, named after a flower).

3. **Format the Flag**
   - Placing the island's Japanese name into the flag format gives `HHCTF{Kikugashima}`.

## Flag

`HHCTF{Kikugashima}`
