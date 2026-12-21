# lucascockerham.com

Personal site of Lucas Cockerham — Strategic Director of Engineering. Home, about, experience, and contact pages.

Live: https://lucascockerham.com

## Goals

This repo is the source for lucascockerham.com, Lucas Cockerham's personal professional website.

- **Introduce Lucas.** The home and about pages cover his core competencies, bio, education, certifications, and skills.
- **Show the work history.** The experience page lists his roles and ventures.
- **Make it easy to get in touch.** The contact page links to his LinkedIn and GitHub profiles.
- **Stay static and cheap to host.** The site is static files on Cloudflare Workers, rebuilt from an earlier version to drop a monthly hosting fee.
- **Not here:** server code, a contact form, or a second public address (the `workers.dev` and preview URLs are turned off).

## Stack

- [Astro](https://astro.build) (static output) + Tailwind CSS
- Deployed to Cloudflare Workers as static assets (`wrangler.jsonc` serves `./dist`)

## Development

Requires Node 22.23.4+.

```sh
npm install
npm run dev      # local dev server at http://localhost:4321
npm run build    # production build to ./dist
npm run preview  # preview the production build
```

## License

The source code is released under the [MIT License](LICENSE).

The site content (text, the headshot, and other images) is © Lucas Cockerham, all rights reserved, and is not covered by the MIT License.
