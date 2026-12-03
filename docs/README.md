# Rybbit website and documentation

This Next.js and Fumadocs site contains the Rybbit landing pages, product
documentation, integration guides and blog. It has its own
[npm lockfile](package-lock.json).

## Local development

Use Node.js 24 and run these commands from `docs/`:

```bash
npm ci
npm run dev
```

Open the site at `http://localhost:3003`.

## Where to edit

| Area | Source |
| --- | --- |
| Product docs, guides and API reference | [Documentation content](content/docs/) and [guide standard](content/partials/guides/README.md) |
| Blog posts and keyword planning | [Blog content](content/blog/) and [SEO working files](../ops/seo/README.md) |
| Main site, docs and blog page routes | [Localized routes](src/app/%5Blocale%5D/) |
| Docs content loader and search | [Content sources](src/lib/source.ts) and [search route](src/app/api/search/route.ts) |
| MDX collections and frontmatter | [Fumadocs configuration](source.config.ts) |

## Checks

Run the same docs checks as the [repository test workflow](../.github/workflows/test.yml):

```bash
npm run lint:guides
npm run test:agent-readiness
npm run build
npm run test:agent-http
```

The HTTP test starts the built site locally to verify rendered HTML and its
machine-readable responses. Run `npm run lint:blog` when editing posts.
