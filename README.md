<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/brand/hero-dark.svg">
  <img src=".github/brand/hero-light.svg" alt="Same Sign. Find signs where braille and print disagree. An emergency plate from the Kolkata metro: the print says &quot;to alert&quot;, the braille below it reads &quot;to avert&quot;, and the one wrong cell, a v where an l should be, is lit in amber." width="100%">
</picture>

# Same Sign

Some signs say one thing in print and something else in braille. The owner who ordered the sign usually can't read the dots, and a blind reader can't see the print, so nobody notices. This page shows real examples and our design sketches for an app and an agent that find such signs and follow them up until they are repaired.

[Open the page](https://wndi1130-dot.github.io/same-sign/) · [한국어](README.ko.md)

- We made it in December 2026 for our application to the AICD Global Hackathon 2027.
- There is no app code and no agent code here. The contest allows research and sketches before the kick-off on 16 January 2027, and building starts after that, in a different repository.
- The phone screens are drawings. The building and the lift in the example are made up. The four signs and the stamp are real.

## Four real signs

In 2022 the Korea Blind Union checked the braille signs in Korea's public arts centres, and about 1,200 of 3,200 had the wrong text.

An AI model read 247 public photos of braille dot by dot. These four came out of that run, and a person then counted their dots by hand.

| Where | Print | Braille |
|---|---|---|
| Metro train, Kolkata, 2023 | to alert train staff | to avert train staff |
| Restroom, Boston, 2017 | Accessible restroom | stair 2 |
| Fare table, Yokohama, 2008 | Nippori | Nishi-Nippori, the next station |
| Lift button, Lyon, 2020 | an arrow pointing up | down, written upside down |

The Kolkata plate is the one in the banner. The letter l has three dots and that cell has four, which turns "alert" into "avert" (keep away).

## How the idea works

```mermaid
flowchart LR
  A[Photo of a sign] --> B[Read the dots with the print covered]
  B --> C{Same as the print?}
  C -- no --> D[Agent asks the owner for photos and a fix]
  D --> E[A braille reader checks and closes it]
```

The AI compares the two texts and can ask questions and write drafts, but it can't send anything out of the app or buy anything. The owner decides which text is right. Only a person who reads braille can close a wrong sign, and safety signs always go to a reader, even when the camera finds no mistake.

## Look at it locally

`index.html` works on its own. Open it in a browser, no build step needed.

A small Node.js script draws the braille and the icons. If you edit `source.html`, rebuild the page with:

```bash
node tools/build.mjs
```

| File | What it is |
|---|---|
| `index.html` | The page. It works without a build step. |
| `source.html`, `tools/build.mjs` | The same page before braille and icons are drawn. `node tools/build.mjs` makes `index.html` again. |
| `img/`, `audio/` | Cropped photos and the short voice clips |

## Limits

- We don't know yet how well a phone can read worn or shiny dots. That gets measured first.
- We don't know how often braille is wrong in other countries. People mostly photograph signs that look right, so our photos can't tell.
- The photos are from 2008 to 2025, so some of these signs may have been replaced.
- Nobody on the team reads braille by touch.

The full list of open questions is on the page.

## Photos

The photos come from Wikimedia Commons and keep their own licences (CC BY-SA 4.0, CC BY-SA 2.0, CC BY-SA 2.0 KR, CC0, public domain). Names and links are at the end of the page, under "Photos, licences, numbers and AI".

## Licence

The page text and the build script are under the [MIT License](LICENSE). The photos keep the licences listed above, and our crops of the CC BY-SA photos are under the same licences.

<sub>Made by [Gwijebi](https://wndi1130-dot.github.io/).</sub>
