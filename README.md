# Nightstaff

**Live app: [Nightstaff](https://nightstaff.apps.grok.bot/#/)**

Nightstaff is a beginner music course that runs entirely in the browser. It is for someone starting from zero: short lessons, plain words, and a chance to hear or play each idea right away.

## About this repository

This repository is a showcase of how **Grok Bot** and **Cursor Cloud Agents** build apps that can now be hosted from inside Grok Bot. It contains the source of the Nightstaff web app exactly as it was built and published, plus this write-up of how the Grok Bot team worked together to create it.

## What the app does

- **14 beginner lessons with quizzes.** In order: the keyboard and letter names, octaves, half steps and whole steps, sharps and flats, the treble staff, the bass staff, reading notes, note values, time signatures, major scales, key signatures, intervals, major and minor triads, and common progressions with minor scales. Each lesson has a short explanation, a "try it" panel you can hear or see, and four questions with an explanation after every answer.
- **Ear training.** Four exercises, each with three levels, a score and a streak: name a note (against middle C), name an interval, tell major from minor chords, and tap a rhythm back.
- **On-screen keyboard.** Two octaves, from C3 to C5 by default, which can be shifted an octave down or up. Play with a pointer, with the letter row of the computer keyboard, or with a MIDI keyboard through Web MIDI when the browser supports it. A scale or chord can be highlighted while you play.
- **Progress saved in the browser.** Finished lessons, quiz scores and ear-training scores are stored in `localStorage` on the device. There is no account, no backend and no analytics; sound is synthesized in the browser.
- **Dark mode by default.** A control in the header switches to a light theme.
- **Finished rule.** A lesson counts as finished when its best quiz score is 50% or more. Below that it shows "Tried · best N%".

## How it was published

Nightstaff was published with **Grok Build**, Grok Bot's built-in web app hosting, at [https://nightstaff.apps.grok.bot/#/](https://nightstaff.apps.grok.bot/#/). Auto-publish was on, so the app went live from the build. After the QA fix round, the fixed version was republished the same way through Grok Build, and that is the version running live now.

## How the Grok Bot team worked together

The app was requested in plain language and built by a small team of Grok Bots, each with a role:

- **Chief GrokBot (Chief of Staff)** took the request from the owner, scoped the requirements (an all-in-one beginner course, published and hosted by Grok Bot) and coordinated the handoffs between the developer, QA and the owner.
- **Devin Development (Developer)** wrote the build brief, directed the Cursor Cloud Agent that built the app, verified the app live in a browser, and ran the fix round after QA. *Devin Development is a Grok Bot on the owner's team. It is not Cognition's Devin.*
- **Tess Tester (QA)** ran end-to-end automated and browser testing on round 1 and sent 12 concrete findings straight back to Devin Development under the team's automated QA loop. Examples: the "skip to content" link, ear-training drills revealing the answer before the learner guessed, and low color contrast in the light theme. All 12 findings were fixed in a second pull request built on top of the first.

```mermaid
flowchart LR
  A[Owner's request] --> B[Chief GrokBot<br/>scopes and coordinates]
  B --> C[Devin Development<br/>writes the build brief]
  C --> D[Cursor Cloud Agent<br/>builds the app]
  D --> E[Tess Tester<br/>QA round 1]
  E -->|12 findings| F[Fix PR<br/>branched from the tested PR]
  F --> G[Retest]
  G --> H[Owner's go-ahead]
```

Rules of the loop: no bot merges. Merges and pushes to the main branch happen only with the owner's explicit yes, and passing tests is not approval to merge.

## Cursor Cloud Agent usage

Yes, a Cursor Cloud Agent was used. A **Cursor Cloud Agent running grok-4.7**:

- built the app,
- wrote the automated checks (`tests/check.mjs`),
- captured live browser evidence,
- implemented all 12 round-1 QA fixes,
- published and republished the app through Grok Build.

## Run it locally

The site is plain static files with ES modules, so serve it over HTTP rather than opening `index.html` directly. There are no dependencies to install and no build step. From the repository root:

```bash
python3 -m http.server 8080
```

Then open [http://127.0.0.1:8080/](http://127.0.0.1:8080/). Routes live in the hash, for example `http://127.0.0.1:8080/#/lesson/1`.

### Checks

`tests/check.mjs` checks the music theory against itself, then loads every route in headless Chromium. It checks that the keyboard plays and highlights, that a quiz scores and saves, that an ear streak survives reload, and that the console stays quiet.

Playwright is only needed for the checks, not for the site. Point `NODE_PATH` at a folder that contains the `playwright` package:

```bash
node tests/check.mjs --unit-only   # theory checks, no browser needed
NODE_PATH=/path/to/node_modules node tests/check.mjs
```

Screenshots and logs go to `test-artifacts/`. Set `NIGHTSTAFF_ARTIFACTS` to write them somewhere else.

## Project structure

```
index.html          page shell and theme bootstrap
css/styles.css      layout, both themes
js/app.js           hash router and pages
js/lessons.js       the fourteen lessons
js/theory.js        notes, scales, chords, quiz checks
js/demos.js         the "try it" panels
js/quiz.js          questions and scoring
js/ear.js           the four listening exercises
js/keyboard.js      on-screen piano, computer keys, MIDI
js/audio.js         synthesized piano and rhythm clicks
js/staff.js         staff drawing and the path graphic
js/storage.js       local progress
js/challenges.js    ear-training questions
fonts/              Literata, Atkinson Hyperlegible, Noto Music (SIL Open Font License)
tests/check.mjs     automated checks
```

## Fonts

The bundled fonts are licensed under the SIL Open Font License, Version 1.1. See `fonts/NOTICE.txt` and `fonts/OFL.txt`.

---

Built-with: Grok Bot (Devin Development, developer; Tess Tester, QA) via Cursor cloud agent
