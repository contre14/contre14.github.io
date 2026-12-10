# How to work on this site (from any computer)

This repo **is** the website. Everything the live site needs is here. GitHub is the single
source of truth, so you can work from your desktop, your laptop, or both.

Live site: https://contre14.github.io
Repo: https://github.com/contre14/contre14.github.io

---

## First time on a new computer

1. Install [Git](https://git-scm.com/downloads) if you don't have it.
2. Clone the repo:
   ```bash
   git clone https://github.com/contre14/contre14.github.io.git
   cd contre14.github.io
   ```

That's it — you now have the whole site.

## Every time you sit down to work

**Pull first** (grabs any changes made from your other computer):
```bash
git pull
```

**Preview** — just double-click `index.html`. It opens in your browser, no server needed.

**Make changes** — edit any `.html` file or `css/style.css` in any text editor
(VS Code is great and free).

**Publish** when you're happy:
```bash
git add -A
git commit -m "short description of what you changed"
git push
```
GitHub Pages rebuilds automatically — the live site updates in about a minute.
If it looks unchanged, hard-refresh your browser: **Ctrl+Shift+R**.

> Golden rule: **`git pull` before you start, `git push` when you finish.** That keeps your
> laptop and desktop in sync and avoids conflicts.

---

## Where things live

```
index.html                  Home — hero, four featured case studies, education, contact
experience.html             Work index — Case studies, Other work, Publications
detonation-chamber-rail.html  Case study — M.S. project (rail system)
lunar-rover.html            Case study — lunar rover
nsf-wetting-research.html   Case study — NSF research
shock-modeling.html         Case study — shock model
about.html                  Bio, skills, education, awards, leadership
contact.html                Email, phone, LinkedIn
css/style.css               All styling — colors are the variables at the very top
assets/img/                 The figures shown on the pages (SolidWorks renders, plots)
assets/files/               Source PDFs, résumé, and Python code
```

Every page repeats the same header and footer. If you change the navigation, change it on each page.

## Common edits

- **Change wording:** open the `.html` file, find the text, edit it. Text sits right in the page.
- **Change a color:** edit the `--accent` (and friends) variables at the top of `css/style.css`
  — recolors the whole site at once.
- **Add a project/research item:** copy an existing `<div class="case-item"> … </div>` block on a case study page (or a `work-card` on the home page) and
  edit its text, image (`assets/img/...`), and links.
- **Swap a figure:** drop the new image in `assets/img/` and point the `<img src="...">` at it.

## If something breaks

Every change is saved in git history, so nothing is ever truly lost. To undo the last
commit that you haven't pushed yet:
```bash
git reset --soft HEAD~1
```
Or ask Claude Code (in this project folder) to help — it can see the full history.

## Adding a figure to a case study page

The figures on `detonation-chamber-rail.html` were taken from the M.S. report (CAD views, drawings, the simulation plots, one lab photo). To add another figure to any case study: save the image in `assets/img/`, then paste this where it should appear

```html
<figure class="case-fig">
  <a href="assets/img/FILE.jpg" target="_blank" rel="noopener"><img src="assets/img/FILE.jpg" width="W" height="H" loading="lazy" alt="What the image shows"></a>
  <figcaption>Caption, with the report figure number.</figcaption>
</figure>
```

Use the report's own CAD, drawing, and simulation figures. Leave out the figures the report labels as AI-generated illustrations.

## Case study opening, detail tables, and link preview

- **Opening:** each case study starts with a short title, the role line, a one-paragraph summary, one `<p class="outcome">` box, a one-line `case-meta`, one lead figure, and the Problem / My Work / Result / Sources jump row. Keep it that short so the work starts within the first two phone screens.
- **Technical details:** secondary tables sit inside `<details class="more-detail">`. The text in `<summary>` is the label the reader clicks. Add `open` to the `<details>` tag to show one by default.
- **Project cards:** the same four cards appear on `index.html` and `experience.html`. Change both when a title or thumbnail changes.
- **Rover decks:** the PDFs in `assets/files/lunar-rover-*.pdf` are the team's original decks. Do not edit them; describe your role on the page instead.
- **Email:** the address appears in the contact section of `index.html`, on `contact.html`, and in the footer and closing line of each page. Search all `.html` files for `mailto:` when it changes.
- **Link preview:** `assets/img/og-card.jpg` (1200 × 630) is the image LinkedIn and messaging apps show for the site, and `assets/favicon.svg` is the browser tab icon. Replace the files and keep the names.
