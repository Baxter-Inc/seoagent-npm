# Markdown twins

A **Markdown twin** is a plain-Markdown copy of an article at its URL plus `.md`
(`/blog/my-post` → `/blog/my-post.md`). AI assistants and coding agents read it
without menus, scripts or layout. The CLI writes the twins; you add **one host rule**
so search engines index the page, not the twin.

## Turn twins on (once)

Do this only when the owner said yes (the inbox action says so, or the owner asked).

1. Run `seoagent twins on`. It sets `md_twins: static` in `.seoagent/project.md`
   and writes a twin for every article whose source is a Markdown, MDX or HTML file.
   If the CLI says `twins` is an unknown command, it is too old: run
   `npm install -g @seoagent-official/seoagent@latest` (or use `npx -y @seoagent-official/seoagent@latest twins on`).
2. If it says some articles need the live page (TSX pages, CMS posts), run
   `seoagent twins refresh`. It reads each live page and writes its twin.
3. Add the host rule below that fits this site. Add it **once**, in the same commit.
4. Commit the twins, the rule and `llms.txt` (it gains a "Markdown versions" section).

After that, every `seoagent sync` keeps the twins current. Never edit a twin by hand:
the next sync rewrites it. Fix the article's source instead.

## The host rule

Pick the **first** row that fits. Use a canonical header where the host can set one.
Use `noindex` where it cannot. Never put both on one file.

| Host | Where | Rule |
| --- | --- | --- |
| Next.js (any host) | `next.config.*` → `headers()` | canonical `Link` header (snippet A) |
| Vercel, not Next.js | `vercel.json` → `headers` | `X-Robots-Tag: noindex` (snippet B) |
| Cloudflare Pages | `<public_dir>/_headers` | `X-Robots-Tag: noindex` (snippet C) |
| Netlify | `<public_dir>/_headers` or `netlify.toml` | `X-Robots-Tag: noindex` (snippet C) |
| Apache / LiteSpeed (Hostinger, cPanel) | `<public_dir>/.htaccess` | `X-Robots-Tag: noindex` (snippet D) |
| GitHub Pages, or no header control | `robots.txt` | `Disallow` for search crawlers only (snippet E) |

**A. Next.js** — one entry per folder that has twins. Keep any `headers()` the app
already has, and add to it:

```js
async headers() {
  return [
    {
      source: '/blog/:slug.md',
      headers: [
        { key: 'Link', value: '<https://example.com/blog/:slug>; rel="canonical"' },
        { key: 'Content-Type', value: 'text/markdown; charset=utf-8' },
      ],
    },
  ];
},
```

Use the site's real host. A twin at the site root (`/about.md`) needs
`source: '/:slug.md'` with `<https://example.com/:slug>`.

**B. Vercel (not Next.js)**, in `vercel.json`:

```json
{ "headers": [{ "source": "/(.*)\\.md", "headers": [{ "key": "X-Robots-Tag", "value": "noindex" }] }] }
```

Merge it into the existing `headers` array if there is one.

**C. Cloudflare Pages / Netlify**, in `<public_dir>/_headers`:

```
/*.md
  X-Robots-Tag: noindex
```

**D. Apache / LiteSpeed**, in `<public_dir>/.htaccess`:

```apache
<FilesMatch "\.md$">
  Header set X-Robots-Tag "noindex"
</FilesMatch>
```

**E. robots.txt** — add the line to the Googlebot and Bingbot groups only, so AI
assistants can still read the twins. If the site builds robots.txt in code
(`app/robots.ts`), add it there.

```
User-agent: Googlebot
Disallow: /*.md$

User-agent: Bingbot
Disallow: /*.md$
```

## Rules

- A twin's frontmatter carries `generator: "seoagent"`. The CLI writes, rewrites and
  removes only files with that mark. It never touches another `.md` file.
- The twin of a removed, `noindex` or redirected page is removed on the next sync.
  Commit the removal.
- Twins are not in `sitemap.xml`. Do not add them.
- `seoagent twins status` shows the setting, the count and what waits for the live page.
- `seoagent twins off` removes every twin SEOAgent wrote. Remove the host rule too.
