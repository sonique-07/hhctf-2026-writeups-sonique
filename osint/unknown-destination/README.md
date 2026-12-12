# Unknown Destination

- **Category:** OSINT
- **Artifact:** `boardingpass.jpg`
- **Flag:** `HHCTF{xx_international_botanical_congress}`

<kbd>
  <img src="3f163dcf-3903-4757-9494-073b3566201d.png" alt="Unknown Destination challenge card" width="600">
</kbd>

<br><br>

<kbd>
  <img src="c1170968-0d8d-471e-b6d5-8bae4e4cd0a6.jpg" alt="United Airlines boarding pass EWR-MAD for George Carver" width="600">
</kbd>

## Overview

The challenge provides `boardingpass.jpg` along with the prompt: *"George Carver is a renowned botanist. Two years ago, he went on a business trip to meet with colleagues and to share knowledge and ideas. Before his flight, he published an image of his boarding pass online. Can you find out what he intended to attend?"*

## Investigation Steps

1. **Extract Flight & Date Details from the Boarding Pass**
   - Inspecting `boardingpass.jpg` reveals the following travel details for `CARVER/GEORGE`:
     - **Airline & Flight:** United Airlines `UA 51`
     - **Route:** Newark Liberty International (`EWR`) to Madrid (`MAD`)
     - **Date:** `SAT 20 JUL 2024`
     - **Confirmation:** `JR6F9K`

2. **Cross-Reference Major Botanical Events in Madrid (July 2024)**
   - Searching for international botanical conferences held in **Madrid, Spain** around **July 20, 2024** identifies the **XX International Botanical Congress (IBC 2024)** (`ibcmadrid2024.com`), taking place in Madrid from **21–27 July 2024**—starting the day after George Carver's arrival.
   - Confirmed via the European Commission (EASIN) event listing (`XX International Botanical Congress`, Madrid, Spain, Congress 21–27 July 2024).

<details>
  <summary>Click to view Google search evidence</summary>
  <br>
  <img src="a4f3e5b9-6140-41ed-bd9d-27531b967c5d.png" alt="Google search result for XX International Botanical Congress Madrid 2024" width="750">
</details>

<br>

<details>
  <summary>Click to view European Commission (EASIN) event listing</summary>
  <br>
  <img src="b45da5a1-508b-4725-855d-915304d94c53.png" alt="European Commission EASIN listing for XX International Botanical Congress in Madrid" width="750">
</details>

3. **Format the Flag**
   - Converting the event name into lowercase snake_case inside the standard flag wrapper gives `HHCTF{xx_international_botanical_congress}`.

## Flag

`HHCTF{xx_international_botanical_congress}`

## References

- [XX International Botanical Congress 2024 — Official Portal](https://ibcmadrid2024.com/)
- [International Botanical Congress (IBC) 2024 — European Commission (EASIN)](https://easin.jrc.ec.europa.eu/easin/Events/DetailEvents/f5d80be0-967a-46a0-b34e-19f5f29724ee)
