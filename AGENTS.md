# AGENTS.md

The rules for working on this repository, for coding agents (Claude Code reads this file through
`CLAUDE.md`) and for people alike. [README.md](./README.md) covers setup, the CI checks and the branch
model.

## Project

The source of [docs.rotki.com](https://docs.rotki.com): rotki's user guide and contributor
documentation, built with VitePress 2 (alpha) on Vite 8.

| Path                            | What it is                                                                       |
| ------------------------------- | -------------------------------------------------------------------------------- |
| `usage-guides/`                 | The user guide                                                                   |
| `requirement-and-installation/` | Installing, building from source, Docker                                         |
| `premium/`                      | Premium features and subscriptions                                               |
| `contribution-guides/`          | Contributor documentation for the rotki repositories                             |
| `components/`                   | Vue components and data loaders used by pages                                    |
| `public/images/<dir>/<page>/`   | Images, in a directory that mirrors the page that uses them                      |
| `.vitepress/config.mts`         | Site config: sidebar, redirects, `srcExclude`, canonical URLs, sitemap, llms.txt |
| `.vitepress/plugins/`           | `redirects.ts` (moved pages and split anchors), `markdown-fit-media.ts`          |
| `scripts/`                      | The `check:*` gates. Each opens with a comment saying why it exists              |

## Commands

| Task                                         | Command                                      |
| -------------------------------------------- | -------------------------------------------- |
| Install                                      | `pnpm install --frozen-lockfile`             |
| Serve with hot reload                        | `pnpm run dev`                               |
| Build / serve the last build                 | `pnpm run build` / `pnpm run preview`        |
| Lint markdown, TypeScript and Vue            | `pnpm run lint` (`pnpm exec eslint . --fix`) |
| Image references, orphans and placement      | `pnpm run check:images`                      |
| Internal `#anchor` links                     | `pnpm run check:anchors`                     |
| Deep links the rotki app makes into the docs | `pnpm run check:app-links`                   |

CI runs lint, the three checks, the build and [typos](https://github.com/crate-ci/typos) on every pull
request. Run them before you push. Words typos must accept go in `_typos.toml`.

## Hard rules

Each of these has broken something before.

- **Target the branch of the release you describe.** `main` is the stable release (docs.rotki.com),
  `develop` the next minor (`/latest/`), `bugfixes` the next patch (`/patch/`). A feature that is not
  released yet does not go on `main`; a change true of several releases lands on each branch.
- **Never rename a heading or move a page without checking who links to it.** The rotki app deep-links
  into these docs with URLs baked into released builds (`check:app-links`), other repositories link to
  anchors, and VitePress does not check anchors (`check:anchors` does). When a page moves, add a redirect
  in `.vitepress/config.mts`. When an app link fails, fix the docs, not the list.
- **Every content page has a `description`** in its front matter, unique and roughly 120 to 160
  characters; crawlers flag shorter ones. Quote values that contain `: `, or the front matter does not
  parse.
- **Images**: lossless WebP, under `public/images/` in the directory that mirrors the page using them,
  referenced by at least one page. `check:images` enforces placement and orphans. Screenshots come from
  a release build in demo mode, so no development version or debug UI shows.
- **Cross-check against the app.** Before documenting a feature, read the page or component in the
  rotki frontend (`frontend/app/src/`) on the branch you target, and describe what it does, not what the
  issue asked for.
- **A file at the root that is not a page** goes in `srcExclude` in `.vitepress/config.mts` and in
  `SKIP_FILES` in all three `scripts/check-*.mjs`, or VitePress publishes it.
- **Do not lower a check to make it pass**: no `eslint-disable`, skipped checks or ignore entries unless
  the commit says why the check is wrong for this case. Do not bypass the git hooks (`--no-verify`).

## Writing

- Plain, specific sentences. Say what the reader does and what they will see; name UI elements as the
  app labels them.
- No em-dashes. Use a colon, comma, parentheses or a new sentence.
- Use VitePress callouts (`::: tip`, `::: warning`) or GitHub alerts (`> [!NOTE]`) as the surrounding
  page does.
- Link to other pages with root-relative paths (`/usage-guides/history#filters`), which `check:anchors`
  verifies.

## Dependencies

- Pinned exactly (`saveExact`). pnpm refuses versions younger than 7 days (`minimumReleaseAge`); only
  `@rotki/*` is exempt. Do not take versions from the Renovate dashboard (issue #7) without checking npm:
  it lags the registry. Pick the newest version past the 7 days.
- `trustPolicy: no-downgrade` rejects a version published with weaker provenance than its predecessor.
  Check pnpm releases with `npm view pnpm@<version> --json | jq .dist.attestations`.
- Overrides and workspace settings go in `pnpm-workspace.yaml`; the lint rule
  `pnpm/json-prefer-workspace-settings` rejects them in `package.json`. Give an override for an advisory
  a comment with the GHSA id and the package that pulls it in, and drop it once the parent is fixed.
- Held on purpose: `@types/node` on 24.x (the Node version in `.nvmrc`, also a Renovate rule), and
  `markdown-it` on 14.x (VitePress depends on `@types/markdown-it` 14, and the only use is a type import in
  `markdown-fit-media.ts`).
- `eslint-plugin-tsdoc` and `eslint-plugin-slop` are explicit devDependencies. `@rotki/eslint-config`
  enables both and, when one is missing, prompts to install it, which hangs CI instead of failing it.
  The slop rules run with full inspection because CI checks out at depth 1.
- GitHub Actions are pinned by commit SHA with the version in a trailing comment. Get a SHA with
  `gh api repos/<owner>/<repo>/commits/<tag> -q .sha`.

A maintenance pass is one branch and one pull request: `pnpm audit`, `pnpm outdated`, the dashboard as
a checklist, dependency bumps in one commit and action pins in another, then every check above.

## Branches and deployment

A push to `main`, `develop` or `bugfixes` rebuilds and redeploys all three versions to GitHub Pages.
After a change merges into `main`, the other two are usually brought up to date by merging `main` into
them; check `git rev-list --left-right --count main...upstream/<branch>` first, since they are often
plain fast-forwards. GitHub Pages can keep serving old content under `/latest/` and `/patch/` for a while
after a green deploy; check those URLs rather than the workflow status.

## Git and pull requests

- Conventional commits: `type(scope): subject`, imperative, lower case, no trailing period, within 72
  characters. Usual types here: `docs`, `chore(deps)`, `ci`, `fix`, `refactor(images)`, `perf(images)`.
  Put what changed and why in the body.
- Branch names: `type/short-description`, never an agent-tool prefix such as `claude/`.
- Pull requests use the template. Say what changed, why, and how you checked it against the app.
- When an AI agent creates or amends a commit, end it with exactly one of each trailer, after a blank
  line, as the other rotki repositories do. Use the model and harness version actually in use; if
  either cannot be verified, ask before committing. No AI `Co-Authored-By` trailers and no "generated
  with" lines.

  ```text
  LLM-Model: <provider>/<model-id>
  Harness: <harness-name> <version>
  ```
