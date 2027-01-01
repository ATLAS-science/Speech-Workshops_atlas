# Speech Workshops: Authors Atlases

**Open the list: https://atlas-science.github.io/Speech-Workshops_atlas/**

Maps of the people of 19 workshops on speech: machines that speak, speech together with the movement of the lips, the speech of children,
languages with few recordings, pauses and slips of the tongue, and more. In some years these workshops meet next to
[INTERSPEECH](https://github.com/ATLAS-science/INTERSPEECH_atlas), in other years alone or next to another conference.
Each workshop has its own organizers, so each has a map of its own.

- Every circle is a person who wrote a paper, gave a talk or was an organizer at the workshop.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

The list of the workshops is in [WORKSHOPS.md](WORKSHOPS.md). Workshops that were held only together with INTERSPEECH are in
[INTERSPEECH_atlas](https://github.com/ATLAS-science/INTERSPEECH_atlas); SIGDIAL, IWSLT and SLPAT, which also meet with conferences on language, are in
[NLP-Workshops_atlas](https://github.com/ATLAS-science/NLP-Workshops_atlas).

## What is inside

All years of these workshops that the ISCA Archive holds (1990-2026), those with INTERSPEECH and those without it: papers, keynotes and organizers.

## Where the data come from

- [ISCA Archive](https://www.isca-archive.org/), the open library of the International Speech Communication Association (read 2027-01-01).
- [dblp](https://dblp.org/), the computer science bibliography (dump of 2026-12-28, licence CC0). It gives every author an id of
  their own, so two people with the same name stay two circles.
- The printed programmes of INTERSPEECH: organizers of some workshops.

## What is missing

- The years whose papers are not in the ISCA Archive.
- The organizers of many years (the page of the workshop says which).
- Some names fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page of the workshop, or open an
[issue](https://github.com/ATLAS-science/Speech-Workshops_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/<workshop>/` | the page of one workshop |
| `<workshop>/data/` | its data: papers, talks, organizers, dates, places |
| `data/sources/` | the tables: the workshops, their years and places, and what was given there |
| `tools/import_workshops.py` | writes the data of the workshops from the tables |
| `tools/build_workshops.sh` | checks and builds all workshops |

To rebuild: `pip install -r requirements.txt`, then `sh tools/build_workshops.sh`.
