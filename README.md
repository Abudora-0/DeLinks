# DeLinks

**English** | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

A URL shortener where you pick the alias yourself. No account is needed.

**Live demo:** https://delink.netlify.app/

## Features

- Paste a long link, choose an alias and get a short link that redirects to it
- Aliases use letters, numbers, `-` and `_`, up to 50 characters. Names used by the app's own pages are reserved
- Only web addresses are accepted
- Short links use whatever domain serves the app, so there is no host setting to configure

## Built with

Next.js 16, React 19, MongoDB Atlas and Tailwind CSS 3, hosted on Netlify.

## Run it locally

```bash
git clone https://github.com/Abudora-0/DeLinks.git
cd DeLinks
npm install
cp .env.example .env.local   # then set MONGODB_URI
npm run dev
```

Then open http://localhost:3000. The only environment variable is `MONGODB_URI`, your MongoDB connection string.

## Keeping the free database awake

A [scheduled GitHub Action](.github/workflows/keep-alive.yml) pings the database once a week so a free Atlas cluster does not get paused. It needs a repository secret called `MONGODB_URI`.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) before opening a pull request. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## License

All rights reserved. The code is public so you can read it, but you may not copy, change, redistribute or sell it without written permission. See [LICENSE](LICENSE).
