# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) configuration presets for the
[`sambaenergies`](https://github.com/sambaenergies) organization.

## Usage

Each repository extends the org preset from its own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sambaenergies/renovate-config"]
}
```

`github>sambaenergies/renovate-config` resolves to [`default.json`](default.json)
on this repo's default branch (Renovate's convention for the unnamed default
preset). Repositories can add their own rules on top of the preset.

## Rollout (org switch from Dependabot → Renovate)

1. Install the **Renovate** GitHub App on the `sambaenergies` org (grant it this
   repo plus the repos to manage).
2. Let Renovate open its onboarding PR (or add the `renovate.json` above) in
   each managed repo.
3. Remove each repo's `.github/dependabot.yml` **version-update** config.
   Dependabot **security** alerts/updates stay on (they are a repo security
   setting, independent of Renovate).
