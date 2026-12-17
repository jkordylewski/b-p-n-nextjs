# bits + pixels (Next.js)

**bits + pixels** is a site I started in 2020 to collect my creative-coding experiments and
write about generative and digital work by other artists and toolmakers.

This repo is the Next.js version, built alongside a Gatsby version
([b-n-p-gatsby](https://github.com/jkordylewski/b-n-p-gatsby)) to compare the two frameworks
for a small content-driven site. Here the Markdown handling is done by hand rather than
through a plugin system.

> **Status:** prototype. Routing, the Markdown blog and the static export to Netlify work,
> but the project entries and most blog post bodies are still placeholder text.

## What's here

- **Blog:** Markdown posts with front matter in `_posts/`. They're loaded with
  `raw-loader`, parsed with `gray-matter`, rendered with `marked`, and given a page each at
  `pages/posts/[slug].js`.
- **Places, tools and links:** JSON data in `data/`, read by the blog page. The projects
  data, carried over from the Gatsby version, isn't shown on any page yet.
- **Site settings:** the title and description are kept in `config.yml`.
- **Layout:** a shared header and footer styled with CSS Modules.

## How it's built

- [Next.js](https://nextjs.org/) 10 and React 17, using the pages router
- Fully static: `next build` followed by `next export`
- Deployed to [Netlify](https://www.netlify.com/); the build settings are in `netlify.toml`

```
_posts/       Markdown blog posts
components/   Header, Footer, CSS Modules
data/         projects.json, tools.json, links.json, places.json
pages/        index, blog, posts/[slug]
public/       images and static assets
```

## Running it locally

This project dates from 2020 and uses Next.js 10, so it needs an older Node version
(Node 14 is the safest choice).

```bash
npm install
npm run dev                         # http://localhost:3000
npm run build && npm run export     # static site in out/
```
