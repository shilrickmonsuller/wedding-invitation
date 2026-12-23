# Shilrick & Anna — Wedding Website

Single-page wedding invitation for GitHub Pages. Mobile-first, no build step.

## Upload to GitHub Pages
1. Put `index.html` at the root of your repository, with your images in an `assets/` folder beside it.
2. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. Your link will be `https://YOUR-USERNAME.github.io/YOUR-REPO/`.
4. In `index.html`, replace `YOUR-USERNAME/YOUR-REPO` in the two `og:` tags near the top so the link shows a nice preview in Messenger/Facebook.

## Files in `assets/`
Upload the whole `assets/` folder from the zip. It replaces your current one.
- Photos: couple-portrait.jpg, story-cafe.jpg, gallery-1 … gallery-12.jpg, gcash-qr.jpg
- Flowers (compressed for phones): floral-1, floral-3 … floral-7.webp, wedding-bouquet.webp
- Other: monogram.png, favicon.png, guest-attire-guide.jpg, wedding-bouquet.png (used for link previews)

These old files are no longer used and can be deleted from GitHub: floral-1 … floral-7.png, floral-2.webp (if uploaded), guest-attire-guide.png, mood1–3.jpg, reference_3.png, reference_22.png.

## Placeholders still to fill
Placeholders appear on the page with a dashed underline. Search `index.html` for `class="tbd"` to find them all:
- RSVP deadline (appears in RSVP and FAQ)
- Our Story: years/dates and the four short stories
- Schedule: guest arrival time and reception start time
- FAQ: arrival time, plus-one/children policy, parking, ceremony photo policy, contact person & number
- Venue: full street address
- Travel notes and accommodation details

Also in the `CONFIG` block at the bottom of `index.html`:
- `end` — reception end time (only used for calendar entries; currently 9:00 PM as a placeholder)
- `sheetUrl` — your Google Apps Script web app link (see RSVP below)

## RSVP (guests search their name, answer for each person, saved to your Google Sheet)
1. In your Google Sheet open **Extensions → Apps Script**, replace all the code with `rsvp-google-sheet.gs`, and save.
2. **Deploy → Manage deployments → pencil icon → Version: New version → Deploy.** The `/exec` link stays the same and is already in `sheetUrl` in `index.html`.
3. Add a tab named **Guests** (or open your `/exec` link with `?action=find&q=test+name` once and it is created for you). Columns: **A Group** (a unique ID per household, e.g. G001), **B Guest name** (first and last), **C Note** (optional, e.g. "Groom's side", shown only when two reservations share a name). Seats = number of rows with the same Group ID.
4. Guests type their first and last name, see their reserved seats and the names on their reservation, and choose Attending / Not Attending for each. Answers land on the **RSVP** tab, one row per guest. Guests can return and update their answers; the new answers replace the old rows.
5. A **Summary** tab (head count, who is attending, not attending, no reply yet, by household) is created and refreshed automatically after every RSVP. Use the **Wedding RSVP → Refresh summary** menu after editing rows by hand.
6. Keep the Sheet private. Do not put its link on the site.

## Entrance and music
- The entrance uses `entrance-bouquet.webp`. Link previews use `og-image.png`.
- **Music:** add your own MP3 as `music.mp3`. It starts when a guest taps the bouquet and fades in. A small ♪ button (bottom-left) pauses or resumes it. If `music.mp3` is not uploaded, the button stays hidden and nothing breaks.
- The link-preview tags already use `https://shilrickannagrace.adaywithjesus.uk/` (from the `CNAME` file).

## What's new in this version
- Added Our Story, Event Details & Schedule, FAQs, and Accommodations sections
- Large "Menu" button with full-screen menu on phones; floating RSVP button
- Bigger text and tap targets; attendance as large tap options; +/− guest counter
- Fixed the broken calendar button; added Google Calendar and Apple/Outlook buttons
- Waze link alongside Google Maps
- Gallery viewer with next/previous and swipe
- Opening screen is now the tap-the-bouquet entrance (petals burst, then the invitation appears). It shows once per visit and is skipped for direct links (e.g. `…/#rsvp`)
- Link-preview tags, cleaned-up styles, reduced-motion support

`WORDING.md` has ready-to-use text for printed invitations, posts and messages.
