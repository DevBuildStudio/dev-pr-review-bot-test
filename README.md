# DevBuildStudio Bot test repository

Isolated fixtures for [dev-pr-review-bot](https://github.com/DevBuildStudio/dev-pr-review-bot), using the registered [devbuildstudio-bot](https://github.com/apps/devbuildstudio-bot) GitHub App.

## Setup
1. Install the App on this repository.
2. In repository Settings > Secrets and variables > Actions, add the App's downloaded private key as the repository secret `APP_PRIVATE_KEY`. Do not commit the key or share it in chat.
3. The repository Actions variable `APP_ID` identifies the App.
4. Leave the App webhook inactive for this workflow-only pilot.
5. Grant the App Contents: Read, Pull requests: Read and write, and Issues: Write. Approve any permission updates on the installed App before running reviews.

The workflow runs a pinned revision of the bot on GitHub Actions. It does not check out or execute PR code. No LLM key or webhook server is needed.

## Acceptance scenarios
- Add `if (true)` on a changed line in `src/cart.js`: the App should report `no-constant-condition` at that line.
- Existing issues in unchanged `src/legacy.js` must not appear.
- A clean change should produce zero findings.
- Re-running the same PR review should update the existing summary instead of duplicating it.
- The comment author must be `devbuildstudio-bot[bot]`, not the workflow actor or `github-actions[bot]`.

The current bot posts a PR summary table; native inline threads are a later step.

## Native email notifications
Subscribe to the test PR and enable email notifications for participating/watching activity in [GitHub notification settings](https://github.com/settings/notifications). GitHub sends the notification for the App's comment. This is not a custom sender email service. Actual delivery must be confirmed by the recipient; comment updates do not guarantee another email.
