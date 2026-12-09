# Releasing an RGX addon

Every RGX addon ships the same way: GitLab validates and mirrors, GitHub builds the release, CurseForge packages
the tag itself. Each addon owns its own pipeline files (a shared reusable workflow was tried and dropped: a
reusable workflow cannot set job permissions and has no `inputs` context on a push trigger), so this page is
the single source for that flow and the files to copy are in [`docs/release-templates/`](release-templates/).

```
GitLab MR -> green pipeline -> merge -> tag vX.Y.Z on GitLab -> mirror to GitHub -> GitHub workflow builds the
                                                                  GitHub Release, uploads to the stores
                                                                  (CurseForge, WoWInterface, Wago) + Discord card
```

## 1. Files an addon repo needs

| File | From | Purpose |
|---|---|---|
| `.gitlab-ci.yml` | [`release-templates/gitlab-ci.yml`](release-templates/gitlab-ci.yml) | Includes the framework's shared pipeline and names the GitHub mirror repository |
| `.github/workflows/release.yml` | [`release-templates/github-release.yml`](release-templates/github-release.yml) | Checks the tag against the TOC, extracts the changelog, packages with the in-house `tools/release/packager.mjs`, publishes through `publish-release.mjs` and `publish-wowinterface.mjs`, creates the GitHub Release and posts the Discord card |
| `tools/release/packager.mjs`, `publish-release.mjs`, `publish-wowinterface.mjs` | an existing RGX addon (identical copies) | Deterministic package build and store uploads; no third-party packager |
| `.pkgmeta` | [`release-templates/.pkgmeta`](release-templates/.pkgmeta) | Keeps `tests`, `tools`, `docs`, `README.md` and CI files out of the player package |
| `docs/CHANGES.md` | your notes | Newest release first, each as `## vX.Y.Z - date` |
| `docs/changelogs/<version>.md` | your notes | Release notes for that version (without the `v`); preferred by the GitHub workflow |

Replace `{{ADDON}}` (the TOC / folder name, e.g. `RGXProfessions`) everywhere. The workflow reads the version
from `{{ADDON}}.toc`, so the tag and the TOC `## Version:` must match or the run fails on purpose. Its Discord
card is titled `RGX | <Addon> <version>`.

## 2. TOC fields the release reads

```
## Version: vX.Y.Z
## X-Curse-Project-ID: <CurseForge project id>
## X-Wago-ID: <Wago project id>            (optional)
## RequiredDeps: RGX-Framework
## X-RGX-Framework-MinVersion: <lowest framework version the addon works with>
```

`X-Curse-Project-ID` lets the CurseForge packager and the in-game tooling find the project; `X-Wago-ID` is only
needed when Wago publishing is on. The GitHub workflow passes `CF_API_KEY`, `WOWI_API_TOKEN` and `WAGO_API_TOKEN` from repository secrets, so the packager uploads each tag to CurseForge, WoWInterface and Wago itself. Set the CurseForge project's **Automatic Packaging** to "No automatic packaging", or CurseForge builds the same tag a second time.

## 3. One-time setup per addon

1. Create the store projects (CurseForge, Wago) in your account and put the IDs in the TOC. On the CurseForge
   project, set **Automatic Packaging** to "No automatic packaging" (the workflow uploads) and point Source at the GitHub repository.
2. GitHub repo `RGXMods/<Addon>`: add the secrets `CF_API_KEY`, `WOWI_API_TOKEN` and `DISCORD_WEBHOOK` (and `WAGO_API_TOKEN` if Wago publishing is
   wanted). The workflow already has `contents: write`, which the packager needs to create the release.
3. GitLab project: set the CI/CD variable `PUBLIC_MIRROR_ENABLED=true` (protected) and make sure the shared
   `GITHUB_MIRROR_TOKEN` is available. Until `PUBLIC_MIRROR_ENABLED` is `true`, nothing leaves GitLab.
4. Secrets never go in the repository. Two gates enforce it. The shared pipeline's `addon:secrets` job fails any
   pipeline whose tree holds a Discord webhook URL, a GitHub, GitLab or Slack token, an AWS key, a private key, or
   a CurseForge, Wago, WoWInterface, GitHub OAuth or mirror credential assigned a literal value, and
   GitHub secret scanning with push protection is on for every public repo in the organisation (private repos
   cannot use it, so the pipeline job is their only gate). Keep webhook URLs and tokens in repository secrets
   (`DISCORD_WEBHOOK`) and reference them as `${{ secrets.NAME }}`. A webhook is public the moment it is pushed:
   if one was ever committed, delete the webhook in Discord and create a new one. Put `secret-scan:allow` on a
   line to waive a deliberate example.

## 4. Cutting a release

1. Branch, change, add `docs/changelogs/<version>.md` and the `docs/CHANGES.md` entry, bump the TOC `## Version:`.
2. Open the merge request; wait for the pipeline to be green; merge.
3. **Wait until `main` actually contains the new version** (`git fetch && git show origin/main:<Addon>.toc`),
   then tag that commit: `git tag vX.Y.Z origin/main && git push origin vX.Y.Z`. Tagging before the merge lands
   points the tag at the previous version, and protected tags cannot be moved afterwards.
4. The shared pipeline mirrors the tag to GitHub; the release workflow packages the addon and publishes it.
5. Verify the GitHub Release, the CurseForge file (built by CurseForge from the same tag) and, if enabled, the Wago version.

## 5. Stable releases of the framework itself

The framework has its own in-house packager (`tools/release`). Its stable releases require the minimum
framework version declared by RGX-Hello (`X-RGX-Framework-MinVersion`) to equal the framework version being
published. Addons only need the steps above.

## 6. Checklist

- [ ] TOC `## Version:` bumped and equal to the tag
- [ ] `docs/CHANGES.md` and `docs/changelogs/<version>.md` written
- [ ] `X-RGX-Framework-MinVersion` raised if the addon now uses a newer framework API
- [ ] Pipeline green on the merge request and on `main` (including `addon:secrets`)
- [ ] Tag created from `origin/main` after the merge
- [ ] GitHub Release, CurseForge (and Wago) files verified
