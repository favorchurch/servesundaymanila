# servesundaymanila

Serve Sunday 2027 static volunteer page — **Favor Church Manila**. Serve Day: **Sunday, February 28, 2027**.

- **Design:** based on the Serve Sunday volunteer portal prototype (brand system: cobalt blue / orange-red / black / warm cream).
- **Data:** from the Serve Sunday masterfile Google Sheet (locations, activities, clusters, stats) — extracted read-only as of **Nov 24, 2026**. Update the `sunday` array in `index.html` when the sheet changes.
- **Content policy:** public information only. No internal planning data (volunteer slot targets, captain rosters, budget) and no personal contact details. Sign-up actions link out to the registration site (servesunday.favor.church).

## Run it

No build required — `index.html` is the whole page (HTML + CSS + JS inline). Open it directly, or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Location photos

Each entry in the `sunday` array has a `photo` field:

- **Filled** (8 entries so far): real photos from the partner's own website (Young Focus, Voice of the Free) or Wikimedia Commons (Rizal High School, Mandaluyong High School, San Pedro Calungsod Parish, Tondo streetscapes).
- **Empty** (`photo:""`): the card shows a branded cluster tile (E/W/S/N/CS/CC) instead of an unrelated stock photo.

**To add a photo from Google Maps:** open the location's Google Maps listing → click a photo → right-click → **Copy image address** → paste it into that entry's `photo` field. (If you prefer to self-host, save the image into a `photos/` folder and reference `photos/<id>.jpg`.) Please confirm image rights with each partner before launch.

## Placeholders to replace before launch

1. **Hero artwork** — the full-screen hero is a typographic placeholder; swap in the approved Serve Sunday 2027 campaign art (marked with a TODO comment in `index.html`).
2. **Recap video** — the black "LOOK BACK" panel holds a slot for last year's recap video.
3. **Story tiles** — the "Love looks like showing up" collage still uses stock photos; replace with approved Serve Sunday photos and partner stories.
