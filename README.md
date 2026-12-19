# renovate-config

Shared Renovate preset and the single self-hosted Renovate runner of `thomas-lg-lab`.

- `default.json`: the preset. A repository uses it with `"extends": ["github>thomas-lg-lab/renovate-config"]` and adds
  only what is its own (managers, groups, ignores, auto-merge policy, base branch).
- `.github/workflows/renovate.yml`: runs Renovate daily (a cron at 01:00 UTC, which GitHub starts some hours later) as the `thomas-lg-lab-renovate` GitHub App, with
  autodiscover. **Installing the App on a repository enrols it**; a repository without a `renovate.json` gets an
  onboarding PR extending this preset. Run it by hand from the Actions tab (dry run, log level, or a list of
  repositories).
- Secrets of this repository: `RENOVATE_CLIENT_ID`, `RENOVATE_APP_PRIVATE_KEY`, and `PUBLIC_READ_TOKEN`, a fine-grained
  token with public read-only access and no repository, for the actions of organisations whose IP allow list refuses
  the App token (aquasecurity).

New update PRs open on Mondays (Europe/Paris); the daily run picks up Dependency Dashboard checkboxes and
rebases.
