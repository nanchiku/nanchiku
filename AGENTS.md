# Repository guidelines

`README.md` on `main` is the live GitHub profile. Preview the rendered Markdown and check links before publishing.

## Branches and pull requests

- Branch from the latest `develop`. Use `feat/<topic>` for new content or features and `hotfix/<topic>` for urgent fixes.
- Open a pull request into `develop` for either branch type. Keep the PR focused and wait for required checks to pass.
- Reserve `main` for tagged releases. Do not push directly to `main`.

## Tagged releases

1. Tag the reviewed commit on `develop` with an annotated version tag, e.g. `git tag -a v1.2.0 <commit-sha> -m "Release v1.2.0"`. Push that tag to `origin`.
2. Create `release/v1.2.0` from the tag and push the branch. Open a PR from that branch into `main` so later changes to `develop` stay out of the release.
3. Once checks pass, merge the PR. Verify that the published tree matches the tag and check the rendered profile. Sync `main` back into `develop` through a PR if needed.

Use a new tag for corrections. Never move a published tag.
