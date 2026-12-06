# jseobyun.github.io

Personal homepage of Jongseob Yun — built with [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod), deployed to GitHub Pages by GitHub Actions.

## Structure

| Path | What |
|---|---|
| `content/_index.md` | Home (profile, education, experience) |
| `content/projects/` | Project / professional posts |
| `content/snapshots/` | Daily life (cooking, etc.) |
| `content/essays/` | Essays |
| `content/books/` | Book notes |
| `static/images/`, `static/docs/` | Images and files, served at `/images/...`, `/docs/...` |
| `assets/css/extended/custom.css` | Custom styles on top of PaperMod |

## Languages

Korean is the default (`/`), English lives under `/en/`. Each page has a Korean file and an English translation next to it: `post.md` (ko) + `post.en.md` (en). The KO | EN toggle in the header jumps between them.

## Writing a post

```bash
hugo new content snapshots/my-recipe.md   # then edit; set draft: false to publish
```

## Local preview

```bash
git submodule update --init   # first time only (PaperMod theme)
hugo server -D                # http://localhost:1313
```

Pushing to `main` builds and deploys the site (`.github/workflows/hugo.yml`).
