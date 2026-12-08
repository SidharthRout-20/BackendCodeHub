# BackendCodeHub

The shared core behind [Safarnaama](https://github.com/SidharthRout-20/Safarnaama) and the other products in
[my portfolio](https://github.com/SidharthRout-20/AI-FullStack-Developer-Portfolio): one Python package for the
backends and one set of web building blocks for the front ends. Products depend on it; it depends on no product.

| Folder | Package | What it gives you |
| --- | --- | --- |
| [`py-core/`](py-core) | `appcore` (Python 3.12) | Settings, one SQL layer for SQLite and Postgres (Neon), a JSON document store, the model router (Groq's free tier with quota-aware fallback, Claude, Ollama), structured output with repair, guardrails, security headers and rate limits, logging. |
| [`web-core/`](web-core) | `@appcore/web` (React 19) | The product shell and UI primitives, a tiny router, HTTP and SSE clients, light and dark themes, device helpers and the design system. |

Each folder's README has the details.

## How products use it

A product pins it as a git submodule, so a change here never reaches a product until that product moves its pin:

```bash
git submodule add https://github.com/SidharthRout-20/BackendCodeHub.git core
pip install -e core/py-core          # Python: appcore, installed in place
```

On the web side the product aliases `@appcore/web` to `core/web-core/src` in its `vite.config.js` and dedupes React and
friends to its own copy (see Safarnaama's).

## Checks

CI runs `ruff check` and `ruff format --check` on `py-core`, checks that the package installs and imports, and runs
eslint on `web-core`. The behaviour is tested through the apps that use it (Safarnaama's API tests and the portfolio's
backend tests), which run against the pinned version.

## History

Split from the portfolio repository's `packages/` folder with its full commit history (`git subtree split`).
