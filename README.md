# A Photo Collection Album

A plain HTML and CSS gallery featuring twelve photographs. This project also serves as a baseline for learning how to measure page performance before and after optimizations.

## Live project

https://abhishek62010.github.io/photo-collection-album/

## Run locally

From this folder, start a local web server:

```bash
python -m http.server 8770
```

Then open http://localhost:8770 in your browser.

## Project files

- `index.html` — gallery page
- `style.css` — page and gallery styles
- `images/` — twelve gallery photographs

## Performance baseline

The page initially loads all twelve original images and does not declare image dimensions or defer off-screen images. This provides a baseline for comparing measurements before and after optimizations.
