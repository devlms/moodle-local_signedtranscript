# Changes

## Unreleased

- A student's transcripts and the registrar's list use the short date, clear buttons, and mark a revoked or altered transcript in red.
- On a phone, each table row reads as a card, so no column or button is cut off. Screen readers still get a table.
- Colours follow the site theme on Moodle 5.x.
- The transcript and the public check page follow a dark theme.

## 1.2.0 (2026-12-18)

Renamed from local_transcript to local_signedtranscript, because an older project already used that name and a Moodle site can hold only one plugin per name. Features are the same. To Moodle this is a new plugin: it does not take over data or settings from local_transcript.

## 1.1.0 (2026-11-08)

Redesigned pages, same features.

- The verify page shows the transcript as a document: the verdict and a seal first, the institution as letterhead, the student's name, the code spaced for reading aloud, and grades in an aligned column.
- Revoked, altered and unknown codes show the verdict only.

## 1.0.0 (2026-11-08)

First stable release.

- Deleting a student's account revokes their transcripts, and the verify page treats any transcript of a deleted account as revoked.
- A revoked or altered transcript shows its status only, never the student's name or grades, and cannot be downloaded as a PDF.
- Grades hidden in the gradebook, and grades in courses that hide them from students, stay off transcripts.
- The signing secret can live in config.php as $CFG->local_transcript_secret. A missing secret is an error once transcripts exist, instead of a new secret that would mark every transcript as altered.
- PDFs use a font that covers Arabic, Cyrillic and other non-Latin names.
- The manage list leaves out deleted accounts.
- Transcripts issued before the plain-text names change in 0.1.0 may show "&amp;" in names; issue a new one to fix it.
- CI covers Moodle 4.5, 5.0, 5.1, 5.2 and 5.3 on PostgreSQL and MariaDB.

## 0.1.0 (2026-11-06)

First alpha.
