# Learn Nginx

A website for learning Nginx in Indonesian. Each chapter provides a concise explanation, configurations that are tested with `nginx -t` and curl together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-nginx/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-nginx/
npm run build           # output in dist/
npm run preview
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires nginx, curl, and Bash (Git Bash on Windows). If nginx is not on the `PATH`, set `NGINX_BIN` to its full path.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Introduction to Nginx, Installation, Config Structure |
| `basics/` | Server Blocks, Location, Serving Static Files, Redirect and Rewrite |
| `proxy/` | Reverse Proxy, Load Balancing, WebSocket, Streaming, and Timeouts |
| `performance/` | Compression, Browser Cache, Proxy Cache, Rate Limiting |
| `security/` | HTTPS, Access Restriction, Security Headers |
| `operations/` | Logs and Debugging, Production Checklist, Tracing 502 and 504 Errors |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-nginx`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://<owner>.github.io/learn-nginx/`.

If the repository is renamed, update `base` in `astro.config.mjs` accordingly.
