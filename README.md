# toys

Small single-page tools and toys, one self-contained HTML file each.

**Live:** https://to.yexe.dev

## Adding a toy

1. Drop a self-contained `name.html` in the repo root.
2. Give it a `<title>` and a `<meta name="description" content="…">`.
3. Commit and push.

The index page finds every `.html` file in the root automatically (through the GitHub API) and uses each file's title and description, so `index.html` never needs editing.

Hosted on GitHub Pages; `CNAME` sets the custom domain.
