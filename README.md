# Pipheroes — English

Deployment repository for the English-language Pipheroes website.

- **Website:** https://enn.pipheroes.com/
- **Language:** English
- **Locale:** `en`
- **Primary content source:** [pipheroes-blog](https://github.com/pipheroes/pipheroes-blog)

## Purpose

This repository is the deployment destination for the English site. Articles and pages are managed in the main `pipheroes-blog` repository, not edited manually here.

The deployment workflow in `pipheroes-blog` builds the website and publishes the contents of `dist/en/` to this repository's `gh-pages` branch.

## Deployment

1. Set GitHub Pages to **Deploy from a branch**.
2. Select the `gh-pages` branch and `/(root)` folder.
3. Keep the custom domain set to `enn.pipheroes.com`.
4. The deployed `CNAME` file must contain that domain.

Automatic deployment requires the `PIPHEROES_DEPLOY_TOKEN` Actions secret in the main repository, with Contents read/write access to this repository.

## Content management

Create and update English articles in the main repository:

- [Pipheroes Blog](https://github.com/pipheroes/pipheroes-blog)

Only content marked `published` is included in production builds. Draft content is excluded.

## Notes

- This repository is dedicated to the English website output.
- Do not use this repository to change DNS or the existing Blogger domains.
- DNS and GitHub Pages settings are managed separately from the build process.
