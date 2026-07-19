# Donghyun Choi Academic Website

A responsive, single-file academic profile designed for GitHub Pages.

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `.nojekyll` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.

## Update research, publications, and co-authors

Open `index.html` and locate the `SITE_DATA` object near the bottom of the file.

- `researchPrograms`: research agenda cards
- `projects`: current and recent research streams
- `publications`: publication metadata and author lists
- `methods`: research-method tags

The co-author section is generated automatically from each publication's `authors` array. Use `Donghyun Choi` exactly to keep the profile author's name highlighted and excluded from the collaborator list.

## Local preview

Open `index.html` directly in a browser, or run a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
