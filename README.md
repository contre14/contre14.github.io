# Alexander Contreras — Portfolio website

Static multi-page site. No build step, no dependencies. Aimed at systems, test, mechanical
design, and manufacturing engineering roles. Each featured project has its own case study page
(Problem, My Work, Result) with the figures beside the claims and the full PDFs and code linked.

**Live:** https://contre14.github.io · **Deploy:** GitHub Pages (`main` / root, already set up)

👉 **To edit the site from your desktop or laptop, see [HOW-TO-EDIT.md](HOW-TO-EDIT.md).**

## Pages
```
index.html                  Home — hero, featured work, "Where I fit", education, contact
experience.html             Work index — Projects, Research, Publications (short summaries)
detonation-chamber-rail.html  Case study — M.S. project, detonation chamber rail and support system
lunar-rover.html            Case study — lunar rover power system and team leadership
nsf-wetting-research.html   Case study — NSF droplet-impact testing and MATLAB pipeline
shock-modeling.html         Case study — two-temperature shock model
about.html                  Bio, skills, education, awards, leadership
contact.html                Email, phone, LinkedIn, résumé
awards.html, research.html, projects.html, publications.html   Redirects (keep, old links use them)
css/style.css               Styling — recolor everything via the :root variables at the top
assets/img/                 Figures shown on the pages
assets/files/               Source PDFs, résumé, and Python code (do not rename, they are linked externally)
```

## Preview
Double-click `index.html` — opens in your browser, no setup.

## Edit content
Text lives directly in each `.html` file. To add a project/research item, copy an existing
`<div class="case-item">` block on a case study page. To recolor, edit the `:root` variables at the top of `css/style.css`.
