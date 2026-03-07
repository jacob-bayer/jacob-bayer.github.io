# jacob-bayer.github.io

Personal site — [jacobbayer.github.io](https://jacob-bayer.github.io)

Built with [htmx](https://htmx.org) + [Tailwind CSS](https://tailwindcss.com). No build step.

## Structure

```
index.html        ← main shell (nav, layout)
fragments/        ← htmx partial pages
  home.html
  projects.html
  setup.html
  sqlrepl.html
  vimdatatable.html
```

## Local dev

Just open `index.html` in a browser. Or:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
