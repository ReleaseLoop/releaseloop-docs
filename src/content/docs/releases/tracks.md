---
title: Tracks
description: Add tracks one at a time or in bulk, assign ISRCs, apply credits across a release, and attach and play each track's audio.
---

The **Tracks** tab on a release is where you manage the songs on it. Getting the track metadata right here means cleaner distributor deliveries and accurate royalty reporting later.

![Tracks tab with a waveform player on each track and buttons for Assign ISRCs, Bulk Credits & Rights, and Bulk Add / CSV](../../../assets/screenshots/tracks-tab.png)

## Adding tracks

1. Open a release and go to the **Tracks** tab
2. Click **Add Track**
3. Fill in the track details:
   - **Title**: the song title exactly as it should appear on streaming platforms
   - **ISRC**: International Standard Recording Code. Get codes from your distributor or national ISRC agency, or let ReleaseLoop [number them for you](#catalog-and-isrc-numbering)
   - **ISWC**: International Standard Musical Work Code (optional, useful if you track publishing alongside master rights)
   - **Track number**: position on the release
   - **Artist credits**: performers on this specific track, which may differ from the primary release artist (for example, a featured vocalist on one track of an album)

You can also drop audio files onto the Tracks tab to create one track per file. See [Track audio](#track-audio).

## Adding tracks in bulk

Click **Bulk Add / CSV** to add a whole tracklist at once. The dialog has two tabs.

**Quick Paste & Builder.** Paste one track per line, such as:

```
1. Midnight Drive - 3:42
2. Neon Echoes (Radio Edit) - 3:15
```

You can also paste tab-separated columns copied from Google Sheets or Excel. Click **Parse Pasted Lines**, check the rows, and edit them inline before saving.

**Import CSV.** Upload a CSV file. Columns are matched by name, and common alternatives are recognised. Supported columns include Title, Version, Duration, ISRC, Explicit, P-Line, C-Line, and credit columns such as Producer, Songwriter and Mixer. Click **Download Sample CSV** for a template.

In both tabs you can set P-Line, C-Line and language once for every new track, generate ISRCs for tracks that do not have one, and attach the release artists to each track.

## Credits and rights across tracks

Click **Bulk Credits & Rights** on the Tracks tab, or **Apply to All Tracks** in a track's details, to open **Apply Credits & Rights Across Tracks**.

- **Copy From Existing Track** (optional) fills the form with another track's credits
- **Credits to Apply** adds producers, songwriters and other contributors
- **Rights & Metadata** updates fields such as P-Line and C-Line. Only the fields you tick are changed

## Assigning ISRCs

When any track is missing an ISRC, the Tracks tab shows **Assign ISRCs** with the number of tracks affected. Click it to give each of them the next free code in your workspace. Codes are never reused across the workspace. You can do the same from the [Delivery Pack](/releases/delivery-pack/) with **Auto-Assign ISRCs**.

### Catalog and ISRC numbering

Set your numbering defaults in **Settings > General** under **Catalog & ISRC Numbering**:

- **Catalog Prefix**, for example `WL-` or `CAT-`
- **Number Digits**: 2 to 5 digits, so `WL-01` up to `WL-00001`
- **ISRC Country Code**: your 2-letter ISO country code
- **ISRC Registrant Code**: the 3-character code from your ISRC agency

The card previews the next catalog number. New releases suggest it in the **Catalog #** field, and generated ISRCs use your country and registrant codes.

## Track audio

Each track can have its own audio file, shown as a waveform lane on the track row.

- **Add audio**: drop a file on the dashed lane ("Drop audio here or click to add") or click it to choose a file
- **Create tracks from audio**: drop several files on the Tracks tab to create a track for each one
- **Assign from Assets**: link an audio file that is already in the release's [Assets](/releases/assets/)
- **Play**: click the play button at the start of the row. The lane shows elapsed and total time, and the filename

The audio options menu on each row has **Replace audio**, **Download** and **Unlink from track**. When you replace audio, the old file stays in Assets as version history. Tick **Delete previous file from Assets to free storage** if you would rather remove it.

Audio uploaded by an artist through an [Artist Sign-Off link](/releases/artist-sign-off/) shows **Needs Review** until you approve it, or **Re-upload Requested** if you asked for a new file.

## Why ISRCs matter

ISRCs connect your tracks to money. When you import royalty statements from distributors like DistroKid, TuneCore or CD Baby, ReleaseLoop matches each row in the CSV to your tracks using ISRC codes. Without ISRCs, royalty rows end up in the unmatched queue and you lose per-track earnings.

If you manage a catalog of any size, add ISRCs to every track. It pays off as soon as you start importing statements.

## Editing and removing tracks

- Click any track to update its title, ISRC, credits or other metadata
- Drag tracks to reorder them when the tracklist changes during production
- Remove tracks that get cut from the final release

## Track metadata

Each track can store:

- Title, version and track number
- Duration and explicit flag
- ISRC and ISWC codes
- P-Line, C-Line and language
- Credits and contributing artists, which matter most on compilations, features and multi-artist EPs
- Lyrics
- A linked audio master
