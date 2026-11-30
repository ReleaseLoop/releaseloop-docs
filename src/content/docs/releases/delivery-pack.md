---
title: Delivery Pack & Share Links
description: Check a release against distributor requirements, export the delivery sheet, metadata CSV and label copy, and share a streamable Release Pack link.
---

The **Delivery Pack** checks a release against what distributors usually ask for, then exports everything you need to deliver it. From the same dialog you can create **Release Pack** links: read-only, streamable pages you can send to press, radio, distributors or the artist. People who open a link do not need an account or a seat.

Open a release and click **Delivery Pack** in the header.

![Distributor Delivery Pack dialog with preflight checks, a blocker for missing ISRCs, and export buttons](../../../assets/screenshots/delivery-pack.png)

## Distributor preflight

The top of the dialog runs these checks on the release:

| Check | What it looks for |
|---|---|
| Release Title & Primary Artist | A title and at least one primary artist |
| Release Date & Format | A release date and release type |
| Label & Catalog Number | Both fields set on the release |
| UPC / EAN Barcode | A UPC on the release |
| Cover Artwork | Cover art uploaded |
| Tracklist | At least one track |
| Track ISRCs | An ISRC on every track |
| Track Durations | A duration on every track |
| P-Line & C-Line Rights | Rights lines on every track |
| Track Credits | Credits on every track |
| Audio Masters | A master attached to every track |

When everything passes, the release shows **Ready for Delivery**. Otherwise you see the number of blockers and warnings, with fixes next to them:

- **Auto-Assign ISRCs** gives every track without an ISRC the next free code, using the registrant code in your [catalog and ISRC settings](/releases/tracks/#catalog-and-isrc-numbering).
- **Edit Release Codes** opens the release editor so you can add the UPC, catalog number or label.

If an artist has uploaded files through an [Artist Sign-Off link](/releases/artist-sign-off/) that you have not approved yet, a notice at the top says how many. Those files stay out of the Delivery Pack until you approve them.

## Exports

| Export | What you get |
|---|---|
| **Delivery Sheet PDF** | Release details, tracklist, codes and credits in one document |
| **Metadata CSV** | One row per track with the release and track fields, in a standard CSV |
| **Label Copy** | Plain text. Copy it to the clipboard or download it as a TXT file |
| **Files** | Direct links to the cover art and the audio masters on the release |

Tick **Include lyrics in PDF & TXT** to add lyrics to the delivery sheet and label copy.

## Release Pack share links

Under **Share with press, distributors or artists**, create a read-only link to the release.

1. Optionally give the link a label, such as "BBC Radio 6" or "Press". The label helps you tell links apart later.
2. Choose when it expires: 7, 30 or 90 days.
3. Optionally set a PIN of 4 to 8 digits. Share the PIN separately from the link. After five wrong attempts the link locks.
4. Choose what to include:
   - **Include files (artwork and audio)** adds the cover art and a player
   - **Allow file downloads** lets the recipient download files. Leave it off for a stream-only link
   - **Include artist bio & press photos** adds the artist's bio, social links and press photos
   - **Include lyrics**
5. Click **Create share link** and copy the URL.

![Share settings with label, expiry, PIN and include options, and a list of existing links with view, play and download counts](../../../assets/screenshots/pack-share.png)

The recipient sees the artwork, release details, tracklist with ISRCs and credits, the label copy and metadata CSV, and a player that streams the masters in tracklist order. Pages are not indexed by search engines.

![Release Pack page as the recipient sees it, with artwork, release details and a streaming tracklist](../../../assets/screenshots/pack-page.png)

### Tracking and revoking

**Existing links** lists every link for the release with its label, expiry, and how many times it has been viewed, played and downloaded. Click **Revoke** to turn a link off. Anyone with the link loses access straight away, and a revoked link cannot be turned back on. Create a new link if you need one.

## Related

- [Tracks](/releases/tracks/): bulk import, credits, ISRCs and audio
- [Artist Sign-Off & Intake](/releases/artist-sign-off/): collect files and approvals from the artist
- [Assets & Files](/releases/assets/)
