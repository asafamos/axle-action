# axle — a11y / WCAG Accessibility CI

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-axle-2ea44f?logo=github)](https://github.com/marketplace/actions/axle-a11y-wcag-accessibility-ci)
[![Release](https://img.shields.io/github/v/release/asafamos/axle-action?sort=semver&color=blue)](https://github.com/asafamos/axle-action/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**a11y / WCAG 2.2 AA accessibility CI for GitHub.** Scan a page of your pull request's build for WCAG 2.1 / 2.2 AA violations and fail the check when they reach the severity you choose. Optional code-fix suggestions via Claude, with your own Anthropic key. No overlay widgets.

For teams working toward **EAA 2025**, **ADA**, **Section 508** or **Israeli תקנה 35** requirements. Automated checks find only part of the problems, so this is not a compliance certificate.

**Keywords**: a11y, accessibility, WCAG, WCAG 2.2, axe-core, EAA, EAA 2025, ADA, Section 508, EN 301 549, accessibility CI, a11y testing, PR accessibility check, automated accessibility.

```yaml
- uses: asafamos/axle-action@v1
  with:
    url: https://preview-${{ github.event.pull_request.number }}.mydomain.dev
    fail-on: serious
    with-ai-fixes: "true"
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

You get a PR comment listing the violations with their impact level, a JSON + Markdown report uploaded as a workflow artifact, and a non-zero exit code if violations reach the `fail-on` threshold. To block merges, make the check required in your branch rules.

---

## Quick-start patterns

### Scan an already-deployed preview URL

```yaml
# .github/workflows/accessibility.yml
name: Accessibility
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  axle:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: asafamos/axle-action@v1
        with:
          url: https://preview-${{ github.event.pull_request.number }}.mydomain.dev
          fail-on: serious
```

### Build + start your project locally, then scan

Leave `url` empty and the Action will run `install-command` → `build-command` → `start-command` and scan `http://localhost:<wait-on-port>`. Defaults are `npm ci` / `npm run build` / `npm start` / `3000`.

```yaml
- uses: asafamos/axle-action@v1
  with:
    fail-on: serious
    install-command: npm ci
    build-command: npm run build
    start-command: npm start
    wait-on-port: "3000"
```

### With AI fix suggestions

```yaml
- uses: asafamos/axle-action@v1
  with:
    url: https://staging.example.com
    fail-on: serious
    with-ai-fixes: "true"
    max-ai-fixes: "15"
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Suggestions cover up to 3 elements per rule and at most `max-ai-fixes` per run, which caps the cost. They are suggestions: review them before applying.

### Report only — don't fail the build

```yaml
- uses: asafamos/axle-action@v1
  with:
    url: https://staging.example.com
    fail-on: none
    comment-on-pr: "true"
```

Useful for existing projects that already have violations: get visibility first, then tighten.

---

## Inputs

| Input | Default | Notes |
|---|---|---|
| `url` | _(empty)_ | URL to scan (one page). Empty = build + start your Node project on `localhost:<wait-on-port>`. |
| `fail-on` | `serious` | `critical` / `serious` / `moderate` / `minor` / `none` |
| `with-ai-fixes` | `"false"` | If `"true"`, Claude suggests fixes (requires `anthropic-api-key`). |
| `max-ai-fixes` | `10` | Upper bound on AI calls per run (cost guard). |
| `anthropic-api-key` | — | Store as a repo secret. Required only if `with-ai-fixes: "true"`. |
| `anthropic-model` | `claude-sonnet-4-6` | Any Claude model ID the SDK supports. |
| `comment-on-pr` | `"true"` | Set `"false"` to run silently. |
| `github-token` | `github.token` | Needs `pull-requests: write` to comment. |
| `install-command` | `npm ci` | Used only when `url` is empty. |
| `build-command` | `npm run build` | Used only when `url` is empty. |
| `start-command` | `npm start` | Used only when `url` is empty. |
| `wait-on-port` | `3000` | Port the local server binds to. |

## Outputs

| Output | Example | Notes |
|---|---|---|
| `json-path` | `/github/workspace/axle-report.json` | Machine-readable report. |
| `markdown-path` | `/github/workspace/axle-report.md` | Human-readable report (same text as the PR comment). |
| `failing` | `"true"` / `"false"` | Whether violations met or exceeded `fail-on`. |

---

## FAQ

**Q: Do I need an Anthropic API key?**
No. Scanning works without one. You only need a key for Claude-generated fix suggestions (`with-ai-fixes: "true"`). An axle API key is not used by this Action.

**Q: Does this replace a professional accessibility audit?**
No. Deque, the maker of axe-core, reports that automated testing finds about 57% of accessibility issues by volume. The rest needs a person.

**Q: Do you store my code or scan results?**
No. The scan runs on your GitHub runner and the Action sends nothing to axle. With `with-ai-fixes: "true"`, the HTML of the failing elements is sent to Anthropic under your own key. The report is stored by GitHub as an artifact of your workflow run.

**Q: Can I use this outside of GitHub Actions?**
Yes. [`axle-cli`](https://www.npmjs.com/package/axle-cli) runs in any CI or cron job. There are also build plugins for [Netlify](https://www.npmjs.com/package/axle-netlify-plugin), [Cloudflare Pages](https://www.npmjs.com/package/axle-cloudflare-plugin) and [Vercel](https://www.npmjs.com/package/axle-vercel-plugin) (they scan an already-published URL during the build), and a free [WordPress plugin](https://wordpress.org/plugins/asafamos-accessibility-scanner/).

---

## Why not an overlay widget

An overlay script does not repair your source code. In 2025 the US Federal Trade Commission required accessiBe to pay $1 million over deceptive claims about its widget. axle adds no script to your site: it scans, suggests changes, and you decide what to apply.

## Hebrew accessibility statement draft (free)

A free [generator](https://axlescan.com/statement?utm_source=axle-action-readme) drafts a Hebrew accessibility statement for Israeli תקנה 35. It runs in your browser. Check and complete the draft before publishing it.

---

Learn more: [axlescan.com](https://axlescan.com?utm_source=axle-action-readme) · [Changelog](https://axlescan.com/changelog?utm_source=axle-action-readme) · [Pricing](https://axlescan.com/pricing?utm_source=axle-action-readme)
