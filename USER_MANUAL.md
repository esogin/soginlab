# Sogin Lab Website — User Manual

This manual explains how the Sogin Lab website works and how to update it.
**You do not need to install anything.** Every change in this manual can be made
in a web browser on github.com.

- **Live site:** <https://www.soginlab.com/>
- **Source files (this repository):** <https://github.com/esogin/soginlab>

---

## Contents

1. [How the site works](#1-how-the-site-works)
2. [Where everything lives](#2-where-everything-lives)
3. [The basic workflow: edit → commit → wait](#3-the-basic-workflow-edit--commit--wait)
4. [Uploading images and PDFs](#4-uploading-images-and-pdfs)
5. [Common tasks](#5-common-tasks)
   - [Add a new lab member](#51-add-a-new-lab-member)
   - [Edit or remove a lab member](#52-edit-or-remove-a-lab-member)
   - [Move someone to Lab Alumni](#53-move-someone-to-lab-alumni)
   - [Add a paper](#54-add-a-paper)
   - [Edit or remove a paper](#55-edit-or-remove-a-paper)
   - [Edit the Projects page](#56-edit-the-projects-page)
   - [Edit the home page text and photo gallery](#57-edit-the-home-page-text-and-photo-gallery)
   - [Edit the Code of Conduct](#58-edit-the-code-of-conduct)
   - [Edit the "Join Us" section](#59-edit-the-join-us-section)
   - [Change the menu](#510-change-the-menu)
   - [Change the email or GitHub link](#511-change-the-email-or-github-link)
   - [Change colors and fonts](#512-change-colors-and-fonts)
6. [Formatting cheat sheet (Markdown)](#6-formatting-cheat-sheet-markdown)
7. [Rules for the `.yml` data files](#7-rules-for-the-yml-data-files)
8. [Using a custom domain (e.g. soginlab.com)](#8-using-a-custom-domain-eg-soginlabcom)
9. [Previewing changes on your own computer (optional)](#9-previewing-changes-on-your-own-computer-optional)
10. [Giving lab members edit access](#10-giving-lab-members-edit-access)
11. [Troubleshooting](#11-troubleshooting)
12. [Notes on the move from Squarespace](#12-notes-on-the-move-from-squarespace)

---

## 1. How the site works

The site is hosted for free by **GitHub Pages**. GitHub uses a tool called
**Jekyll** to turn the plain-text files in this repository into web pages.

- Page text is written in **Markdown** (`.md`) or simple HTML (`.html`).
- Lists of things (team members, home-page photos, the menu) are kept in
  **data files** (`.yml`) in the `_data` folder, so you can add a person
  without touching any layout code.
- Every time you save ("commit") a change, GitHub rebuilds the site
  automatically. The update is live in **about 1–2 minutes**.

Because every change is a commit, **nothing is ever lost**: you can see the
full history of any file and restore an older version (see
[Troubleshooting](#11-troubleshooting)).

---

## 2. Where everything lives

```
soginlab/
├── _config.yml            Site title, web address, email & social links
├── _data/
│   ├── team.yml           ★ Lab members and alumni (Team page)
│   └── navigation.yml     The top menu
├── _papers/               ★ One file per paper (Papers page)
│   └── _TEMPLATE.md.txt   Copy this to add a paper
├── index.html             Home page
├── team.html              Team page layout + "Join Us" section
├── projects.md            ★ Projects page
├── code-of-conduct.md     ★ Code of Conduct page
├── papers.html            Papers grid (built automatically from _papers/)
├── assets/
│   ├── images/            All pictures, in sub-folders:
│   │   ├── team/            people photos
│   │   ├── papers/          paper thumbnails & figures
│   │   ├── gallery/       ★ home page photos (shown automatically)
│   │   └── projects/        Projects page photos
│   ├── files/             PDFs (CVs etc.)
│   └── css/style.css      Colors, fonts, layout
├── _layouts/, _includes/  Page templates (rarely need editing)
└── USER_MANUAL.md         This manual
```

★ = the files you will edit most often.

Page addresses match the old Squarespace site, e.g. `/team/`, `/papers/`,
`/papers/sg-sugars/`.

---

## 3. The basic workflow: edit → commit → wait

1. Sign in to github.com and open <https://github.com/esogin/soginlab>.
2. Click into the folder and then the file you want to change
   (e.g. `_data` → `team.yml`).
3. Click the **pencil icon** (✏️ "Edit this file") at the top right of the file.
4. Make your change.
5. Click the green **Commit changes…** button. Type a short note
   (e.g. "Add Jane Doe to team") and click **Commit changes** again.
6. Wait 1–2 minutes, then reload the live site.
   - To watch the build, click the **Actions** tab of the repository. A
     yellow dot means building, a green check ✅ means done, a red ✗ means
     something went wrong (see [Troubleshooting](#11-troubleshooting)).
   - If the page still looks old, do a hard refresh
     (**Cmd+Shift+R** on Mac, **Ctrl+Shift+R** on Windows).

> **Tip:** Press the `.` (period) key while viewing the repository on
> github.com to open a full editor in your browser (github.dev). It is handy
> when you want to change several files in one commit.

---

## 4. Uploading images and PDFs

1. In the repository, navigate into the right folder, e.g.
   `assets` → `images` → `team`.
2. Click **Add file → Upload files**, drag your file in, and click
   **Commit changes**.
3. Refer to the file in a page or data file by its path starting with
   `/assets/…`, for example `/assets/images/team/jane-doe.jpg`.

**Good habits for images**

- Use lowercase file names with dashes and no spaces:
  `jane-doe.jpg`, not `Jane Doe Photo (1).JPG`.
- File names are **case-sensitive** on the web: `Jane.jpg` and `jane.jpg` are
  different files.
- Resize photos to roughly **1500 pixels wide or smaller** before uploading
  (a phone photo straight off the camera can be 5 MB+ and makes the site slow).
  On a Mac: open in Preview → Tools → Adjust Size.
- Team photos and paper thumbnails are cropped to a **square** automatically,
  so keep the subject near the center.

---

## 5. Common tasks

### 5.1 Add a new lab member

1. Upload their photo to `assets/images/team/` (see [section 4](#4-uploading-images-and-pdfs)).
2. Open `_data/team.yml` and click the pencil icon.
3. Under `current:`, copy an existing entry and paste it where you want the
   person to appear (order in the file = order on the page). For example:

   ```yaml
     - name: Jane Doe
       role: Doctoral Student
       photo: /assets/images/team/jane-doe.jpg
       bio: |
         **Kelp Enthusiast.** Jane obtained her B.S. in Marine Biology at UC San Diego.

         Outside the lab, Jane enjoys surfing and baking.
       email: jdoe [at] ucr.edu
   ```

4. Commit.

Notes:

- `email` and `cv` are optional — just leave the line out.
- To add a CV, upload the PDF to `assets/files/` and add a line
  `cv: /assets/files/DOE_CV.pdf`.
- In `bio`, a blank line starts a new paragraph, and `**text**` makes it bold.
  Keep every bio line indented under `bio: |`.

### 5.2 Edit or remove a lab member

Open `_data/team.yml`, change the text, and commit. To remove someone,
delete their whole block (from `- name:` down to the line before the next
`- name:`).

### 5.3 Move someone to Lab Alumni

In `_data/team.yml`, cut their block from under `current:` and paste it under
`alumni:`. Change their `role` to something like
`Former Postdoc, now faculty at …`. You can shorten their `bio` to e.g.
`bio: Graduated Spring 2027`, or delete it.

### 5.4 Add a paper

1. (Optional) Upload a thumbnail image to `assets/images/papers/`
   (square looks best). Upload a larger figure too if you want one shown on
   the paper's page. If you skip the thumbnail, a default lab image is used.
2. Open the `_papers` folder and click **Add file → Create new file**.
3. Name the file with a short, lowercase name ending in `.md`, e.g.
   `smith-et-al-2027.md`. This becomes the web address:
   `/papers/smith-et-al-2027/`.
4. Paste in the following and fill it in (the same text is in
   `_papers/_TEMPLATE.md.txt`):

   ```markdown
   ---
   title: "Full title of the paper"
   short_title: "Smith et al. 2027 Journal"
   date: 2027-01-15
   authors: "First Author, Second Author, E. Maggie Sogin"
   citation: "Journal Name (2027)"
   link: "https://doi.org/10.xxxx/xxxxx"
   image: /assets/images/papers/smith-2027.jpg
   figure: /assets/images/papers/smith-2027-figure.jpg
   ---
   ### Abstract

   Paste the abstract here. Use *asterisks* for italic species names.
   ```

5. Commit.

What each field does:

| Field         | Required? | What it does |
|---------------|-----------|--------------|
| `title`       | yes | Big heading on the paper's page |
| `short_title` | yes | Label under the thumbnail on the Papers grid, and in Previous/Next links |
| `date`        | yes | Controls the order: **newest date is shown first**. Format `YYYY-MM-DD` |
| `authors`     | no  | Author list |
| `citation`    | no  | Journal / year line (shown in italics) |
| `link`        | no  | Adds a "Read the paper →" link |
| `image`       | no  | Thumbnail on the Papers grid |
| `figure`      | no  | Large image on the paper's own page |

Keep the `---` lines at the top and bottom of this block exactly as they are,
and keep values that contain a colon (`:`) inside "double quotes".

### 5.5 Edit or remove a paper

Open its file in `_papers/` and edit. To change where it sits in the grid,
change its `date`. To remove it, open the file, click the **…** menu at the top
right, and choose **Delete file**, then commit.

### 5.6 Edit the Projects page

Open `projects.md`. Each project is a block that looks like this:

```html
<div class="project" markdown="1">
<img src="{{ '/assets/images/projects/seagrass-rhizospheres.jpg' | relative_url }}" alt="Seagrass">
<div markdown="1">
## Project Title

Paragraph text in Markdown…

<p class="award">NSF Award Number: #1234567</p>
</div>
</div>
```

- To **edit** a project, change the text between the `## Title` line and the
  closing `</div>` lines.
- To **add** a project, copy an entire block (from `<div class="project"` to
  its two closing `</div>` lines), paste it, then change the image and text.
- To **change the photo**, upload a new one to `assets/images/projects/` and
  change the file name in the `<img src=…>` line. Keep the
  `{{ '…' | relative_url }}` wrapper — it makes the link work no matter
  where the site is hosted.
- Putting the `<img …>` line *after* the text block (as in "Our Approach")
  puts the photo on the right instead of the left.

### 5.7 Edit the home page text and photo gallery

**Add a photo to the home page gallery — just upload it.**

1. In the repository, open `assets` → `images` → `gallery`.
2. Click **Add file → Upload files**, drag in one or more photos, and click
   **Commit changes**.

That's it — every image in that folder appears in the gallery automatically.
No other file needs editing.

- **Order:** photos are shown in file-name order. They are currently named
  `01.jpg` … `11.jpg`, so name new ones `12.jpg`, `13.jpg`, … to add them at the
  end, or e.g. `00-boat.jpg` to put one first. (Names are sorted
  alphabetically, so `2.jpg` would come *after* `11.jpg` — use two digits.)
- **Remove a photo:** open it in the `gallery` folder, click the **…** menu →
  **Delete file**, and commit.
- **Formats:** `.jpg`, `.jpeg`, `.png`, `.gif` and `.webp`. iPhone `.HEIC`
  photos don't display in browsers — export them as JPEG first
  (on a Mac: open in Preview → File → Export → JPEG).
- **Size:** resize to about 1500–2000 px on the long side before uploading so
  the page stays fast (see [section 4](#4-uploading-images-and-pdfs)).
- Any shape works — tall, wide or square. Photos are never cropped; they are
  stacked in 3 columns (2 on tablets, 1 on phones) and fade in as you scroll.
- Photos are shown in black and white and turn to color when you hover over
  them. To keep them black and white on hover, delete the line marked
  `delete this line…` in `assets/css/style.css`; to show them in color all
  the time, also delete `filter: grayscale(100%);` on the line above it.
- The black background behind the gallery and the "All life exchanges…" text
  is set by `--dark: #111;` at the top of `assets/css/style.css`. That text
  block and its Research button are styled under `.mission` in the same file
  (`.mission h3` = text size, `.mission .button` = button size).

**Change the headline or mission text:** open `index.html` and edit the
sentences. Words wrapped in `<strong>…</strong>` appear bold. The text sizes
are set in `assets/css/style.css` under `/* ---------- Home ---------- */`
(`.hero h1` for the headline, `.mission h3` for the paragraph). Each uses
`clamp(smallest, scaling, largest)` — raise the last number (e.g. `4rem` →
`4.5rem`) to make the text bigger on large screens.

### 5.8 Edit the Code of Conduct

Open `code-of-conduct.md` and edit the text. It is ordinary Markdown
(see [section 6](#6-formatting-cheat-sheet-markdown)). Leave the
`<div …>` line at the top and `</div>` at the bottom in place.

### 5.9 Edit the "Join Us" section

The "Join Us @ UC Riverside" text (graduate, undergraduate and postdoc
information, plus the Google Form links) is at the bottom of `team.html`.
Edit the text between the `<p>` tags, or change a link by editing the
address inside `href="…"`.

### 5.10 Change the menu

Open `_data/navigation.yml`. Each item has a `title` and a `url`. An item with
`children:` becomes a drop-down menu (like "Lab", which holds "Code of Conduct").
To add a page to the menu, add another `- title: … / url: …` pair; the `url`
must match the page's `permalink`.

### 5.11 Change the email or GitHub link

Open `_config.yml` and edit `email` or `github_username`.
These are used in the header, footer, and the postdoc "Contact" button.

### 5.12 Change colors and fonts

Open `assets/css/style.css`. The block at the top controls the look:

```css
:root {
  --bg: #fafafa;     /* page background */
  --text: #000;      /* main text color */
  --muted: #555;     /* secondary grey text */
  --card: #fff;      /* team card background */
  --font: "Alegreya Sans", …;
}
```

Colors are hex codes (search "color picker" in any search engine to find one).
The font is loaded from Google Fonts in `_layouts/default.html`.

---

## 6. Formatting cheat sheet (Markdown)

| You type | You get |
|----------|---------|
| `**bold**` | **bold** |
| `*italic*` | *italic* (use for species names) |
| `[link text](https://example.com)` | a link |
| `## Heading` | a section heading (`###` is smaller) |
| `- item` | a bullet point |
| `1. item` | a numbered list |
| `> quote` | an indented quote |
| A blank line | a new paragraph |
| `![description](/assets/images/photo.jpg)` | an image* |

\* Inside pages, write image paths as
`{{ '/assets/images/photo.jpg' | relative_url }}` so they keep working if the
site moves to a custom domain. Example:
`![Lab photo]({{ '/assets/images/code-of-conduct.jpg' | relative_url }})`

---

## 7. Rules for the `.yml` data files

`team.yml`, `gallery.yml`, `navigation.yml` and `_config.yml` use a format
called YAML. It is easy to read but strict:

1. **Indentation matters.** Use spaces, never tabs. Line things up exactly
   like the entries around them.
2. Each new person/photo starts with `- ` (dash + space).
3. If a value contains a colon followed by a space (`: `), wrap it in
   double quotes: `role: "Postdoc: Metabolomics"`.
4. Multi-line text goes after `bio: |` with every line indented further than
   `bio:`.

If a YAML file has a mistake, the build fails (red ✗ in **Actions**) and the
live site simply keeps showing the previous version — nothing breaks for
visitors. Fix the file and commit again.

---

## 8. Using a custom domain (e.g. soginlab.com)

**This is already set up.** The site is served at **https://www.soginlab.com**.
`soginlab.com` (without www) and the old address
`https://esogin.github.io/soginlab/` both forward there automatically.
It was set up in December 2026 like this, for reference:

- **`_config.yml`:** `url: "https://www.soginlab.com"` and `baseurl: ""`
  (`baseurl` must stay empty while the site is at the root of a domain).
- **`CNAME` file** at the top of the repository contains `www.soginlab.com`.
  Don't delete it — it tells GitHub which domain the site belongs to.
- **GitHub → repository Settings → Pages:** Custom domain = `www.soginlab.com`,
  **Enforce HTTPS** ticked.
- **Domain registration and DNS:** soginlab.com is registered with
  **Squarespace Domains** (account.squarespace.com → Domains → soginlab.com →
  DNS). The Squarespace Defaults were deleted and these custom records added:

  | Type  | Name  | Data               |
  |-------|-------|--------------------|
  | A     | `@`   | `185.199.108.153`  |
  | A     | `@`   | `185.199.109.153`  |
  | A     | `@`   | `185.199.110.153`  |
  | A     | `@`   | `185.199.111.153`  |
  | CNAME | `www` | `esogin.github.io` |

**Keeping the domain:** the domain renews every year at Squarespace (next
renewal: August 2027). Make sure **auto-renew** is on under Domains — if the
domain lapses, the website goes offline. Cancelling the old Squarespace
*website* plan is fine; **never cancel the domain itself**.

**If you ever stop using the domain:** in **Settings → Pages**, remove the
custom domain, delete the `CNAME` file, and in `_config.yml` set
`url: "https://esogin.github.io"` and `baseurl: "/soginlab"`.

---

## 9. Previewing changes on your own computer (optional)

Not required — editing on github.com is enough. If you want to see changes
before they go live:

1. Install Ruby and Jekyll: <https://jekyllrb.com/docs/installation/>
2. Download the repository (green **Code** button → **Download ZIP**, or
   `git clone https://github.com/esogin/soginlab.git`).
3. In a terminal, inside the folder, run:

   ```bash
   jekyll serve
   ```

4. Open <http://localhost:4000/> in your browser. The preview
   refreshes when you save a file.

---

## 10. Giving lab members edit access

In the repository: **Settings → Collaborators → Add people**, then enter their
GitHub username. They can then follow this manual to update their own bio
and add papers. You can see who changed what in the commit history.

(Alternatively, the repository can be transferred to the `soginlab` GitHub
organization: **Settings → General → Danger Zone → Transfer**. The site stays
at www.soginlab.com, but you must change the DNS `www` CNAME record (section 8)
from `esogin.github.io` to `soginlab.github.io`, then re-enter the custom domain
under **Settings → Pages** of the transferred repository.)

---

## 11. Troubleshooting

**My change doesn't show up.**
Wait 2 minutes, then hard-refresh (Cmd+Shift+R / Ctrl+Shift+R). Check the
**Actions** tab — if the newest run is still yellow, it's still building.

**The Actions tab shows a red ✗.**
Click the failed run, then the failed step, to read the error. It usually
names the file and line. Most common causes:
- A YAML indentation mistake or an unquoted `: ` in `team.yml` (see [section 7](#7-rules-for-the-yml-data-files)).
- A missing `---` line at the top or bottom of a paper's front matter.

**An image is broken.**
Check the path spelling exactly, including capital letters and the file
extension (`.jpg` vs `.jpeg` vs `.png`). Paths start with `/assets/`.

**I want to undo a change.**
Open the file on GitHub → click **History** → find the earlier version →
click the **…** menu → **View file** → copy the old content back in and
commit. Or ask anyone comfortable with git to "revert" the commit.

**A paper isn't appearing.**
Make sure the file is inside `_papers/`, ends in `.md`, and has `title`,
`short_title` and `date` fields between two `---` lines.

---

## 12. Notes on the move from Squarespace

This site was copied from <https://www.soginlab.com/> in December 2026.
All page text, photos, papers and Sophie MacVittie's CV were brought over.
The Teaching page (Bio119) was later removed at the lab's request; it can be
restored from the repository history if needed. Differences from the Squarespace version:

- The empty shopping-cart icon was dropped (there is no store).
- The Twitter/X link and icon were removed at the lab's request.
- A few typos were corrected: "Principle" → "Principal" Investigator,
  "Gradaute" → "Graduate", "full fill" → "fulfill", "preforming" →
  "performing", "difference paces" → "different paces", "no longer then" →
  "no longer than", "teaming communities" → "teeming communities",
  "outlest" → "outlets", "your will seek" → "you will seek", "each of member" →
  "each member", "doing as post-doc" → "doing a post-doc".
- Paper pages now show a "Read the paper →" link where the original page had
  the article URL.
- Photo files were renamed to descriptive names (e.g.
  `assets/images/team/maggie-sogin.jpg`) and resized for faster loading.
