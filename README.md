# OpenV2 documentation (Mintlify)

Public user documentation for [OpenV2](https://openv2.dev), built with [Mintlify](https://mintlify.com/).

## Contents

- `docs.json` — site configuration and navigation
- `*.mdx` — documentation pages

## Publish

1. Create a new repository on GitHub and push this folder:

   ```bash
   git remote add origin https://github.com/YOUR_ORG/openv2-docs.git
   git push -u origin main
   ```

2. In the Mintlify dashboard, import the GitHub repo and point the docs root to the repository root (where `docs.json` lives).

## Local preview (optional)

If you use the Mintlify CLI:

```bash
npx mintlify dev
```

Run from this directory.

## Source

This tree may be kept in sync with the `docs/` folder in the main OpenV2 application repository.
