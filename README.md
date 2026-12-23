# oeyo.net

Personal site — travel guides, projects, and a bit about me.

Live at [www.oeyo.net](https://www.oeyo.net)

## Structure

```
index.html          Homepage
about.html          About page
travel/
  index.html        Travel hub
  pacifica.html     Pacifica guide
  san-francisco.html  San Francisco guide
  norway.html       Norway guide
notes.html          Notes
study.html          Study guide (unlisted, noindex)
404.html            Not-found page
css/
  style.css         All styles
images/             Hero photos (see images/README.md)
  share/            1200x630 link-preview cards (og:image), one per public page
robots.txt          Points crawlers at the sitemap
sitemap.xml         Indexable pages; add new pages here
```

## Development

Static HTML/CSS — no build step.

```bash
npx serve .
```

Then open `http://localhost:3000`.

## Deployment

Deployed via [Netlify](https://netlify.com) on every push to `main`. Custom domain configured in Netlify's domain settings.
