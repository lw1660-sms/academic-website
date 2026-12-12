# Sophie M Shermer — academic website

A lightweight academic website built with Hugo and deployed using GitHub Pages.

## Local preview

Install Hugo (extended), then run:

```sh
hugo server
```

## Deployment

The workflow in `.github/workflows/hugo.yml` builds the site on pushes to `main` and deploys it to GitHub Pages. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Before launch

- Add the approved portrait as `static/images/portrait.jpg` and replace the temporary initials block.
- Confirm the public biography, current role and institutional links.
- Add verified publication metadata and automated updates after checking source coverage and attribution.
- Configure DNS for the chosen existing domain only after testing the GitHub Pages site. Keep Wix live until then.
