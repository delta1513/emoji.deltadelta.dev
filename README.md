# emoji.deltadelta.dev

A dead simple emoji picker. Select an emoji to copy it to your clipboard.

[Hosted here](https://emoji.deltadelta.dev/)

[It's a part of my collection of micro-apps](https://deltadelta.dev/)

## Stack

Static HTML served directly from a Cloudflare Worker's assets (no build step,
no server-side code). Tailwind CSS and [emoji-mart](https://github.com/missive/emoji-mart)
are pulled in from CDNs in `public/index.html`.

## Local development

```sh
npm install
npm run dev
```

## Deploy

```sh
npm run deploy
```

Pushes to this repo are also built and deployed automatically via Cloudflare's
GitHub integration.
