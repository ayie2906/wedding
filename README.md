# GDAS Bali — Intimate Weddings page

A single static page (`index.html` plus the photos in `images/`) for the Weddings page of gdasbali.com. No build step.

## Preview locally

Open `index.html` in a browser.

## Publish with GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
The page then goes live at `https://ayie2906.github.io/wedding/`.

## Before going live

- Replace `62XXXXXXXXXX` in `index.html` with the wedding team's WhatsApp number.
- Add booking, deposit and cancellation terms.
- Add the real social media links in the footer.


## Motion

- Petals drift over the hero photo, which slowly zooms; the title rises in line by line
- Still highlights band under the hero (four items fade in)
- Sections fade up on scroll, photos wipe in and drift with a light parallax, numbers count up, icons draw themselves
- Package cards lift on hover; enhancement rows slide open
- "Your Day, Unfolding" story photos wipe in as you scroll; the full-width vows photo drifts with parallax
- Gallery photos open full screen (arrows, swipe on phones, Esc to close)
- Closing invitation card rises in, its double frame opens from the centre, text appears line by line and the GDAS emblem breathes softly; the emblem also sits at the centre of the turning badge by the intro photos
- Photos are WebP; phones get smaller copies of the hero and the full-width vows photo
- No header of its own (it sits under the gdasbali.com menu). It has its own footer; remove the <footer class="site-footer"> block if gdasbali.com adds its own footer, so it does not appear twice.
- All motion is switched off for visitors who set "reduce motion" on their device
