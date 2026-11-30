# EasyHub — Human-led discovery for open source.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Validate and Deploy](https://github.com/zopair/EasyHub-/actions/workflows/validate.yml/badge.svg)](https://github.com/zopair/EasyHub-/actions/workflows/validate.yml)
[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://zopair.github.io/EasyHub-/)

**Find open-source building blocks without handing control to an automated agent.** EasyHub helps people turn a goal into a GitHub repository search, review relevant projects, and make their own informed decisions.

[Open the live app](https://zopair.github.io/EasyHub-/) · [Browse the source](https://github.com/zopair/EasyHub-) · [Report a bug](https://github.com/zopair/EasyHub-/issues/new)

> **A small, user-controlled discovery tool.** EasyHub does not install, execute, deploy, or modify repositories. It presents GitHub search results and lightweight metadata so that people remain responsible for evaluation and next steps.

## Principles

- **Human agency:** discovery supports a person’s research and decision-making; it is not an autonomous coding or execution agent.
- **Privacy by architecture:** there is no EasyHub application backend, account system, or project database. Search requests are sent directly from the browser to GitHub.
- **Digital sovereignty:** the application is open source, statically hosted, and usable without an EasyHub-operated service. Users can inspect, fork, host, and adapt the code.
- **Minimal infrastructure:** the application is a single static `index.html` using browser-native HTML, CSS, and JavaScript. No application server, build pipeline, framework, or package installation is required.
- **Transparent limits:** ranking is heuristic; GitHub metadata and license labels are not independent quality, security, or legal assessments.
- **No secret collection:** no GitHub personal access token or private credential is embedded in the client. Browser-delivered code is public and must never contain secrets.

## Product demo

<p align="center">
  <a href="https://drive.google.com/file/d/1eN8eEoHBHwwY8Dh1xnrOwArp0Z1Y0HRb/view" aria-label="Watch the 10-second EasyHub product demo">
    <img src="https://drive.google.com/thumbnail?id=1eN8eEoHBHwwY8Dh1xnrOwArp0Z1Y0HRb&sz=w1600" alt="EasyHub in action — watch the 10-second product demo" width="100%">
  </a>
  <br>
  <strong><a href="https://drive.google.com/file/d/1eN8eEoHBHwwY8Dh1xnrOwArp0Z1Y0HRb/view">▶ Watch the 10-second product demo</a></strong>
</p>

The demo is hosted externally on Google Drive. Reviewers can use the direct video link if the thumbnail is unavailable.

## Why EasyHub?

Finding a useful open-source project can be harder than writing the first line of code. Search terms may not match the way a developer describes a goal. EasyHub makes discovery more approachable by translating intent into a GitHub repository search and ranking the returned results with a lightweight relevance heuristic.

### Current capabilities

- **Intent-oriented discovery:** enter a goal or describe the kind of project you need.
- **GitHub-backed results:** queries the GitHub REST API directly from the browser.
- **Lightweight relevance ranking:** uses available signals such as keyword relevance, language, and stars to order results.
- **Bilingual intent resolution:** describe a goal in Arabic or English; lightweight intent rules turn it into a GitHub repository search.
- **Visual result filters:** narrow the returned shortlist (up to 12 repositories) by allowlisted license or repository topic without making another API request.
- **License-aware trust indicators:** show GitHub-reported license metadata beside each result, visually mark entries whose metadata matches the app's allowlist, and remind users to verify the actual license before reuse. This is not an independent legal or license audit.
- **Quick repository previews:** open a lightweight, accessible dialog with the available description, language, license, stars, update date, relevance estimate, and topics. Preview uses search-result metadata already in memory; it does not fetch or execute repository code.
- **Arabic and English interface:** language switching covers the main interface, result filters, and repository preview.
- **Local query caching:** successful search results are cached in the browser for 30 minutes, with bounded storage and in-flight request deduplication to reduce repeated GitHub API calls.
- **No automatic code execution:** repositories are linked for human review; EasyHub does not download, install, or run their code.

## How it works

```text
User describes a goal
        |
        v
EasyHub interprets the query and builds search terms
        |
        v
Browser checks its local cache, then requests GitHub REST API if needed
        |
        v
Results are ranked and allowlisted license metadata is retained
        |
        v
User filters the shortlist and opens metadata-only previews
        |
        v
User inspects the repository, code, dependencies, and actual license
```

EasyHub is a discovery aid, not a code execution environment, security scanner, compatibility guarantee, or legal opinion.

## Architecture

| Area | Implementation |
| --- | --- |
| Application | Single-page static app in `index.html` (HTML, CSS, JavaScript) |
| Search data | GitHub REST API, called from the browser |
| Query cache | Browser memory plus bounded local/session storage, 30-minute TTL |
| Result filters | Client-side license and topic filters on the returned shortlist |
| Repository preview | Client-side metadata dialog; no additional request or code execution |
| Hosting | GitHub Pages (or any compatible static host) |
| CI and deployment | GitHub Actions workflow in `.github/workflows/validate.yml` |
| Application server / database | None |
| Runtime dependencies | No package installation or build step required for the current app |

This deliberately small architecture avoids dependence on an EasyHub-operated server. Hosting still relies on the selected static hosting provider, and search availability relies on GitHub's API. A framework, backend, or build system should only be introduced when a concrete, documented requirement justifies the added complexity.

## Quick start

### Run locally

Requirements: a modern browser. Python is optional and is only used below to serve the static files locally.

```bash
git clone https://github.com/zopair/EasyHub-.git
cd EasyHub-
python -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

You can also open `index.html` directly in a browser. A local HTTP server is generally more representative of normal static-site hosting.

### Make a change

1. Create a branch for your change.
2. Edit `index.html` or the relevant documentation.
3. Test the changed behavior in a browser, including Arabic/RTL and English where applicable.
4. Check the browser console and confirm search results and error states behave as expected.
5. Open a pull request with a clear summary and test notes.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

## Search examples

Try a goal or a technology-oriented query such as:

- “Find a lightweight Python tool to transcribe audio.”
- “Find a JavaScript dashboard for a dataset.”
- “Find an open-source app for managing personal notes.”

These are example prompts, not claims that a specific repository will always be returned. Search quality depends on GitHub's indexed metadata, query interpretation, API availability, and the relevance heuristic.

## Matching and license notes

EasyHub ranks results heuristically. A higher position is not a guarantee of quality, maintenance, security, compatibility, or suitability.

License filtering relies on metadata returned by GitHub and the app's configured allowlist. Metadata can be absent, inaccurate, or incomplete; a repository's top-level license may not cover every file or dependency. Before reusing code, inspect the actual license, notices, dependencies, and relevant files. This README is not legal advice.

## Limitations

- **Unauthenticated API limits:** browser requests use the public GitHub API without a private server token. Local caching reduces repeated identical searches but cannot eliminate rate limits for new queries or after cache expiry.
- **No backend:** GitHub Pages serves static files; it does not run Python or host an application API.
- **Heuristic ranking:** ranking is a convenience, not a benchmark or a probability score.
- **Third-party content:** repository names, descriptions, topics, and links come from GitHub and should be treated as untrusted external data.
- **No code execution:** EasyHub does not automatically install, download, or execute repositories returned in search results.

Do not add a personal access token or other secret to browser-side code. Anything shipped to the browser can be inspected by users.

## Development and deployment

The current app has no dependency installation or build step. The GitHub Actions workflow validates the repository and deploys the static site on pushes to `main`; pull requests should run validation without publishing a deployment. Check the [Actions tab](https://github.com/zopair/EasyHub-/actions) for the actual status of each run.

If GitHub Pages has not been configured for this repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. Deployment availability depends on repository settings and the workflow result.

## Project structure

```text
EasyHub-/
├── index.html
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── assets/
│   └── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── PRIVACY.md
│   └── ROADMAP.md
├── .nojekyll
└── .github/
    └── workflows/
        └── validate.yml
```

This is a documentation-oriented structure around the existing single-file app, not a forced code migration. If JavaScript grows enough to justify extraction, modules such as intent parsing, GitHub search, and localization can be separated with tests while preserving the lightweight deployment model.

## Security and privacy

EasyHub has no application backend or account system. Search requests go directly from the user's browser to GitHub; EasyHub does not proxy them through its own server. To reduce repeated API calls, the app temporarily caches search queries and result metadata in browser memory and local/session storage for up to 30 minutes, with a bounded cache. This data remains in the user's browser and can be cleared through browser site-data settings. Do not put secrets in client-side code. See [SECURITY.md](SECURITY.md) and [docs/PRIVACY.md](docs/PRIVACY.md).

## Contributing

Bug reports, accessibility improvements, better intent matching, localization fixes, documentation, and focused tests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

The EasyHub project code is released under the [MIT License](LICENSE). This license applies to this repository's code and does not relicense third-party repositories surfaced by search.


## Proof of Concept & Enterprise Customization Readiness

**Status: Working static discovery PoC.** The browser-only search and metadata preview flow is implemented and deployed through GitHub Pages. It is not an autonomous coding agent, security scanner, repository installer, or legal license assessor. GitHub API availability/rate limits and the accuracy of upstream metadata remain external dependencies. Enterprise customization should preserve the no-backend/privacy-by-architecture model unless a documented requirement justifies a server-side component.

## Intellectual Property & Authorship

Project authorship and attribution: **Aly Hussein Zopair (علي حسين زبير ALY HUSSEIN ZOPAIR)**.

The repository's MIT license applies to EasyHub project code only. It does not transfer ownership of, or relicense, third-party repositories, dependencies, metadata, or assets returned by GitHub search.

---

**Ownership certificate:** [ZOP-2026-028](https://zopair.github.io/product-ownership/certificate.html?no=ZOP-2026-028) — this work is recorded in the public ownership register at <https://zopair.github.io/product-ownership/>.
