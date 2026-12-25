# Security

## Data and secrets

- The repository is public and carries no personal data: no personal images, contact details, bank account details, pay codes or personal domains, and no machine names or paths.
- Contributing and testing need no credentials. (.github/CONTRIBUTING.md)
- Workflow secrets, by name only: `ANALYTICS_TOKEN`, `PERSONAL_WEB_DISPATCH_TOKEN`, and the built-in `GITHUB_TOKEN`. (.github/workflows)
- The npm package excludes scripts, tests, build output, CI files and any `.env` file, and includes all assets and notices. (scripts/check-package.mjs)

## Third-party rights

- Brand marks under `assets/` are not covered by MIT and must not be modified. Keep provenance and notices with copied assets. (LICENSE, docs/THIRD_PARTY_NOTICES.md, skills/icons-pro-max/SKILL.md)

## What an agent must never do

- Read or import payment codes or account details from any original application. (skills/icons-pro-max/SKILL.md)
- Discard unrelated changes or stage files beyond the intended ones. (AGENTS.md)
- Move a published tag or overwrite public release assets; fix mistakes with a new patch version. (.github/CONTRIBUTING.md)
- Store an npm token.

## Release rules

- Merge only after all CI jobs pass, then tag the merged commit on `main`. The publish workflow refuses a tag and version mismatch and commits not on `main`. (.github/CONTRIBUTING.md)
- Publish to npm through trusted publishing (OIDC) with no `--provenance` flag; the first version of a new package name is published by the owner.
- Releases ship archives with third-party notices and checksums. (.github/CONTRIBUTING.md)

## Not decided yet

- A private vulnerability reporting channel.

See also `.github/CONTRIBUTING.md` and `LICENSE`.
