# GitHub Copilot Workspace Instructions

## Project overview

This workspace is a small static website built with plain HTML and CSS. It contains a few pages (`index.html`, `about.html`, `places.html`, `contact.html`) and a stylesheet (`style.css`). Images are stored in the `images/` folder.

## What to expect

- No build system, package manager, or framework is present.
- Changes should preserve simple HTML structure and relative asset paths.
- CSS is global, so style updates should be cautious to avoid unintended effects across pages.
- File names may include spaces (for example, `images/Contact us.jfif`). Keep references accurate.

## How to help effectively

- Suggest simple, practical HTML/CSS improvements that match the current static site structure.
- Fix broken links, image paths, or page markup issues first.
- Keep accessibility and responsiveness in mind for content improvements.
- Avoid proposing backend, JavaScript framework, or build-tool changes unless the user explicitly asks for them.

## Useful workspace conventions

- `index.html` is the home page.
- `style.css` contains the site's CSS.
- `images/` contains page media.
- There is no `scripts/` folder or JS build pipeline.

## Example prompts

- "Make the navigation responsive and highlight the active page."
- "Improve the accessibility of the contact page form."
- "Fix any broken image or link references in the site."
- "Add a mobile-friendly layout for the places page."

## Suggested next customizations

- Create an agent prompt for HTML/CSS cleanup and accessibility reviews.
- Create an instruction file for content updates and styling improvements.
