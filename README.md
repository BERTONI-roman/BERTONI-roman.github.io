# Roman Bertoni — personal research website

Built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll, MIT licence) and hosted for free on GitHub Pages.

## Put it online (about 10 minutes)

1. Create a GitHub account if you don't have one. Then create a **new public repository** named
   `YOUR-USERNAME.github.io`, where `YOUR-USERNAME` is your GitHub username.
2. Upload the contents of this folder to that repository, either by drag and drop on github.com ("Add file → Upload
   files") or with git:
   ```bash
   git init && git add . && git commit -m "First version"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```
3. In `_config.yml`, replace `YOUR-GITHUB-USERNAME` in the `url:` line with your username.
4. In the repository, go to **Settings → Actions → General → Workflow permissions**, choose **Read and write
   permissions**, and save.
5. Wait for the "Deploy site" action to finish (Actions tab, about 3–5 minutes). Then go to **Settings → Pages**, set
   **Source: Deploy from a branch**, set **Branch: `gh-pages` / root**, and save.
6. Your site will be live at `https://YOUR-USERNAME.github.io`.

From then on, every change you push rebuilds the site automatically.

## Where to edit what

| What                                   | File                                                       |
| -------------------------------------- | ---------------------------------------------------------- |
| Biography, address, home page          | `_pages/about.md`                                          |
| Photo                                  | `assets/img/prof_pic.jpg` (replace the file, keep the name) |
| Publications                           | `_bibliography/papers.bib`                                 |
| Papers shown on the home page          | add `selected = {true}` to the entry in `papers.bib`       |
| Research topics                        | `_projects/*.md`                                           |
| News                                   | `_news/*.md` (one file per item)                           |
| Email, Google Scholar, HAL, ORCID links | `_data/socials.yml`                                        |
| Legal notice (required in France)      | `_pages/mentions-legales.md`                               |
| Site name, colours, features           | `_config.yml`                                              |

### Adding a new paper

Export the BibTeX from HAL, arXiv, the journal or Google Scholar and paste it into `_bibliography/papers.bib`. You can
add these optional fields:

- `abbr = {PRL}` shows a journal badge.
- `pdf = {myfile.pdf}` links a PDF placed in `assets/pdf/`.
- `hal = {hal-01234567}` links the HAL deposit.
- `arxiv = {2401.01234}` links the arXiv preprint.
- `selected = {true}` shows the paper on the home page.

## Preview locally (optional)

With Docker installed: `docker compose up`, then open http://localhost:8080.
Full documentation: `docs/CUSTOMIZE.md` and `docs/AL-FOLIO-README.md`.
