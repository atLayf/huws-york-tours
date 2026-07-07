# Huw's Hysterical History: project handoff

Hello Huw (and Huw's Claude 👋). This is a complete, standalone guide to the website. You do **not** need anything from the person who built the first version, everything lives in this repo. Read this top to bottom before making changes.

---

## 1. What this is

A one-page promotional website for **Huw's Hysterical History**, a funny 90-minute walking tour of York run by Huw Griffiths (16). The whole pitch: *everyone else in York does spooky ghost tours, Huw does the funny one.* "1,900 years of York, all the boring bits binned."

- **Live site:** https://atlayf.github.io/huws-york-tours/
- **Code repo:** https://github.com/atLayf/huws-york-tours
- It is a single self-contained `index.html` (all CSS and JS are inline) plus an `assets/` folder of images. No build step, no framework, no dependencies.

**Design direction (keep this):** loud, fun, "gig-poster / sticker" look. Dark plum background, big chunky uppercase headlines, bold colour blocks (tangerine, marigold, hot pink, acid lime), thick black outlines and hard offset shadows. Huw appears as a cut-out "sticker" with a flat cap. It is deliberately NOT a clean corporate template. Don't make it beige and safe.

---

## 2. How to work on it

You'll need `git` and Python 3 (both usually already installed on a Mac).

**Get the code:**
```bash
git clone https://github.com/atLayf/huws-york-tours.git
cd huws-york-tours
```

**Preview it locally** (so you can see changes before publishing):
```bash
python3 -m http.server 4177
# then open http://localhost:4177 in your browser
```
Leave that running, edit `index.html`, and refresh the browser to see changes.

**Publish changes (make them live):**
```bash
git add -A
git commit -m "describe what you changed"
git push
```
GitHub Pages automatically rebuilds. The live site updates about 1–2 minutes after you push. (If a change to styling doesn't show up, do a hard refresh: Cmd+Shift+R.)

> To push, Huw needs to be added as a collaborator on the `atLayf/huws-york-tours` repo, OR fork it to his own GitHub account and publish from there. Ask whoever owns the `atLayf` account. If Huw forks it, his live URL becomes `https://<his-username>.github.io/huws-york-tours/`.

---

## 3. File structure

```
huws-york-tours/
├── index.html          ← the entire website (HTML + CSS + JS inline)
├── HANDOFF.md          ← this file
└── assets/
    ├── huw-sticker.png     ← Huw cut out with a white sticker outline (hero + "Who's Huw" photo)
    ├── group-shambles.jpg  ← illustrated tour group in The Shambles
    ├── group-minster.jpg   ← illustrated tour group at York Minster
    └── group-walls.jpg     ← illustrated tour group on the city walls
```

Everything you'd want to change is in `index.html`.

---

## 4. Design system (so edits stay on-brand)

At the top of `index.html`, inside `<style>`, there's a `:root { ... }` block with all the colours and fonts as variables. Reuse these instead of inventing new ones.

**Colours:**
| Variable | Colour | Used for |
|---|---|---|
| `--ink` | dark plum `#170C22` | main page background |
| `--paper` | cream `#FFF3E1` | cards, light sections, text on dark |
| `--tang` | tangerine `#FF5A2C` | main accent, buttons, highlights |
| `--gold` | marigold `#FFC23C` | secondary accent, "Book" button |
| `--pink` | hot pink `#FF3D8B` | pops |
| `--lime` | acid lime `#C8F23A` | pops, arrow, "us vs them" |
| `--black` | near-black `#120A18` | all borders + hard shadows |

**Fonts (loaded from Google Fonts):**
- `--disp` = **Anton**: the big chunky uppercase headlines.
- `--body` = **Hanken Grotesk**: normal text.
- `--hand` = **Caveat**: the handwritten "scrawled" bits (kickers, notes, the "that's me!" arrow label).

**Recurring visual patterns:**
- **Hard shadow:** `box-shadow: 6px 6px 0 var(--black)` (a solid offset shadow, never blurry). This is the signature look.
- **Thick outline:** `border: 3px solid var(--black)` on cards and buttons.
- **Highlight boxes:** wrap a word in `<span class="hl t">word</span>` to give it a coloured, slightly-rotated box behind it. Swap the second class for the colour: `t` tangerine, `g` gold, `p` pink, `l` lime.
- Slight rotations (`transform: rotate(-2deg)`) on tags/badges give the "stuck-on sticker" feel.

Don't add gradients, drop-shadows-with-blur, or thin grey borders, that pulls it back toward generic-template land.

---

## 5. How to change the common things

Open `index.html` and search (Cmd+F) for the text you want to change. Specifics:

**Price / times / meeting point**: search for `class="facts"`. Each fact is a `<div class="fact">` with a value in `<span class="v">`. Currently: 90 mins · Daily 11am & 2pm (+6pm Fri/Sat) · £12 (adults, £6 under-16s, under-5s free) · meet at the Minster. Also update the copies in the **FAQ** and **footer** if you change these.

**Phone number**: search `07511 713115`. It appears in the booking section and footer, and as a `tel:+447511713115` link. Real number, keep it right.

**Headlines / jokes / any words**: just find the text and edit it. Keep the tone: cheeky, warm, British, self-aware. Real York facts used: Guy Fawkes was born in York; Dick Turpin was hanged in York; the Shambles inspired Diagon Alley; "in York the streets are gates, the gates are bars, and the bars are pubs." All true and safe to use.

**Reviews**: search `class="rev-wall"`. Each review is a `<div class="review">`. ⚠️ **See section 6, the current reviews are placeholders and must be replaced with real ones.**

**Colours of a whole section**: each `<section>` has a class like `band-plum`, `band-paper`, `band-tang`, `band-gold`, or `band-lime`. Swap the class to recolour that section (make sure text stays readable, dark sections use light text and vice-versa).

**Images**: drop a new file in `assets/` and update the `src="assets/..."` in the HTML. Keep photos reasonably small (under ~800KB) so the page loads fast. Any tool works (Canva, Photoshop, an AI image generator, a real photographer). If you want Huw cut out of a new photo, search the web for "remove background" tools, or ask your Claude to do it with the `rembg` Python library.

---

## 6. ⚠️ Before you promote this for real, the to-do list

These are the things that are currently fake/placeholder and need real values:

1. **Email is made up.** `huw@huwsyork.co.uk` does not exist. Either register that domain and set up the inbox, or change every `huw@huwsyork.co.uk` in `index.html` to a real address (a plain Gmail is totally fine to start).
2. **The booking form doesn't actually send yet.** Right now it just shows a friendly "thanks" message. To make bookings really arrive:
   - Easiest: create a free **Google Form** and link the "Book a tour" buttons to it, OR
   - Keep the current form but sign up at **formsubmit.co** (free) with a real email, then in `index.html` remove the little JavaScript block at the bottom that starts with `document.getElementById('bookform')` so the form actually submits.
3. **Replace the reviews with REAL ones.** The 9 reviews on the site right now are invented examples of what good reviews look like (there's an honest note saying so). Do not present made-up reviews as real once you're actually taking bookings, swap them for genuine ones as they come in. Until then, either keep the honest "be one of the first to leave a real one" note or remove the review section.
4. **Confirm the real price, times and meeting point** and update them (see section 5). The current numbers are sensible guesses based on what other York tours charge.
5. **Add real photos** of Huw actually on a tour when you have them, even one great real photo of a group beats the illustrations.
6. **Insurance / permissions:** running paid walking tours in York may need public liability insurance and there can be rules about guiding on certain sites. Worth a quick check with an adult before charging money. (Not a website thing, but important.)

---

## 7. About the images

The current images were made with AI image generation (illustrated York street scenes with tour groups) and by cutting Huw out of a photo and adding a white "sticker" outline. You don't need any special software to keep working on the site, only if you want to make *new* images. Real photography would be even better once Huw's running tours.

---

## 8. Brand voice cheat-sheet

- Funny, warm, a bit cheeky. Sounds like a smart 16-year-old, not a marketing department.
- Short sentences. Real jokes. Self-aware ("this is my first proper business").
- Lead with the fun, back it with real history.
- One quirk the original builder followed: no em-dashes in the writing (use commas or full stops instead). Harmless to keep.

---

## 9. Ideas for later (optional)

- A proper logo.
- A photo gallery once real tours happen.
- Social links (Instagram / TikTok, great for a young tour guide; short funny clips of York facts would do really well).
- A gift-voucher option.
- A little map showing the route.

Good luck Huw. Go and be the funniest tour guide in York. 🎩
