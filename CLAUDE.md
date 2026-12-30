# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A GitHub profile README. `README.md` is the only deliverable, and `assets/` holds the status pill SVGs it references. There is no code, build, lint, test or CI, so there are no commands to run. Check a change by viewing the rendered page in both light and dark theme.

## Account and URLs

- `Kigrok/Kigrok` and `venvk/venvk` are the same repository: the account is now `venvk`, and GitHub redirects the old name. The `origin` remote still uses `Kigrok`.
- Pill images load from `https://raw.githubusercontent.com/venvk/venvk/main/assets/`. A new SVG shows up in the README only once it is on `main`.
- Use `venvk` in new project links. Nexul's links still use `Kigrok` and rely on the redirect.

## README format

Each project is one `####` heading followed by a line of badges:

- Heading: name (linked if there is a site or repo to link to), optional status pill, `—`, short description in title case.
- Badges: shields.io with `style=flat-square`, plus `&logo=<name>&logoColor=white` when a logo exists. Order is language, main stack, then links such as release, downloads and license.

## Status pills

A pill is an inline `<picture>`: a dark `<source media="(prefers-color-scheme: dark)">`, then a light `<img>` with `alt`, `height="20"` and `align="absmiddle"`. Copy one from an existing heading.

Every pill needs a `-dark.svg` and a `-light.svg`. There are two styles:

- Sold and Fail: 46x20, red, filled.
- Archive: 62x20, amber, outline only.

The SVG width is hardcoded, so a new label needs its own width.

## Commits

`.DS_Store` is tracked and usually shows as modified. Leave it out of commits unless asked.
