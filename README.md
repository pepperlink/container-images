# container-images

One repo to build the container images we need from upstream projects that don't ship one
themselves (or whose image we need to tweak). Each app gets its own workflow file; all of
them call one shared build workflow.

**Registry:** `ghcr.io/pepperlink/<app>` · **Maintained by:** Diane (for Cathelijne) · Created 2026-09-15.

## Apps

<!-- status:start -->
| App | Upstream | Latest upstream release | Our image | Notes |
|---|---|---|---|---|
| `master-fetch` | [dondai1234/master-fetch](https://github.com/dondai1234/master-fetch) | `v12.4.1` (2026-07-24) | [ghcr.io/pepperlink/master-fetch](https://github.com/orgs/pepperlink/packages/container/package/master-fetch) — not built yet | Upstream no longer updated; pin tracked by Renovate, last release date in README. |
| `donsetch` | [dondai44423/donsetch](https://github.com/dondai44423/donsetch) | `v5.7.16` (2026-12-19) | [ghcr.io/pepperlink/donsetch](https://github.com/orgs/pepperlink/packages/container/package/donsetch) — 4.10.2, 4.10.1, 4.1.0, sha-fec3e83 | Pin managed by Renovate; merging a pin bump triggers the rebuild. |
| `forage` | [aldemaroc/forage](https://github.com/aldemaroc/forage) | `v1.4.3` (2026-12-19) | [ghcr.io/pepperlink/forage](https://github.com/orgs/pepperlink/packages/container/package/forage) — 1.4.3, 1.4.2, 1.3.1, 1.3.0 | No upstream releases/tags - weekly sha-check (forage.yml), sha-tagged builds. |
| `opencode` | [anomalyco/opencode](https://github.com/anomalyco/opencode) | `v2.6.6` (2026-12-20) | [ghcr.io/pepperlink/opencode](https://github.com/orgs/pepperlink/packages/container/package/opencode) — 1.19.3, 1.19.0, sha-733b2c6, 1.19 | Derived, not source-built: the upstream image packages a prebuilt musl binary and ships NO git, so the coding harness could edit a worktree but never commit. This overlay starts from the upstream image and adds git. Keep the caller's UPSTREAM_TAG build-arg (drop the leading 'v') in step with `version` — Renovate bumps the pin, the build-arg is manual. |
| `honcho-mcp` | [plastic-labs/honcho](https://github.com/plastic-labs/honcho) | `hermes-plugin-honcho-v1.3.2` (2026-12-18) | [ghcr.io/pepperlink/honcho-mcp](https://github.com/orgs/pepperlink/packages/container/package/honcho-mcp) — 3.6.2, sha-e212fee, 3.6, 3 | Upstream ships mcp/Dockerfile but no published image; overlay adjusts COPY paths for repo-root build context. Keep pin in step with the API image tag in pepperlink/home. |
<!-- status:end -->

## How it works

- `.github/workflows/<app>.yml` — one caller per app: a manual "Run workflow" button (forage keeps a light weekly sha-check).
- `.github/workflows/build.yml` — the shared engine: resolve version (pin in `images.json` →
  latest release → latest tag → default branch) → **skip if that version is already built** →
  checkout upstream → optional overlay from `images/<app>/overlay/` → buildx (amd64 by default) →
  push `:<version>`, `:major.minor`, `:major` (when semver), `:sha-<short>`, `:latest` — with OCI labels.
- **Renovate** (`renovate.json`) watches the upstreams and opens a PR bumping the `version` pin in
  `images.json` — automerged for minor/patch/pin; majors gated behind the dependency dashboard.
  The merged bump lands on `main`, and the push trigger below rebuilds exactly that app.
- `.github/workflows/build-all.yml` — runs on pushes that touch `images.json` (and manually): rebuilds whatever pin moved.
- `.github/workflows/status.yml` — weekly refresh of the table above (upstream release dates).
- `images.json` — inventory + version pins; drives builds and the README table.
- `scripts/update_status.py` — regenerates the table.

## Adding a new image

See **[docs/adding-an-image.md](docs/adding-an-image.md)** for the full walkthrough (preflight,
inventory entry, caller, first build, overlays, versioning). Short version:

1. Add an entry to `images.json` (include a `version` pin when the upstream has tags, so Renovate can track it).
2. Add `.github/workflows/<app>.yml` (copy an existing caller, adjust `app`/`upstream`).
3. Push to `main` — the `build-all` trigger builds it (or run it manually).

### Versioning

Pins follow the upstream tags (Renovate-managed). For upstreams with no tags yet (e.g. forage),
builds get an interim version `0.<commit-date>-<sha7>` (e.g. `0.20260915-93920b3`) until upstream
starts versioning — the pin flow then takes over automatically.

### ARM builds (optional)

We build **amd64 only** by default — arm64 builds run under emulation (slow) and burn a lot of
CI minutes, so they're opt-in. To build multi-arch for an app:

- uncomment the `platforms:` line in that app's caller (`.github/workflows/<app>.yml`), or
- invoke `build.yml` with `platforms: linux/amd64,linux/arm64` (e.g. from `build-all` or another
  workflow).

## Migration log

- 2026-09-15 — Renovate wiring: version pins + auto-PRs (automerge minor/patch/pin; majors gated);
  weekly crons retired except forage's sha-check; builds trigger on pin merges via `build-all`.
- 2026-09-15 — repo created; callers for master-fetch, donsetch, forage.
  Replaces per-fork build workflows and `ghcr.io/cathelijne/*` images. (searcharr dropped — replaced
  by Seerr; backdroppr dropped — upstream archived; forks being deleted.) Fork cleanup handled separately.
