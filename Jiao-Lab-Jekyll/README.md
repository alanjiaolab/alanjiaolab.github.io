# Jiao Lab website — Jekyll edition

This is the source for https://alanjiaolab.github.io/. It retains the existing single-page design and uses Jekyll's built-in Liquid templates and YAML data files. No paid theme, custom plugin, analytics, or custom GitHub Actions workflow is required.

## Publish to the existing GitHub Pages repository

1. Download and unzip the Jekyll ZIP. Keep the existing `alanjiao.jpg` file in the root of your GitHub repository; it is not included in this ZIP.
2. Open https://github.com/alanjiaolab/alanjiaolab.github.io and choose **Add file → Upload files**. Drag the *contents* of the extracted folder, including the `_data`, `_includes`, `_layouts` and `assets` folders, into the upload area. Do not upload the ZIP itself or an enclosing folder. This replaces the existing `index.html` with the Jekyll entry point.
3. Verify that `_config.yml`, `index.html`, `_data/`, `_includes/`, `_layouts/`, `assets/` and `alanjiao.jpg` are all in the root of the repository. If a `.nojekyll` file exists, remove it. Do not delete the photo. Commit the changes together. GitHub retains the old HTML in the commit history.
4. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/ (root)**, and save if needed.
5. Check the **Actions** tab for the Pages build and deployment. Once it succeeds, open https://alanjiaolab.github.io/. A hard refresh may help if the old site is cached. If a build fails, open its log before making further changes.

## Edit the site

| File | What it controls |
| --- | --- |
| `_data/lab.yml` | Homepage headline, research keywords, contact details and recruitment |
| `_data/research.yml` | Research overview, directions and tags |
| `_data/members.yml` | Lab member profiles and photographs |
| `_data/publications.yml` | Papers, automatically sorted newest year first |
| `_data/navigation.yml` | Navigation labels and section anchors |
| `assets/css/main.css` | Colours, typography, spacing and responsive layout |
| `assets/images/logo.webp` | Lab logo |
| `_includes/` | Reusable sections and shared HTML templates |
| `_layouts/default.html` | Overall page structure |
| `_config.yml` | Jekyll site settings |

Edit a file using GitHub's pencil icon and commit. The site will rebuild automatically. YAML uses spaces, not tabs; preserve indentation. Long text can be written with `>-` (folded lines) or `|` (paragraph breaks). Markdown is supported in research descriptions and member biographies: `*italic*`, `**bold**`, and links. Keep the `open` setting in `_data/lab.yml` as `true` or `false` (without quotes).

### Add a member

Upload their photo, for example to `assets/images/jane-smith.jpg`. Append an entry to `_data/members.yml` (example only):

```yaml
- name: Jane Smith
  category: Graduate student
  role: PhD Student
  affiliation: University of Guelph
  photo: /assets/images/jane-smith.jpg
  initials: JS
  bio: Jane studies chromatin regulation and cell plasticity.
```

Optional `email` adds a contact link. Omit `photo` if unavailable; initials appear instead. Members are displayed in the order of the YAML list.

### Add a paper

Replace the `[]` line in `_data/publications.yml` with your first entry. For later papers, append more entries. Example only:

```yaml
- title: "Paper title"
  authors: "Author A, Author B, Author C"
  journal: "Journal Name"
  year: 2027
  url: "https://doi.org/10.xxxx/xxxxx"
```

The publications section updates automatically and sorts papers by year (newest first). Use numeric years, not quoted strings. The empty list is intentional: no publication details were provided.

## Notes

- The existing `alanjiao.jpg` is referenced at its current repository location. No duplicate or placeholder photograph is bundled.
- The existing appointment wording (January 2027) is preserved; edit the biography after the appointment starts if desired.
- No visitor analytics are installed. You can add a privacy-reviewed analytics snippet later in `_layouts/default.html`.
- Opening the source `index.html` directly on your computer does not preview the website: Jekyll must process it. GitHub Pages performs that build for you. The optional local preview requires Ruby and Jekyll; see https://jekyllrb.com/docs/.
