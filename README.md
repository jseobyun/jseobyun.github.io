# jseobyun.github.io

Personal homepage of Jongseob Yun — built with [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod), deployed to GitHub Pages by GitHub Actions.

## Structure

| Path | What |
|---|---|
| `content/about.md` | About (profile, education, publications, career) |
| `content/projects/` | Project / professional posts |
| `content/life/` | Daily life (cooking, etc.) |
| `content/essays/` | Essays |
| `static/images/`, `static/docs/` | Images and files, served at `/images/...`, `/docs/...` |
| `assets/css/extended/custom.css` | Custom styles on top of PaperMod |

## Writing a post

```bash
hugo new content life/my-recipe.md   # then edit; set draft: false to publish
```

## Local preview

```bash
git submodule update --init   # first time only (PaperMod theme)
hugo server -D                # http://localhost:1313
```

Pushing to `main` builds and deploys the site (`.github/workflows/hugo.yml`).
