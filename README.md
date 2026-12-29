# Personal Academic Website

A simple website hosted free on GitHub Pages. You don't need to code: every page is plain text, either **Markdown** (`.md`) or simple lists (`.yml`).

## Where everything lives

| To change...                           | Edit this file                                  |
|----------------------------------------|-------------------------------------------------|
| Name, title, email, Scholar/ORCID/LinkedIn links, menu | `_config.yml`                    |
| Home page bio                          | `index.md` (between the ✏️ markers)              |
| Headshot                               | `assets/img/` + `photo:` line at top of `index.md` |
| Research intro                         | `research.md`                                   |
| Research aims (text, image, media, support) | `_data/research.yml`                       |
| Publications                           | `_data/publications.yml`                        |
| Teaching intro + photo                 | `teaching.md`                                   |
| Courses                                | `_data/courses.yml`                             |
| Student testimonials                   | `_data/testimonials.yml`                        |
| Consulting projects                    | `_data/consulting.yml`                          |
| Clinical practice text and credentials | `clinical.md`                      |
| Nourish profile link                   | `links: nourish:` in `_config.yml`              |
| CV                                     | replace `assets/cv.pdf`, update date in `cv.md` |
| Colors / fonts                         | font: `font:` in `_config.yml` · colors: top of `assets/css/site.css` |

Every `.yml` file starts with a **copy-paste template** in its comments. To add an item, copy the template, delete the `#` signs, and fill it in.

## Editing on GitHub (no software needed)

1. Open the repository on github.com and click the file you want to change.
2. Click the ✏️ pencil icon, make your edits, then click **Commit changes**.
3. Wait about a minute and refresh the site.

To **upload a photo or a new CV**, open the folder (for example `assets/img`), then choose **Add file → Upload files**. If you keep the same filename (`cv.pdf`), nothing else needs to change. If you upload `headshot.jpg`, update the `photo:` line at the top of `index.md` to `/assets/img/headshot.jpg`.

### YAML tips (the `.yml` files)
- Indentation matters. Use **spaces, not tabs**, and line items up exactly like the examples.
- Put text in `"double quotes"` if it contains a colon `:`.
- If the site stops updating after an edit, the YAML is usually the cause. On GitHub, open the **Actions** tab to see which file and line has the error.

### Publications
List them in any order. The page sorts each group by `year` (newest first) and groups them like this:
- `type: peer-reviewed` with `first_author: true` → **First Author**
- `type: peer-reviewed` with `first_author: false` → **Co-Author**
- any other `type` (`report`, `chapter`, `preprint`, `commentary`, …) → **Other Publications**

Your name is bolded automatically wherever an author exactly matches one of the `citation_names` in `_config.yml` (East KK, Kinderknecht KL, Kinderknecht K). Papers from the same year appear in the order they're listed in the file. For co-first authorship, choose either group and add a `note:`.

## Publishing on GitHub Pages (one-time setup)

1. Create a GitHub account and a new **public** repository.
   - Name it `<your-username>.github.io` and the site will live at `https://<your-username>.github.io/`. **(Recommended.)**
   - Any other name (for example `website`) gives `https://<your-username>.github.io/website/`. In that case set `baseurl: "/website"` in `_config.yml`.
2. Upload these files to the repository. Either drag and drop them on github.com, or use git:
   ```bash
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After 1–2 minutes the site is live at the address shown on that page.

**Custom domain (optional):** buy a domain, enter it under Settings → Pages → *Custom domain*, and follow GitHub's DNS instructions.

## Previewing on your own computer (optional)

This needs Ruby installed.
```bash
bundle install
bundle exec jekyll serve
```
Then open http://localhost:4000. Pages reload when you save a change. If you edit `_config.yml`, restart the preview.
