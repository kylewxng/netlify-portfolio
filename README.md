# Kyle Wong — Personal Portfolio

Source for my portfolio site, built with [Quarto](https://quarto.org) and hosted on Netlify.

**Live site:** https://kylewong.netlify.app

## Run it locally

1. Install Quarto: https://quarto.org/docs/get-started/
2. Clone and preview:
   ```bash
   git clone https://github.com/kylewxng/portfolio.git
   cd portfolio
   quarto preview
   ```
3. Build the static site (outputs to `_site/`):
   ```bash
   quarto render
   ```

## Deploy

`_site/` is committed, and `netlify.toml` tells Netlify to publish it with no build step. After editing, run `quarto render`, commit, and push; Netlify redeploys automatically.

## Structure

| File | Purpose |
|---|---|
| `_quarto.yml` | Site config and navbar |
| `index.qmd` | Home page |
| `about.qmd` | Education, experience, contact |
| `projects.qmd` | Project cards |
| `resume.qmd` | Embedded resume PDF |
| `styles.scss` | Theme (UCLA blue accent) |
| `images/profile.jpg` | Headshot |
| `files/Kyle_Wong_Resume.pdf` | Resume |
