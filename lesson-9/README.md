# Lesson 9 — The Story behind Eponyms (Interactive Handout)

A standalone, self-contained interactive handout for Lesson 9, built from
`L9_Language_Arts_Student__1.docx`. Open `index.html` in any browser — no
internet connection, server, or login needed. Answers are saved in the
browser (localStorage) on the student's own device.

## What's inside

- **Part 1 — Crossword Puzzle**: 18×18 interactive grid, 24 words. Click a
  clue or a square, type the letters. Check / Hint / Reveal / Clear.
- **Part 1B — Decode the Message**: number code (T = 2, H = 16, W = 6 given).
  Typing a letter for a number fills it in everywhere. Decoded message:
  "MANY WORDS START OUT AS NAMES. OVER TIME, THEY TAKE ON NEW MEANINGS.
  AS YOU CAN SEE, NO MATTER WHERE A WORD COMES FROM, THERE IS ALWAYS A
  STORY BEHIND IT."
- **Part 2 — Vocabulary & Collocations**: A Sentence Completion (Sets 1–2),
  B Word Family, C Collocations, D Idioms and Phrases, E Passage Cloze
  ("The Story behind Photoshop"), F Vocabulary Multiple Choice. Word-bank
  chips, per-section Check (green = correct, red = try again) and Show
  answers.
- **Part 3 — Sentence Patterns 1–5**: collapsible cards with structure,
  Chinese explanations, usage notes, and examples. Fill-in blanks are
  auto-checked; rewrites and translations show a model answer and are
  self-marked (never auto-graded as wrong). Every rewrite/translation
  item also has a **Check my answer** button: it checks the student's
  sentence for the key elements of the model answer (punctuation- and
  case-insensitive) and shows each element as ✓ found or ✗ missing, with
  an overall verdict (Correct / Almost / Try again). If all key elements
  are present, "✓ I got it" is highlighted as the suggested mark — the
  student still taps it to confirm. The self-mark buttons now give a
  strong visible state (solid green "✓ You marked: I got it" / amber
  "↻ Marked: review later" label plus a highlighted item) and the mark
  survives reloads.
- **Part 4 — GEPT Intermediate Translation**: the "cardigan" passage, with a
  model translation and a checklist of 7 target phrases that tick off as
  they appear in the student's translation. It also has a **Check my
  answer** button (checks the 7 phrases plus cardigan, British officer,
  soldiers, keep warm, buttons, sweater, interesting story) and its own
  I got it / Review later self-mark.

## Teacher tracking (Google login + Firebase)

Students can sign in with Google (button in the header). When signed in,
their progress syncs to Firestore in the same free Spark project as the
Lesson 8 quiz, collection `handoutProgress`, one document per student
(doc id = Google uid): display name, class, seat, email, per-part
results (crossword correct/total, decode correct/total, Part 2 sections,
Part 3 fill-ins, free-text checked / got / review counts, Part 4
checklist), overall %, `lastActive`, `startedAt`. Syncing is debounced
(at most once every 5 seconds) and happens on checks, self-marks, and
answer changes. **Without signing in, the handout works exactly as
before, with answers saved only in the browser.** If Firebase cannot be
reached, a small note appears and learning is not blocked.

The teacher account is exactly `juno@cmsh.cyc.edu.tw`. When the teacher
signs in, a **Teacher dashboard** appears listing every student who has
synced: name, class, seat, email, overall %, per-part breakdown, status
(Not started / In progress / Completed), and last active time, with a
**Refresh** button and an **Export CSV** button (one row per student).
Students never see other students' progress — the dashboard is hidden
unless the teacher is signed in.

### Firestore rule needed (add in Firebase Console → Firestore → Rules)

```js
match /handoutProgress/{uid} {
  allow read: if request.auth != null
    && (request.auth.uid == uid || request.auth.token.email == 'juno@cmsh.cyc.edu.tw');
  allow write: if request.auth != null && request.auth.uid == uid;
}
```

Until this rule is published, syncing will fail quietly (students see a
"Sync paused" note) and everything still works locally. The rule must be
added before teacher tracking can work live.

## Answer-key note (Part 2E, blank 6)

The handout says three box options will NOT be used. The model answer for
blank 6 is **modify** ("to modify it digitally"), which leaves exactly
three unused options: chase, gossip, plural. **edit** is also accepted as
correct for blank 6.
