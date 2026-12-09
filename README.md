# Harm Reduction (with a Sense of Humour) | V0.3.3

Upload all seven HTML pages, the downloads folder and the assets folder to the root of your GitHub Pages repository. Preserve the folder structure.

## Changing images
Replace the file at the same path and filename, then commit the change. No HTML edits needed. The homepage header is assets/photography/home-header.jpg (landscape JPEG). The shared logo is assets/branding/logo.png. Zoo graphics are assets/thinking-zoo/01-mind-reading-monkey.png through 09-rulebook-grey.png. Use PNG for animal graphics, including future transparent art. Keep the proportions similar for consistent layout.

The preview HTML supplied separately is self-contained and should not be uploaded instead of these files.

## Adding documents
Place approved PDFs in the matching downloads subfolder: reminder-cards, worksheets, or resources. In the corresponding HTML page, remove the library-empty block and add an entry for each document, for example:

```html
<article class="library-entry">
  <h3>Document title</h3>
  <p>A short description.</p>
  <a href="downloads/worksheets/example.pdf">Open PDF</a>
</article>
```

Use the real filename. No placeholder download links are active.

## Resources library (V0.2.8)
Eight supplied PDFs are included unchanged in downloads/resources/. These are working drafts awaiting professional clinical review; keep this package in development and do not publish them publicly before review. Replace any PDF with the reviewed edition using the same filename to preserve its links. The resource page contains two links per document: Open PDF and Download. Update page counts/descriptions in resources.html if a replacement changes them.

## Worksheet library (V0.2.9)
Two original draft PDFs in downloads/worksheets/: thinking-zoo-50-concepts.pdf and whats-my-part.pdf. Keep the same filenames when replacing with reviewed editions; update the page counts in worksheets.html if necessary. The Thinking Zoo links to the worksheet library. Both are review copies, not approved for public distribution.

## V0.3.0
The 14 Steps is a featured full-row homepage link, with its own 14-steps.html placeholder page. Card 01 is an original image at assets/reminder-cards/01-let-go-of-common-sense.webp; replace it using the same filename and format, and update the accessible transcription if the wording changes. The other reminder cards are still in development.

## V0.3.1
The 14 Steps page contains all 14 episodes (0–13) from the October 2026 revised show-bible PDF, including the thematic prologue, provisional Step 1 title, episode focus, music notes, and series principle. The original show-bible PDF is retained as an editorial source, not included in the public-site package. The material is a working edition; review before public release.

## V0.3.2 – Step music players
Six music banners have optional play/pause controls. The actual recordings are not included. Export a full track or a short MP3 excerpt (e.g. 30–60 seconds), only if you have the necessary rights to publish it, and upload it under the exact matching filename in `assets/audio/`. The player automatically becomes available when audio metadata loads. No code change or autoplay; starting another track pauses the current track. Keep this as a development package until the materials are approved for public release.

| Step | Music | Filename |
|---|---|---|
| 00 | I’m a Nut | `00-im-a-nut.mp3` |
| 04 | Cognitive Distortions I | `04-cognitive-distortions-i.mp3` |
| 05 | Cognitive Distortions II | `05-cognitive-distortions-ii.mp3` |
| 06 | Ain’t It Great to Be Crazy? | `06-aint-it-great-to-be-crazy.mp3` |
| 12 | We’re Here (incorporating Auld Lang Syne) | `12-were-here.mp3` |
| 13 | Sniff, Swig, Puff | `13-sniff-swig-puff.mp3` |

## V0.3.3 – About the Fool
The shared About navigation links to `about.html`. The homepage keeps its original introduction and adds a Meet the Fool link. The first-person About copy is a proposed public-facing draft: creator review and consent to disclose recovery and career aspirations are required before publishing. It does not claim current professional credentials or completed academic research. All existing materials and audio placeholders are unchanged.
