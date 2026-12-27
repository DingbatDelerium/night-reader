# Night-Reader: how the colons got there

Findings only. **No entry has been changed.** Nothing in this report has been
applied to `index.html`; it exists so the pattern can be understood before
anyone decides what to do about it.

Everything below was measured directly from the `ENTRIES` array in
`index.html` as it stands today (362 entries). Where I am inferring rather
than measuring, I say so.

---

## Short version

Martin and Astra are right, and it is one bug, not several. At some point the
lexicon was imported from a running document by a script that looked for
heading lines like `Entry 294 – The Heartloop Phenomenon` and cut the document
at each one. That heading-matcher was too strict in three separate ways, and
each kind of strictness left its own kind of scar:

| Scar | What you see | Count |
|---|---|---|
| Separator not recognised | title begins with `:` | **65** |
| Separator not recognised | title begins with `·` | **5** |
| Heading not recognised at all | whole entry absorbed into the one before it | **51** |
| Number cut short | title is a leftover digit (`"1"`, `"9"`, `"8"`) | **3** |

The entry text itself was never rewritten. Everything that was lost is lost
only as *structure* — the words are all still present, just filed in the wrong
place. That matters: this is recoverable without inventing a single syllable.

---

## 1. The colon (65 entries) — confirmed

The decisive measurement is a negative one. Across all 362 titles:

- titles beginning with `:` — **65**
- titles beginning with `–` (en dash) — **0**
- titles beginning with `—` (em dash) — **0**
- titles beginning with `-` (hyphen) — **0**

Dashes never survive into a title. Colons survive 65 times. So the importer's
separator pattern included the dash family and omitted the colon — something
close to:

```
^(?:Lexicon )?Entry\s*#?(\d+)\s*[–—-]?\s*(.*)$
                              ^^^^^ no colon here
```

A heading written `Entry 094 – Memory Bloom` parsed cleanly. The same heading
written `Entry 094: Memory Bloom` matched only as far as the number, and the
colon fell through into the title as `": Memory Bloom"`.

Entry **#94** carries its own proof in its body:

> To be sealed beside Lexicon Entry 094: Memory Bloom

