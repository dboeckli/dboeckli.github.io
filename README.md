# dboeckli.github.io

Base/landing page for [https://dboeckli.github.io](https://dboeckli.github.io) — a catalog of all
public repositories of [@dboeckli](https://github.com/dboeckli).

## How it works

- Single static `index.html` (no build step).
- The project list is fetched **live from the GitHub API**
  (`/users/dboeckli/repos`) in the browser and cached for 10 minutes (`sessionStorage`):
  public, non-fork, non-archived repositories only.
- Projects are grouped into areas (Workflow/BPMN, MCP/AI, Database/Data, Kubernetes/Docker,
  Microservices, Spring/Java, Other) derived from repo name + topics; plus a text filter,
  area buttons and clickable topic chips.
- Only links to the GitHub repository are shown (no Pages/Bruno links).

## Deploy

GitHub Pages serves this repository on branch `main` at the root:
`https://dboeckli.github.io/`. Pushing to `main` updates the page.

## Notes

- Project pages (e.g. `https://dboeckli.github.io/<repo>/`) are independent and unaffected.
- Unauthenticated GitHub API usage is limited to 60 requests/hour per client IP; the
  `sessionStorage` cache keeps normal browsing to ~1 request per 10 minutes.
