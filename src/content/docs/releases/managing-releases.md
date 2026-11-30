---
title: Managing Releases
description: Create, organize, and move releases through your pipeline, from initial concept to release day and beyond.
---

Releases are the core of ReleaseLoop. Each release represents a single, EP, or album and acts as the central hub for everything that needs to happen before, during, and after drop day: tracks, tasks, marketing plans, financials, and assets all live here.

![Releases page showing release cards with status, date, and artist info](../../../assets/screenshots/releases-list.png)

## Creating a release

Whether you are setting up a new single for an emerging artist or building out a full album campaign, the process starts the same way:

1. Click **New Release** on the releases page. The dialog title is **Create New Release**.
2. Fill in the fields the dialog actually shows:
   - **Title**
   - **Artists**, added from your roster. Each artist has a role: Primary, Featured, Remixer, or Producer.
   - **Release Date** (required)
   - **Release Type** (optional). The list is None, Single, EP, Album, Compilation, Mixtape, Digital, CD, Vinyl, and Tape.
   - **Catalog #** (optional). If you have set a catalog prefix in [Catalog & ISRC Numbering](/releases/tracks/#catalog-and-isrc-numbering), the field suggests the next number in your sequence
   - **Template**. The choices are Default Template, No Template, or one of your saved templates. The note says this applies tasks and marketing activities with dates relative to the release.
3. Click **Create Release**

UPC, Label, Spotify URL, and Apple Music URL are not on this dialog. Open the release and click **Edit** to set them.

![Create new release dialog with title, artists, date, type, and template fields](../../../assets/screenshots/create-release.png)

## Viewing releases

The releases page gives you two ways to see your pipeline:

- **Grid view**: card layout showing cover art, title, status, artists, and release date. Great for scanning what is coming up across your roster.
- **Board view**: Kanban-style columns organized by release status. Drag releases between columns to update their stage, or use the board to spot bottlenecks, for example too many releases stuck in Draft while release dates are approaching.

Use the search bar and filters to find specific releases by artist, status, or date range.

## Release statuses

Releases move through workflow statuses that mirror how a release actually progresses:

| Status | When to use it |
|--------|----------------|
| **Draft** | You are still finalizing the tracklist, artwork, or metadata. Nothing has been submitted to your distributor yet |
| **Scheduled** | Everything is locked in and delivered to your distributor. The release date is confirmed and you are in the marketing rollout phase. |
| **Released** | The music is live on Spotify, Apple Music, and other platforms |
| **Archived** | The campaign is wrapped up, or the release was shelved |

## Editing a release

Click on any release to open its detail page. From there you can:

- Update metadata like title, artists, dates, UPC, and catalogue number, handy when your distributor assigns a UPC after delivery or the street date shifts
- Change the release status as the campaign progresses
- Set or swap the cover art
- Access the tabs: Tracks, Tasks, Assets, Discussion, Financials (when your role can see financials), Marketing (when your role can see marketing), and Activity

## Deleting a release

Releases can be deleted by workspace admins from the release detail page. This removes the release and all associated data permanently. Use this for duplicate entries or test releases, not for archiving completed campaigns.

## Release detail tabs

Each release has dedicated tabs for managing different aspects of the campaign:

- [Tracks](/releases/tracks/): the songs on the release, with ISRCs for royalty matching
- [Delivery Pack](/releases/delivery-pack/): distributor preflight, exports and share links
- [Artist Sign-Off](/releases/artist-sign-off/): collect files and approvals from the artist
- [Tasks](/releases/tasks/): your release checklist, from mastering deadlines to distributor delivery
- [Financials](/financials/budgets/): budget and revenue tracking
- [Marketing](/releases/marketing/): your promotional rollout across social, DSPs, press, and email
- [Assets](/releases/assets/): artwork, master WAVs, promo photos, and other files
- [Discussion](/releases/comments/): the tab is labeled Discussion. Activity is its own tab.
