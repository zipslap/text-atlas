# Sources, and what is owed to them

This repository redistributes text that other people prepared. What follows is
what each of them is, where it came from, and what its terms require. None of
it is a licence for the code in this repository. That is
[`LICENCE.md`](LICENCE.md), settled on 18 December: the software is
copyright Riccardo Ragni, all rights reserved, readable and runnable by one
person for their own private use and nothing further without permission. The
two do not touch — nothing in `LICENCE.md` reaches the texts below, and nothing
below is affected by it.

## The poem

`content/works/inferno/source/pg1001.txt` is Project Gutenberg eBook #1001,
Longfellow's 1867 translation of Dante's *Inferno*, copied byte for byte as it
was fetched and recorded in `work.json` by its SHA-256.

The translation itself is in the public domain in the United States: it was
published in 1867 and its translator died in 1882. The *file* carries Project
Gutenberg's own header, footer and licence text, which are reproduced here
unchanged, as that licence requires of anyone who keeps them.

Two things follow from keeping them, and both are deliberate:

- The full Project Gutenberg License travels with the file, so anyone who
  takes this repository has the terms in front of them.
- Those terms attach to the **Project Gutenberg trademark**, not to Dante or
  to Longfellow. They include conditions on charging for access to a work that
  carries the mark. Anyone who wants to distribute this text without them can
  remove every reference to Project Gutenberg from the file, as section 1.E.9
  of that licence provides for, and the underlying translation remains free.

The application does not display the archive's header or footer: the build
reads only between the `*** START OF …` and `*** END OF …` boundary lines.

## Longfellow's notes

`content/works/inferno/authorities/longfellow-1867/text.txt` is a transcription
of Longfellow's own notes of 1867, taken from Wikisource's proofread text of
*Divine Comedy (Longfellow 1867) v1.djvu*, pages 237 and 239–359, fetched by
`tools/fetch-authority.ts` on 27 November 2026, pinned to the exact page
revisions recorded in `authority.json` and hashed.

Longfellow's notes are themselves in the public domain: published in 1867, by
a translator who died in 1882. This edition quotes the transcription of them
470 times, in the application, as the evidence for everything it says about
the world, and ships all 2,270 transcribed lines — 246 KB — inside the work's
manifest so that each quotation can be shown as the source has it.

### What was asked, and what was found — 20 December 2026

Until today this file said the transcription was **not** public domain, that
Wikisource contributors release their work under **CC BY-SA 4.0** and the
**GFDL**, and that the share-alike condition might therefore reach this
edition's own editorial layer. It named that as the question to settle before
Text Atlas is hosted or published.

It was put to Wikisource's own records, and they answer it:

- **The work page states the status of the text it hosts.** `Divine Comedy
  (Longfellow 1867)` carries `{{PD-old}}`, for the original and for the
  translation alike: *"This work was published before January 1, 1931, and is
  in the public domain worldwide because the author died at least 100 years
  ago."* That is the licence Wikisource displays for the transcribed text,
  and it is not CC BY-SA.
- **The scan is public domain.** The file the pages were proofread from,
  `File:Divine Comedy (Longfellow 1867) v1.djvu` on Wikimedia Commons, is
  marked public domain and credits Internet Archive item
  `divinecomedydant01dant`, whose OCR of the same volume carries the same
  notes.
- **CC BY-SA covers contributors' own work, not the transcription.**
  `Wikisource:Copyright policy` applies it to "user contributions" and to
  "original works including translations", and separately requires that every
  *source work* hosted there be public domain or freely licensed, tagged with
  its own status. A faithful transcription of a public-domain page is the
  source work, carrying the source work's status.

**Nobody here is a lawyer, and that has not changed.** What has changed is
that the position is now evidenced rather than assumed: the host of the text
labels it public domain, the scan is public domain, and the residual question
— whether proofreading keystrokes create a new copyright in a faithful
transcription — is one that United States law answers by requiring
originality, which a faithful transcription does not claim.

**Attribution is kept regardless**, because it is right and it costs nothing:
this file credits Wikisource and the page history of
`Index:Divine Comedy (Longfellow 1867) v1.djvu`, and `authority.json` pins the
exact page revisions that were fetched.

**And there is a fallback that needs nobody's permission.** The Internet
Archive's OCR of the same scan (`divinecomedydant01dant_djvu.txt`) is machine
output from a public-domain book and carries the notes in full. It is
two-column, hyphenated across lines and dirtier than the proofread text, so
using it would cost a reflowing tool and a verification pass — but it is there
if this position is ever disputed, and it is the route this project would
take, because a public-domain transcription is to be preferred every time
(decision 35).

## The typefaces

EB Garamond and IBM Plex Sans are installed from `@fontsource` and are licensed
under the SIL Open Font License 1.1 and the SIL Open Font License 1.1
respectively. Their licence files travel in `node_modules` and are not
redistributed here.

## Everything else

The editorial layer — summaries, explanations, commentary, historical notes,
interpretations, the map, the questions — was written for this edition by
Claude, an AI model, and checked against the source and against Longfellow's
notes by the build. It is this repository's own material. Under what terms it
may be used by anyone else is the open decision named at the top of this file.
