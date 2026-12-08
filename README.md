# Coach Jeff homepage and interview practice

Static career-tools homepage with a spoken-or-typed interview tool at `/interview/` and an H-1B sponsor search at `/h1b/`.

Netlify build: `node scripts/build-static.mjs`; publish directory: `public`; functions directory: `netlify/functions`. No npm installation or frontend framework is required. The build copies only browser assets so owner instructions and server source are not served as static files.

See [interview setup](docs/INTERVIEW_SETUP.md) for the server-side API key, enable switch, usage controls and deployment checks.

Run checks with `node --test tests/*.test.mjs` and `node scripts/build-static.mjs`.

The sample interview works without an API connection. Live AI needs `OPENAI_API_KEY` and `INTERVIEW_ENABLED=true` in Netlify's Functions environment. Students need no ChatGPT login. Voice (read-aloud questions and spoken answers) uses the same key; see the setup guide.

H-1B Sponsor Search (`/h1b/`) runs entirely in the browser from `h1b/data.json`; it uses no functions or API keys. See [H-1B data update](docs/H1B_UPDATE.md) for the yearly refresh.
