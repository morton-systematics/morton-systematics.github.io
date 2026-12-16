<!-- Built by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew Hipp, 2026-12-14. -->
# Systematics Lab & Herbarium website

**Live site:** https://morton-systematics.github.io

This is the guide for lab members who help keep the website up to date. The whole site is plain text files written in [Markdown](https://www.markdownguide.org/basic-syntax/). Change a file, commit it to the `main` branch, and the website updates itself in about a minute. No WordPress, no database, no logins beyond GitHub.

For installing Ruby to preview the site on your own computer, and for the GitHub publishing setup, see **[INSTALL.md](INSTALL.md)**.

_Note: Site text was written by humans, mainly Andrew Hipp (ahipp@mortonarb.org), but ported from an older wordpress site by Claude (Claude Code, claude-opus-5-5) in an interactive session with Andrew, 2026-12-14. This README is currently entirely by Claude. Site updates after initial migration are also human-written._

---

## Two ways to make a change

### A. Quick edits on github.com (no installation)

Best for fixing a typo, adding a publication, or updating your own entry.

1. Open the file on GitHub (for example `people.md`) and click the **pencil icon** (Edit).
2. Make your change. Use the **Preview** tab to check formatting.
3. Click **Commit changes**. Write a short description of what you changed.
   - If you can commit to `main`, choose that, and the site rebuilds right away.
   - Otherwise choose **Create a new branch and start a pull request**. Andrew (or another maintainer) will review and merge it.
4. To upload a photo or PDF, go to the right folder (for example `assets/img/people/`) and click **Add file → Upload files**.

### B. Larger edits on your computer (with preview)

Best for new pages, several photos, or layout changes.

1. Clone the repository with GitHub Desktop or `git clone`.
2. Set up Ruby once, following [INSTALL.md](INSTALL.md).
3. Run `bundle exec jekyll serve --livereload` and open http://localhost:4000 to see your changes as you save.
4. Commit and push (or open a pull request) when it looks right.

### After either one

Check the **Actions** tab on GitHub. A green check means the site is live with your change. A red X means the build failed: click it to read the error. It's usually a typo in the front matter (the block between `---` lines at the top of a file). Fix the file and commit again; the previous version of the site stays up until a build succeeds.

---

## Where things live

| Page or item | File to edit |
|---|---|
| Home page (welcome, mission, vision) | `index.md` |
| Research overview | `research.md` |
| Research project pages | `research/*.md` |
| People | `people.md`, photos in `assets/img/people/` |
| Publications | `publications.md` |
| Herbarium | `herbarium.md`, PDFs in `assets/docs/` |
| Data & code | `data-and-code.md`, R files in `assets/code/` |
| News posts | `_posts/` (one file per post) |
| Top menu | `_data/navigation.yml` |
| Site title, tagline, banner image, footer | `_config.yml` |
| Colors and fonts | `assets/css/style.css` |
| Page frame (header, menu, footer) | `_layouts/default.html` |

You should rarely need to touch the last three rows. Please check with Andrew before changing them.

---

## Common tasks

### Post a news item

Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, for example `2025-03-04-new-carex-paper.md`:

```
---
title: "New paper on Carex biogeography"
---

One or two paragraphs about the news. Link to the paper: https://doi.org/...

![Optional photo](/assets/img/news/photo.jpg)
```

- The date comes from the file name.
- Put the title in quotes, which is required if it contains a colon.
- It appears on the News page automatically, and the five newest show on the home page.
- Put photos for news in `assets/img/news/`.

### Add a publication

Open `publications.md` and add a line at the top of the right year (create a `## 2025` heading if needed):

```
1. **Hipp AL**, Smith J, **Hahn M**. 2025. Title of the paper. *Journal Name* 12: 345–367. https://doi.org/...
```

- Start every entry with `1.` (Markdown numbers them automatically).
- **Bold** past and present lab members with `**double asterisks**`, and italicize journals and Latin names with `*single asterisks*`.
- Bold and italic markers must touch the words: `**Hipp AL**,`, not `**Hipp AL, **`.

### Join the lab (add yourself to People)

1. Upload a photo to `assets/img/people/`. Square, about 300 × 300 px, named `lastname.jpg`.
2. In `people.md`, copy an existing block under the right heading (Staff, Students, Research associates) and edit it:

```
<div class="person" markdown="1">
![Your Name](/assets/img/people/lastname.jpg)
<div markdown="1">
### Your Name
Your title, institution

One or two sentences about your research.

[Email](mailto:you@mortonarb.org) · [Google Scholar](https://scholar.google.com/...)
</div>
</div>
```

Keep the blank lines and the `markdown="1"` parts; they're what make the photo sit beside the text. Leave out the image line if you don't have a photo.

### Leave the lab (move to Alumni)

Delete your `<div class="person">` block and add a one-line entry to the right list under **Alumni** in `people.md`, following the format of the entries already there:

```
1. Your Name (Role, 2022–2025). Project or topic.
```

You can delete your photo from `assets/img/people/` too.

### Add a research project page

1. Create `research/short-name.md`:

   ```
   ---
   title: Project title
   permalink: /research/short-name/
   ---

   Text about the project.

   [← Research](/research/)
   ```

2. The page is added to the **Projects** list on the Research page automatically. To set its position, add a line such as `order: 4` to the front matter; projects without one are listed last, alphabetically by title.

### Add a page to the top menu

Create the page (as above, with its own `permalink`), then add two lines to `_data/navigation.yml` in the position you want:

```
- title: Teaching
  url: /teaching/
```

### Add images

```
![Short description of the image](/assets/img/folder/file.jpg)
```

- **Float right** beside text: add `{: .right}` right after the image, then put `<div class="clear"></div>` where the text beside it should end.
- **Caption:**

  ```
  <figure>
    <img src="/assets/img/file.jpg" alt="Description">
    <figcaption>Caption text.</figcaption>
  </figure>
  ```

- **Photo grid:** put images between `<div class="gallery" markdown="1">` and `</div>`, one per line.

### Share a PDF or dataset

Put the file in `assets/docs/` (or `assets/code/` for scripts) and link to it: `[Link text](/assets/docs/file.pdf)`.

### Flag something that needs updating

`<p class="note">This list needs 2025 updates.</p>` shows a yellow box on the page. Delete it once it's done.

---

## House rules

- **Keep files small.** Resize photos to at most about 1600 px wide (under 1 MB) before uploading. Don't upload files over about 20 MB; link to them elsewhere (Google Drive, Zenodo, Dryad, the publisher) instead. Every file stays in the repository's history forever, even after deletion.
- **Ask before posting photos of people,** and don't post personal phone numbers or home addresses.
- **Don't upload publisher PDFs** of papers unless the journal allows it; link to the DOI.
- **Write short commit messages** that say what changed: "Add 2025 Carex paper", "Update Lindsey's bio".
- **One topic per commit or pull request** makes it easier to review and undo.
- **Check the live site** after your change goes up.
- **Not sure? Ask Andrew,** or open a pull request instead of committing to `main`.

## Undoing a mistake

Every change is saved in the history. On GitHub, open the file and click **History** to see earlier versions. To roll back, copy the old text back in and commit. A maintainer can also revert a whole commit.

## How it works (for the curious)

- [Jekyll](https://jekyllrb.com/) turns the Markdown files into HTML using the layout in `_layouts/default.html`.
- `.github/workflows/pages.yml` runs Jekyll on GitHub's servers on every push to `main` and publishes the result to GitHub Pages.
- The design is modeled on the *Twenty Eleven* theme of the lab's previous WordPress site.
- Content was migrated from the WordPress site (2020–2024) and the earlier static lab site in December 2026.
