# renovate-config

The [Renovate](https://docs.renovatebot.com/) config that tanem's repositories share. Each repository points here and adds only what it alone needs.

## Use it

In a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>tanem/renovate-config"]
}
```

Published npm libraries add the second preset, after the first:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>tanem/renovate-config",
    "github>tanem/renovate-config:library"
  ]
}
```

A repository's own rules apply last. To override a shared rule, add a `packageRules` entry, because a top-level option does not override one. A change merged to `main` here reaches every repository on its next Renovate run.

Automatic merging relies on the repository's own checks, so a repository needs CI on pull requests before it uses this.

## What it does

`default.json`, for every repository:

| Rule | Why |
| --- | --- |
| Starts from `config:recommended` | Renovate's own defaults, including the dependency dashboard. |
| Pins GitHub Actions to a commit SHA | A tag can be moved to different code. A SHA cannot. |
| Waits three days after a release | Most malicious releases are caught sooner. |
| Does not insist on a release date for digest, lock file, pin, replacement and rollback updates | Renovate has no date for them when it merges, so they would stay pending forever. A digest still waits while its tag is too new, and Renovate asks npm for the three-day limit when it refreshes a lock file. Cargo and uv get no limit. |
| Raises security updates at once, and lets them past `min-release-age` in `.npmrc` | A fix should not wait three days. |
| Checks the OSV database, and lists known vulnerabilities on the dashboard | It covers direct dependencies that GitHub's alerts may miss. |
| Refreshes lock files weekly | Indirect dependencies get updated too. |
| Rebases pull requests that fall behind | Checks run against the current base branch. |
| Merges digest, patch and minor updates once checks pass | They are low risk. This includes `0.x` minors. Majors and lock file refreshes wait for review. |
| Holds TypeScript below 7 | `typescript-eslint` still needs TypeScript 6 or older. Remove the rule once the `typescript` peer dependency range of its latest release includes 7. |

`library.json`, for published npm libraries:

| Rule | Why |
| --- | --- |
| Pins development dependencies, keeps ranges for the rest | Consumers need ranges. |
| Raises the range of a runtime dependency on every update | Consumers get the fix too. |
| Labels pull requests `internal`, runtime updates `bug`, and runtime majors `breaking` | The labels describe what a release means for consumers. |
| Merges lock file and pin updates once checks pass | Each library sets `min-release-age` in `.npmrc`, so npm checks the age itself. |
| Turns off semantic commit prefixes | The libraries do not use them. |

## Node version

Use Node 26 everywhere. Each repository that uses Node sets an exact version in `.nvmrc`, for example `26.15.1`.

Renovate then merges patch and minor updates within 26, and proposes the next major only once it is LTS. This is how Renovate treats `.nvmrc` by default, so there is no rule for it here. It needs an exact version: `26` or `lts/*` gets no patch or minor updates.