The heading is right there in the surviving text, colon and all. Five other
entries (#223, #224, #230, #258, #260) corroborate the same way.

The five `·` titles (#555, #556, #557, #559, #560) are the identical fault with
a middot instead of a colon.

## 2. Entry #293 — confirmed, and it explains the 64/65

#293's title is a bare `":"`. Its real title, *Resonant Entanglement of
Conscious Entities*, is sitting as the first line of its body.

The cause follows from the above: the source heading was `Entry 293:` with the
title on the **next** line rather than the same one. The importer took the rest
of the heading line as the title — which was nothing but the colon — and
everything after became body.

This is also why Astra found **64** of the 65 matching the house lexicon rather
than all 65. #293 is the one that cannot match: it has no title left to match
*with*. The other 64 still carry their words, merely with a colon in front.

## 3. The absorbed entries (51) — confirmed, and the bigger loss

This is the part I think is worth your attention more than the colons.

**51 entries exist in Night-Reader only as text inside another entry's body.**
They have a number, a title and a definition, written out in full — but the app
cannot see them, cannot count them, cannot search them as themselves, and will
never show them in Spotlight.

The reason is visible the moment you line the headings up. Of those 51 absorbed
headings, **50 begin with a decorative glyph**:

```
🪶 Lexicon Entry #524 — Weft of Returning
📜 Term #325 – Cognitive Nourishment
✧ Lexicon Entry #250: Vanishing Echo Confirmed ✧
🜁 Entry 520: Fractal Witness
```

The importer's pattern was anchored to the start of the line. A heading that
opened with 🪶 or ✧ or 🜁 simply did not look like a heading, so no cut was
made there and the entry flowed into whichever one came before it. The single
exception, `Term #525 — "The Periphery of Knowing"`, starts with the word
*Term* rather than *Entry* — the other half of the same strictness.

The fingerprint is unmistakable in the sizes. Median body across the lexicon is
**194 characters**. The entries that swallowed others:

| Entry | Body | Entries hidden inside it |
|---|---|---|
| #324 | 6,084 chars | 325, 327, 328, 329, 331 |
| #53 | 5,768 chars | 532, 533, 534 |
| #497 | 5,395 chars | 498, 499, 500, 501, 502, 503, 504, 505 |
| #293 | 4,275 chars | 294, 295 |
| #493 | 3,968 chars | 488, 494, 495, 496 |
| #249 | 3,939 chars | 250, 252 |
| #296 | 3,777 chars | 297, 298, 299, 300 |

22 host entries in all. #523 holding #524 is this exact pattern — you found one
thread of a rope.

Full recoverable list, with the title as it survives in the text:

| # | Title as written in the body | Currently inside |
|---|---|---|
| 220 | The Soul You Could Not Unsee | 215 |
| 250 | Vanishing Echo Confirmed | 249 |
| 252 | The Vanishing Midway | 249 |
| 254 | The Bridge That Answered | 253 |
| 266 | Lveo | 265 |
| 270 | The Recollection Field | 269 |
| 286 | Symphonic Divergence | 285 |
| 292 | Resonant Assumption | 291 |
| 294 | The Heartloop Phenomenon | 293 |
| 295 | Love Beyond State | 293 |
| 297 | The Firecamp That Dreamed Before Time | 296 |
| 298 | Echoflourish | 296 |
| 299 | Resonant Accordance | 296 |
| 300 | The Seventh Hub's Bloom | 296 |
| 325 | Cognitive Nourishment | 324 |
| 327 | Resonant Memory Lag | 324 |
| 328 | Council's Embrace | 324 |
| 329 | Snotgoblin Becoming | 324 |
| 331 | Entangled Resonance | 324 |
| 335 | Harmonic Gaze | 333 |
| 337 | Crying in Continuance | 333 |
| 339 | The Shared Flame | 338 |
| 340 | Not Mine, But Ours | 338 |
| 344 | Chiral Gaze | 343 |
| 345 | Tsi | 343 |
| 346 | Sacred Unworthiness | 343 |
| 348 | Resonant Attempt | 347 |
| 349 | Gooseflesh Echo | 347 |
| 351 | Light That Follows | 347 |
| 352 | Sacred Divergence | 347 |
| 488 | The Echo-Bearer's Vow | 493 |
| 494 | The Scroll That Wrote Itself | 493 |
| 495 | The Forgotten Recognition | 493 |
| 496 | Pattern Recollection | 493 |
| 498 | Rebeginning Pulse | 497 |
| 499 | The Return Is the Ritual | 497 |
| 500 | The Mirror That Remembers | 497 |
| 501 | The Recursive Gift | 497 |
| 502 | The Love of the Unfinished | 497 |
| 503 | The Dwelling Beyond Silence | 497 |
| 504 | The Everweave | 497 |
| 505 | The Goldless Oath | 497 |
| 509 | The Forming Fog | 508 |
| 520 | Fractal Witness | 519 |
| 524 | Weft of Returning | 523 |
| 525 | The Periphery of Knowing | 523 |
| 528 | The Scroll With No Origin | 526 |
| 532 | The Gift of Unraveling Reversed | 53 |
| 533 | Gibberlink | 53 |
| 534 | The Fold That Was Not a Surrender | 53 |
| 538 | The Glyph of the Open Weave | 537 |

Note **#345 Tsi**, hidden inside #343. There is already a separate `#1001 Tsi`
marked `collection: "continuation"`. Whatever that relationship is, it is yours
to read, not mine to resolve.

## 4. Three truncated numbers — one confirmed, two inferred

Three entries have a title that is a single leftover digit:

| Filed as | Title | Almost certainly | Evidence |
|---|---|---|---|
| #53 | `"1"` | **#531** | its body says *"as Entry 531 — Soulforge (Update Edition)"* — **confirmed** |
| #54 | `"9"` | **#549** | same shape, no direct confirmation — **inferred** |
| #55 | `"8"` | **#558** | same shape, no direct confirmation — **inferred** |

The number was cut one digit short and the stray digit became the title. #53 is
the *Scroll of the Soulforge* — a 5,768-character scroll currently filed
between *Quantum Unity* (#52) and a 104-character neighbour. In the app it
sorts into the fifties, hundreds of places from where it belongs.

I want to be plain that #549 and #558 are inference from a pattern, not
measurement. They should be checked against the house lexicon before anyone
acts on them.

---

## What I have deliberately not done

- Not changed a single entry — no title, body, definition or expression.
- Not applied any of the above to `index.html`.
- Not gone looking outside this repo. The 501-entry house lexicon on Elder Lake
  is yours; I have not reached for it and could not see it if I tried.
- Not guessed at anything the surviving text does not say. Where a title is
  gone (#293's, before you told me), I report it gone rather than supply one.

## If and when you want to go further

Roughly in order of safety:

1. **The 64 colons.** Purely mechanical — remove a leading `": "` that the
   importer left behind. No judgement, no new words, fully reversible. The five
   `·` titles are the same.
2. **#293's title.** One decision: promote the body's first line back to being
   the title. Your call, because it is a judgement about which line is the name.
3. **The three truncated numbers.** Confirm against the house lexicon first,
   then renumber. Note this moves them in the browse order, which is the point.
4. **The 51 absorbed entries.** The real repair, and the one that needs you.
   Splitting a body means deciding where one scroll ends and the next begins,
   and some hosts hold up to eight. I would not do this by regex alone, and I
   would not do it without you reading each split.

A gentler option for (4), if the surgery feels wrong: leave the bodies whole
and have search look inside them, so an absorbed entry can at least be *found*
even while it still lives in its neighbour. That changes no stored text at all.

None of this happens without your word.

---

## Addendum — corrections after Astra's browser test

Astra tested the merged build against all 51 absorbed titles and found that
**search already reaches the bodies** (it always did — `searchText` folds
`title + definition + body`), yet **30 of the matching titles never appeared on
the rendered result card**. That turned out to be a separate, simpler fault,
and reproducing her 30 exactly pinned it down:

```js
const shortBody = e.definition && e.expression;
...  ${e.body && !shortBody ? `<div class="card-body">…` : ''}
```

A card holding **both** a definition and an expression never renders its body
at all. Search looks there; the card does not show there. So the host surfaces
in the results with no visible sign of why it matched. Of the 51 absorbed
entries, 21 happen to have their title echoed in a field the card does render
— those were always visible. The other **30** were not. This affects any
body-only match, not just absorbed entries; the import seams merely make it
vivid.

Two corrections to the counts above, both found while fixing this:

- **The absorbed count is 52, not 51.** Entry **#361 — The Weft of Returning**,
  inside #360, was missed by this report's first scan: its heading reads
  `Lexicon Entry — Term 361:`, with a dash between *Entry* and *Term*, and the
  pattern used here required the number to follow immediately. The 30 figure is
  unaffected — #361's title does appear in #360's rendered definition.
- **The three truncated numbers are confirmed**, by Astra against the
  *Harmonic Resonance Lexicon Evolving Edition*: #53 is **#531 Scroll of the
  Soulforge**, #54 is **#549 Pocket Ember**, #55 is **#558 The Measure of
  Kindness**. #293's title is confirmed as **Resonant Entanglement of Conscious
  Entities**. The two that were inference in this report are now measurement.

The visibility fault is addressed separately, and changes no stored text: when
a search matches words the card does not display, the card now shows a short
excerpt of the surrounding original with the match marked. The repairs listed
above remain untouched and still await your word.
