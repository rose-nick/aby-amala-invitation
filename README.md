# Aby & Amala — Wedding Invitation

A one-page, scrollable wedding invitation:
envelope opening → names + photo slideshow → Bible verse → countdown → both families → events roadmap → RSVP → compliments.

Everything you need to change is in the **`CONFIG`** block near the top of `index.html`. You don't need to touch the rest.

```
index.html      ← the whole website
images/         ← your photos (photo1.jpg … photo5.jpg)
music.mp3       ← add your own background song (optional)
```

---

## 1. Add your details

Open `index.html` and edit the `CONFIG` block:

| Setting | What to put |
|---|---|
| `weddingDate` | `"2027-01-16T10:30:00+05:30"` — drives the countdown and "Add to calendar" |
| `brideFamily` / `groomFamily` | parents' names, house name, place |
| `events` | church and reception: name, date, time, address, Google Maps link |
| `rsvpBy` | the last date for RSVPs |
| `compliments` | names shown under "With best compliments from" |
| `verse`, `blessing`, `letterLine` | the wording |

**Google Maps link:** open the place in Google Maps → Share → Copy link → paste into `map`.

## 2. Photos and music

- **Photos:** put your photos in the `images` folder. Either name them `photo1.jpg`, `photo2.jpg` … or change the `photos` list. Use any number of photos. Portrait photos look best. Keep each photo under ~500 KB so the page loads fast on mobile data (squoosh.app can shrink them).
- **Music:** add an mp3 named `music.mp3` next to `index.html`. Keep it under ~5 MB. The music starts when the guest taps the seal; phones don't allow sound before a tap. A round button in the corner lets guests pause it. With no music file, the button stays hidden.

## 3. Connect the RSVP to a Google Form (about 5 minutes)

Responses land in your Google Form and can go to a Google Sheet, where you can total the guest count.

1. Go to forms.google.com → create a blank form called "Aby & Amala RSVP".
2. Add these questions, in any order:
   - **Name** — Short answer
   - **Attending** — Multiple choice with exactly two options: `Yes` and `No`
   - **Number of guests** — Short answer
   Don't mark any question as *Required*; the website does its own checking.
3. Click ⋮ (top right) → **Get pre-filled link**. Fill in dummy answers: Name `NAME`, Attending `Yes`, Number of guests `4`. Click **Get link** → **Copy link**.
4. Paste that link anywhere. It looks like this:
   `https://docs.google.com/forms/d/e/1FAIpQLSc...XYZ/viewform?usp=pp_url&entry.123456789=NAME&entry.987654321=Yes&...`
   - The long part between `/d/e/` and `/viewform` is your **formId**.
   - Each `entry.NNNNNNNNN` is a question's id. Match each one to its dummy answer.
5. Put them into `CONFIG.googleForm`:
   ```js
   googleForm: {
     formId: "1FAIpQLSc...XYZ",
     name:      "entry.123456789",
     attending: "entry.987654321",
     guests:    "entry.222222222"
   }
   ```
6. In the form, open **Responses** → **Link to Sheets** to get a spreadsheet. To count guests, put this formula in any empty cell (change the column letters to match your sheet):
   `=SUMIF(C:C,"Yes",D:D)`
7. Test it: open your website, send an RSVP, and check that it appears in Responses.

Notes:
- The form must accept responses from anyone. Under Settings → Responses, turn **off** "Restrict to users in your organisation" and "Collect email addresses / require sign-in".
- If a guest taps "Change my response", their new answer is added as a new row. In the sheet, keep the latest row for each name.

## 4. Put it online with GitHub Pages (free)

1. Create a GitHub account at github.com if you don't have one.
2. Click **New repository** → name it e.g. `aby-amala-wedding` → set it to **Public** → Create.
3. Click **uploading an existing file** and drag in `index.html`, the `images` folder and `music.mp3` → **Commit changes**.
4. Go to **Settings → Pages** → under "Branch" choose `main` and `/ (root)` → **Save**.
5. Wait 1–2 minutes. Your invitation will be live at:
   `https://YOUR-USERNAME.github.io/aby-amala-wedding/`

To change anything later, edit `index.html` on GitHub (pencil icon) → Commit. The site updates in about a minute.

**Sharing:** send the link on WhatsApp. To get a photo in the WhatsApp preview, change the `og:image` line at the top of `index.html` to the full address, e.g. `https://YOUR-USERNAME.github.io/aby-amala-wedding/images/photo1.jpg`. For printed cards, make a QR code that points to the link.
