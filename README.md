# Countdown Numbers Game Solver

A TypeScript solver for the Countdown numbers game.

## The Game

In the Countdown numbers game, you are given six integers and a target number. Using basic arithmetic operations (+, -, *, /), combine the six numbers to reach the target. Each number can only be used once, and all intermediate results must be positive integers.

## Website

A beautiful web interface is available in the `website/` directory, built with TypeScript and Vite.

**🌐 Live Demo:** The website is automatically deployed to [my website](https://www.johnsy.com/countdown/).

Features:

- Site header and footer with breadcrumb navigation (johnsy.com / Countdown)
- Green-on-black display for the target
- Six blue number cards for input
- Keyboard navigation with Tab and Enter
- Solution display with step-by-step calculations
- Solutions grouped by number of steps (fewest first)
- Intermediate results highlighted with yellow background
- Responsive design for mobile and desktop
- Query parameter support for pre-filling values and auto-solving
- Shareable permalinks to individual solutions

### Query Parameters

You can pre-fill the target and numbers using URL query parameters:

**Comma-separated format:**

```
?target=355&numbers=3,3,5,6,8,100
```

**Individual parameters:**

```
?target=355&n1=3&n2=3&n3=5&n4=6&n5=8&n6=100
```

When all fields (target and 6 numbers) are provided via query parameters, the solver runs automatically.

### Sharing Solutions

Each solution has a "Share" button that makes it easy to share solutions:

- On Apple devices (iOS/macOS), it opens the native share sheet
- On other devices, it copies the permalink to your clipboard

The permalink includes:

- Query parameters with the target and numbers
- An anchor link to the specific solution (e.g., `#solution-123456`)

When someone visits the permalink:

1. The form is automatically populated with the numbers
2. The solver runs automatically
3. The page scrolls to and highlights the specific solution

This makes it easy to share interesting solutions with others!

### Running the Website

```bash
aube run dev      # Start development server
aube run build    # Build for production
aube run preview  # Preview production build
```

### Lighthouse

Run [Lighthouse](https://developer.chrome.com/docs/lighthouse/) (performance, accessibility, best-practices, SEO) against the production preview. Build first, then run. Set `BASE_URL` to match your deploy path if needed.

```bash
aube run build && aube run lighthouse
```

The report is written to `lighthouse-report.json`. The script requires all category scores to be 100 or it exits with an error.

## Development

### Prerequisites

This project uses [Mise](https://mise.jdx.dev/) to manage tool versions (Node.js and aube).

#### Installing Mise

**macOS/Linux:**

```bash
curl https://mise.run | sh
```

**Homebrew:**

```bash
brew install mise
```

**Other installation methods:** See [mise.jdx.dev](https://mise.jdx.dev/getting-started.html)

After installation, activate Mise in your shell:

```bash
# For bash
echo 'eval "$(mise activate bash)"' >> ~/.bashrc

# For zsh
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc

# Then restart your shell or run:
source ~/.bashrc  # or ~/.zshrc
```

### Setup

1. **Install tools** (Node.js and aube):

   ```bash
   mise install
   ```

2. **Install dependencies**:

   ```bash
   aube install
   ```

3. **Install Playwright browsers** (required for OG image generation):
   ```bash
   aube exec playwright install --with-deps chromium
   ```

That's it! Mise uses the Node.js and aube versions pinned in `.tool-versions`. Installs follow the paranoid settings in [`aube-workspace.yaml`](aube-workspace.yaml) (see [ADR 0001](docs/adr/0001-aube-paranoid-package-manager.md)).

Run `mise run cibuild` for the same gate as CI: frozen install, format check, lint, type check, tests, dependency audit, overdue TODO check and build.

**Note:** The Open Graph preview image is generated automatically during the build process by screenshotting the actual website using Playwright.

### Running Tests

```bash
aube test              # Run tests once
aube run test:watch    # Run tests in watch mode
aube run test:coverage # Run tests with coverage report
```

### Code Quality

```bash
aube run type-check    # Check TypeScript types
aube run lint          # Run ESLint
aube run format        # Format code with Prettier
aube run format:check  # Check if code is formatted
aube run precommit     # Run all checks (format, lint, type-check, test)
```

## CI/CD

A single CI/CD workflow runs on push, pull request, and workflow_dispatch:

1. **build** – Install deps, build website (with Playwright for OG image), cache `website/dist`.
2. **lint-test** – Restore cache (or build if miss), format check, lint, type-check, tests, dependency audit, overdue TODO check.
3. **lighthouse** – Restore cache (or build if miss), run Lighthouse (performance, accessibility, best-practices, SEO); must score 100 in all.
4. **build-for-deploy** – On `main` only, after build + lint-test + lighthouse succeed: rebuild and upload Pages artifact.
5. **deploy** – Deploy to GitHub Pages.
6. **renovate-verify** – On pull requests that are not from Renovate, passes once build, lint-test and lighthouse succeed. Renovate branches get this check from the `aube-lock` workflow instead.

Dependencies are updated by [Renovate](https://docs.renovatebot.com/) using the shared [johnsyweb/renovate-config](https://github.com/johnsyweb/renovate-config) preset, with access and the `require-ci-clean-build` branch ruleset managed in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra). The ruleset requires `renovate-verify`, `build`, `lint-test` and `lighthouse` before anything merges into `main`. The `aube-lock` workflow regenerates `aube-lock.yaml` and runs `./script/cibuild` on Renovate branches (see [ADR 0002](docs/adr/0002-renovate-for-dependency-updates.md)). Run `mise run update-deps` to bump within the ranges in `package.json` locally.

## License

[MIT](LICENSE)

## Dependency audit

Dependencies are audited on every pull request and push to `main`, and weekly by the [`aube-audit`](.github/workflows/aube-audit.yml) workflow.

When a security fix is too new for `minimumReleaseAge`, add that release to `minimumReleaseAgeExclude` in [`aube-workspace.yaml`](aube-workspace.yaml) and mark temporary overrides with a `TODO`. [glyptodont](https://github.com/johnsyweb/glyptodont) fails CI and `mise run cibuild` once a TODO is more than seven days old, so those pins are removed after the release has aged out. Run the check with `mise run todos`, which needs Docker and the full git history.
