# Jurgus Torutööd OÜ — bilingual site sample

Cold-outreach design sample for **Jurgus Torutööd OÜ** (reg 12909721), a
five-person plumbing firm in Tartu with no website. Built from niche 08 of the
template system. Delivered in **Estonian and Russian**.

Two self-contained static sites, no build step, no dependencies, no external
network requests. Every page is one HTML file with CSS inlined; fonts and
images sit in each folder's own `assets/`.

```
jurgus-torutood-ou/      Estonian   index · services · about · contact
jurgus-torutood-ou-ru/   Russian    index · services · about · contact
```

## Deploy both folders together, as siblings

The language switch links `../jurgus-torutood-ou-ru/` and `../jurgus-torutood-ou/`.
**Upload the repo root, keeping both folders side by side.** Deploy one folder
on its own and the switch 404s — that is the only thing about this package that
can break.

Estonian is the primary version; point the domain at `jurgus-torutood-ou/`.

## Preview locally

Any static server from the repo root. For example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/jurgus-torutood-ou/
```

Opening the files directly with `file://` also works, though the cross-folder
language links behave better over HTTP.

## Before you change anything — read this

The whole premise of the sample is that **nothing about the business is
invented**. It goes to the business it describes, and the one person guaranteed
to read it knows what is true. The page asserts only what the Estonian business
registry and the company's own directory listing support.

**Do not add**, however tempting or however much it looks like the page has a
gap for it:

- Reviews, ratings, star scores, testimonials
- Years in business or "X years of experience" — the 2015 registration date is
  verifiable and was still deliberately left out
- Staff numbers, completed-job counts, reference projects
- Installer accreditations, brand-partner badges, licence marks
- Response times ("24h", "on site within the hour"), warranty lengths, price
  guarantees
- **Heat pumps, ventilation, air conditioning or heating plant.** Their
  registered activity is EMTAK 43222 — water piping and sanitary installation,
  100% of revenue. This is the one claim the recipient could disprove instantly.

The testimonial block is a deliberately empty labelled strip. It is an aside to
the prospect telling them that space is theirs to fill. It is not an oversight.

**The footer disclosure must stay** while the photography is stock:
`Näidisdisain — asendusfotod ja lahtiolekuajad` /
`Образец дизайна — стоковые фотографии и часы работы`. The opening hours are
placeholders and the disclosure is what makes that honest. If real hours are
supplied, narrow the disclosure back to the photography-only form; if real
photography replaces the stock, drop the photography clause.

The photographs are stock and are **not** their premises, and **not** their
work. No caption or alt text describes them as either — keep it that way. The
alt text names what is in the frame and stops there.

## The 2026-08-25 pass — photography and palette

Three photographs and the whole palette changed. Nothing about the business
changed; no claim was added, removed or reworded.

**Photography.** `r1-band`, `r1-about` and `r1-services` were replaced.
The old set was grey industrial infrastructure — a ship's painted pipe grid on
the front page, flanged plant-room headers, a stained concrete wall. Correct
about pipework, wrong about the customer, who is someone whose bathroom is
being redone. The new three are warm: a finished bathroom in dark slate and
oak on the front-page band, a brass mixer on marble in the about slot, a
copper outlet on a warm wall across the services band. `r1-cta` and
`r1-story` were already copper in warm light and were kept, so all five now
read as one set. Sources are Pexels and Unsplash, both free for commercial
use with no attribution required; nothing from Unsplash+ was used.

The front-page band is framed so the vanity sits at the horizontal centre of
the master file. That is deliberate: `.bleed img` is `object-fit: cover` with
`object-position: 50% 50%`, so at a 390px viewport the band shows the middle
of the frame and nothing else. Recrop it and check the phone, not the desktop.

**Palette.** Every ground and every ink was pulled one step warm, and the
accent was moved off pure orange toward copper. Against warm photography a
true grey reads blue; the page was colder than the pictures in it. Contrast
went up, not down — the floor moved from 5.34:1 to 5.74:1 and every pair
holds at or above its previous value. The favicon accent moved with the
palette. If you retune it again, re-measure: `--c-accent` is only legible on
the dark ground, and an accent fill still carries near-black text, never
white.

## Data on the page

All from the company's registry record and its own public listing.

| Field | Value |
|---|---|
| Name | Jurgus Torutööd OÜ |
| Registry code | 12909721 |
| Phone | +372 5556 2683 |
| Email | jurgus@hotmail.com |
| Location | Tartu, Tartumaa |

**No street address appears anywhere, deliberately.** The registered address is
Anne tn 92-108 — an apartment in a residential block, not premises. A website
inviting customers to someone's home is a real error, not a stylistic one.

Opening hours are placeholders, disclosed as above. Service area is omitted
entirely because no source confirms which towns they cover.

## Accessibility and quality

Verified before hand-off:

- 20/20 on the project's automated gate, all 4 pages × both languages
- No horizontal overflow at 1440 / 1180 / 1040 / 834 / 640 / 390 / 360 / 320
- Contrast floor 5.74:1, nothing below WCAG AA
- Every control has a visible focus ring
- Zero external network requests; nothing loads from a CDN
- Cyrillic renders in the real Geist family, not a system fallback

The contact form is **not wired to anything** — it is a design sample and says
so in its own note. Connect it to a real endpoint before the site goes live, or
remove it and leave the phone and email.
