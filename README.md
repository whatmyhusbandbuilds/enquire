# wmhb enquiry page

The page people open from the link in the wmhb Instagram bio. They fill in a short letter and send it. Each enquiry lands as a new row on the **Enquiries** tab of the wmhb tracker (the one the wmhb app reads), with status New, and an alert email goes to the business inbox.

**Live page:** https://wmhb.co.nz (the old address, whatmyhusbandbuilds.github.io/enquire/, forwards there)

## What each file is

| File | What it does |
|---|---|
| `docs/index.html` | The page itself: header, photo, the letter, the two pickers, the sent and could-not-send screens. Text you might want to change (headline, the line under it, "what happens next") is here. |
| `docs/styles.css` | How it looks: colours, sizes, spacing. Brand colours are at the top. |
| `docs/app.js` | How it behaves: the blanks opening one after another, checking answers, saving on the phone, sending. |
| `docs/assets/` | The guestbook photo (two sizes), the favicon and the link preview picture. |
| `docs/fonts/` | Inter Tight, cut down to the letters and weights the page uses. |
| `design/` | The approved screens (F1 to F9) and the wmhb design system. Reference only, not served. |
| `assets/` | The original guestbook photo. Reference only. |

Only the `docs/` folder is published. `backend/`, `CLAUDE.md` and `START-HERE.md` stay on the laptop and are never pushed, because they name the private tracker.

## Where the enquiries go

Near the top of `docs/app.js` is this line:

```js
const ENQUIRY_ENDPOINT = 'https://script.google.com/macros/s/.../exec';
```

Since swap day (8 Dec 2026) that is the web address of the **wmhb app 2** Google Apps Script, the same back end the wmhb app uses. Its code is `new/Code.gs` in the whatmyhusbandbuilds/wmhb repo. For the enquiry page it does one thing, with no key: it adds one row to the Enquiries tab of the tracker (status New, got in touch by Website form) and emails the alert to the business inbox. Every other request to it needs the app's private key. The venue goes on the first line of the Message column ("Venue: Hamilton Gardens"), then "WhatsApp: 021 …" when they gave a number, with their note underneath. It allows 15 enquiries an hour, and the hidden website field is a spam trap.

Before swap day the page sent to the old **wmhb enquires** script, which wrote to the old "wmhb business tracker". That script and tracker are kept, untouched, as a backup.

## Update the page

1. Change the file (or open Claude Code in this folder and say what you want, for example "change the line under the headline").
2. In a terminal in this folder, run:

   ```
   git add -A && git commit -m "what changed" && git push
   ```

3. The live page updates in about a minute. If a phone still shows the old version, close the page and open the link again.

## Update the backend (Code.gs)

The back end is part of the wmhb app now. Change `new/Code.gs` in the wmhb repo, then in the **wmhb app 2** Apps Script project: paste in the new code, save, then **Deploy → Manage deployments → pencil (edit) → Version: New version → Deploy**. This keeps the same web address, so the page keeps working. Never use "New deployment" for an update: that makes a new address and the page would stop sending until `ENQUIRY_ENDPOINT` is changed.

The alert email goes to the address in the script property `ALERT_TO` (addresses separated by commas). To add another address, for example Sara's, change that property in the project's settings.

## The wmhb.co.nz address

- Bought on Cloudflare (renews yearly: keep auto-renew on, or the link stops working).
- Cloudflare DNS has four A records for `wmhb.co.nz` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a `www` CNAME to `whatmyhusbandbuilds.github.io`, all set to **DNS only** (grey cloud). Don't turn the orange cloud on.
- `docs/CNAME` tells GitHub Pages to serve the page at wmhb.co.nz. Don't delete it.

## Good to know

- Each letter is saved on the person's phone as they type, so a reload or a dropped connection loses nothing. It is cleared once the enquiry is sent.
- If sending fails, people can try again or tap "Copy & send as a DM", which copies their letter and opens a DM to @whatmyhusbandbuilds.
- People give their WhatsApp number, or tap "No WhatsApp", and their email (since 25 Dec 2026). To ask for a phone number instead, set `REPLY_BY` at the top of `docs/app.js` to `'phone'` and `ASK_WHATSAPP` to `false`. An email with a common slip (gmial.com, .con) gets a one-tap fix. A letter saved on someone's phone the other way comes back asking for this one, with the rest kept.
- The page promises "we'll be in contact soon", with no number of hours or days.
- No analytics or trackers.
