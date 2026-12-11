## Dependabot Triage Canvas

A GitHub Copilot app canvas for managing and triaging Dependabot alerts.

![Dependabot Triage Canvas](./assets/preview.png)

## Features

- Show all currently open Dependabot alerts
- Alerts are grouped by the dependency they affect
- Combine alerts for the same dependency into a single PR
- Provides quick actions to update or ignore dependencies
- Supports filtering and sorting of alerts based on severity and status
- Show if a PR is related to a security alert
- Start a session from an alert in Copilot for additional analysis
- Open a Dependabot PR in a new Copilot app session

## Getting Started

To get started with the Dependabot Triage Canvas, follow these steps:

1. Open **Customise** in the Copilot app and navigate to plugins.
2. Search for "Dependabot Triage Canvas" under **Awesome Copilot** and enable the plugin.
3. Once enabled, you can access the canvas from the Copilot app interface.

## Releases

Pushing a stable version tag (`vMAJOR.MINOR.PATCH`, for example `v1.0.1`) runs the
[release workflow](.github/workflows/release.yml). It checks that the tag matches
the version in `plugin.json`, then publishes a GitHub Release with generated
release notes and GitHub's automatic source archives. No separate build or
packaged asset is produced.

1. Update `version` in the root `plugin.json` and merge the change to `main`.
   The extension's `schemaVersion` is unrelated and should not be changed for a release.
2. From a clean checkout, update `main` and tag the intended release commit:

   ```sh
   git switch main
   git pull --ff-only origin main
   git tag -a v1.0.1 -m "Release v1.0.1"
   git push origin v1.0.1
   ```

   Replace `1.0.1` with the exact manifest version. Review the checked-out commit
   before tagging; creating the tag locally does not publish a release.
3. Check the **Release** run in the repository's **Actions** tab, then find the
   published release in **Releases**. Approve the waiting `awesome-copilot`
   deployment to open the listing-update PR described below.

You need permission to push the tag, and repository rules must allow that push.
Publishing the release uses GitHub Actions' built-in token. The subsequent
listing-update job requires approval and the separate PAT configured below.
Prereleases, build metadata, and version components with leading zeroes are not
supported. A `v*` tag with an invalid format or mismatched manifest fails before
publication; inspect the workflow error and use a new matching version/tag on
the corrected commit. Do not move or reuse published tags. Rerunning a workflow
for an existing release fails rather than overwriting it.

The validation job exposes the released `version` and full tagged commit `sha`
as job outputs for the listing update and future automation.

### Awesome Copilot listing updates

After each release, the `awesome-copilot-pr` job waits for approval through the
`awesome-copilot` GitHub Actions environment. Once approved, it creates
`dependabot-triage-v<version>` from `github/awesome-copilot`'s current `main`,
updates only this plugin's version and pinned source in `plugins/external.json`,
runs `npm ci` and `npm run build`, and pushes all resulting changes to the fork.
It opens a PR against `github/awesome-copilot` and writes the URL to the job
summary. Reruns safely replace the same fork branch using a force-with-lease
check; if a PR (open, closed, or merged) already exists for that branch, its URL
is reported instead of creating another. The PR still needs upstream review and
merge; approving this job does not merge it.

Complete this setup **before pushing a release tag**:

1. Create a true GitHub fork of [github/awesome-copilot](https://github.com/github/awesome-copilot)
   as `aaronpowell/awesome-copilot` using GitHub's **Fork** button. If that name is
   occupied by an independent copy, back up any unique work and rename or remove
   that copy yourself before forking. Confirm the new repository shows
   **forked from github/awesome-copilot** and has a `main` branch. Merely pushing a
   clone to a new repository does not establish the fork relationship needed for PRs.
   The workflow's `AWESOME_COPILOT_FORK` value selects this fork.
2. In your GitHub account, open **Settings > Developer settings > Personal access
   tokens > Tokens (classic) > Generate new token (classic)**. Create a token
   with the **public_repo** scope, choose an expiration, and copy it securely.
   Its owner must be able to push to the fork and open PRs against the public
   upstream repository. Renew it before expiration; do not commit it to source.
3. In **this plugin repository**, open **Settings > Environments > New
   environment** and create `awesome-copilot`. Add the token as an
   **environment secret** named `AWESOME_COPILOT_PAT`, not as a workflow value
   or a secret in the fork.
4. On that environment, enable **Required reviewers**, select the people or team
   allowed to approve listing updates, and save the protection rules. Allow
   deployments from the release tags (`v*`) if deployment restrictions are set.
   Without required reviewers, declaring an environment alone does not pause
   the job. Choose the **Prevent self-review** setting to suit your reviewers;
   enabling it requires someone other than the release initiator to approve.
5. After a release, use **Review deployments** on the Actions run to approve the
   `awesome-copilot` environment. Until approval, the listing-update job cannot
   access its PAT or run. Rejecting or failing this job does not undo the already
   published release. To retry just the listing update, rerun failed jobs rather
   than all jobs (the release already exists).

Required reviewers must be available for your repository's visibility and
GitHub plan. Configure and verify the protection rule before relying on manual
approval. The PAT is passed only to checkout, push, and PR steps; checkout
credentials are not persisted, and dependency/build steps do not receive it.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.