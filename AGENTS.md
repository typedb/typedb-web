# Notes for agents working on typedb-web

## Deploys and production

- Production (typedb.com) is prerendered static files on Netlify, with no SSR. It updates only on a manual deploy. Publishing in Sanity or merging code changes nothing live until that deploy runs.
- Don't commit, push or deploy. Leave changes in the working tree and list the files that changed. Read-only git (`log`, `blame`, `diff`) is fine.
- Angular `redirectTo` prerenders as a meta-refresh page served with HTTP 200. Real redirects are `[[redirects]]` rules in `netlify.toml`, placed before the 404 catch-alls, with `force = true` if a prerendered file still exists at the old path.

## Local development

- `main` imports `typedb-web-schema` from source (`../schema`), so schema class changes need no separate build.

## Content (Sanity and WordPress)

- Sanity project `xndl14mc`, dataset `production`. Production builds read only published documents; dev and staging use `previewDrafts`, so drafts show under `ng serve`.
- The homepage is the `composablePage` whose route is `/` (document `home2026-page`).
- Sanity MCP writes land as drafts and are validated against the deployed schema. A field added in `schema/*.ts` can't be written until the schema is deployed.
- To reference a draft-only document from another draft, use a weak reference: `{_ref, _weak: true, _strengthenOnPublish: {type}}`.
- GROQ `match` on Portable Text fields needs `pt::text(field)`. For content-wide sweeps, export the dataset and grep the NDJSON.
- Fundamentals and applications articles take their metadata and slugs from Sanity and their HTML bodies from WordPress. To fix article text, edit the WordPress post. When writing back, build from `content.raw` (fetched with `?context=edit`), never the rendered HTML, which drops the Gutenberg block comments.
- To delete a page, remove the Sanity doc (which drops it from prerender and the sitemap), remove references from hub pages, and add a Netlify 301.

## Site content rules

- TypeDB 2.x is end of life. Don't list or link 2.x-only resources (docs, Helm charts, plugins, drivers).
- 3.x has functions, pipelines, optionals/`try`, `@card`, `@distinct`, the `require` stage, `isa!`/`sub!` and relates-as specialization. Structs, lists, `alias`, `@subkey`, the `assert` stage and named function args are not shipped; rules, `get`, sessions and `thing` are removed. Don't describe unshipped or removed features as current.

## Writing

- Keep comments minimal: say why the code exists, never what it does.
- Use active voice. In site prose, avoid em dashes, reader-management lead-ins ("Notice that..."), reflexive "not X but Y" contrasts and aphoristic closers.
