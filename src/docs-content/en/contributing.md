---
title: "Contributing to Easydict"
---

## How to contribute

Search existing issues first. For bugs, include your version, steps to reproduce the problem, and logs. For suggestions, describe when you would use the feature and what you expect it to do.

## Become a maintainer

Developers, product managers, UI/UX designers, and regular users are welcome to help maintain Easydict. You can follow up on issues, try features in pull requests, discuss priorities, and help decide which changes to merge. None of these tasks require coding.

We often use AI agents to analyze issues, review pull requests, and verify changes. Familiarity with these workflows helps.

Start by joining a discussion on an issue or pull request, helping other users, or submitting a patch. Once we’ve worked together, mention @tisfeng in the [maintainer recruitment thread](https://github.com/tisfeng/Easydict/issues/1475) if you’d like to join.

You’ll gain experience maintaining an established open source project. Active maintainers may also qualify for open source benefits such as GitHub Copilot Pro or ChatGPT Pro with Codex.

## Contributions and credit

A detailed issue is a valuable contribution. Steps that reproduce a bug, a real use case, or a promising solution can help even if you’re unfamiliar with the code.

If your report helps us identify and fix a problem or we implement your suggestion, we’ll invite you to co-author the relevant commit, even if you wrote no code.

Sometimes a different implementation fits the existing design better. We’ll explain why and what comes next. If we use your substantive contribution, we’ll offer credit even if the original pull request isn’t merged.

Credit is optional. You can use your GitHub `noreply` address when confirming. Keep private email addresses out of public discussions.

## Code contributions

We welcome well-tested pull requests. If you’re still learning the project, the technologies involved, or how to develop with AI agents, a detailed issue is enough. Maintainers and automated agents follow up on confirmed bugs and requests that fit the project.

- Discuss the goal and approach before coding. Read [AGENTS.md](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/AGENTS.md) and the relevant module designs.
- Be prepared to explain each change, debug independently, verify the behavior, and address feedback.
- Keep changes focused. Leave out unrelated edits, local configuration, secrets, and user data.
- We may close pull requests that lack verification, have significant design flaws, add unnecessary complexity, or require extensive rework.

## Working with a coding agent

Contributors are responsible for understanding and verifying the resulting code, matching the project's architecture and requirements, and removing unsupported assumptions or unrelated changes.

Shared skills such as `review`, `review-pr`, `submit-pr`, `git-commit`, and `worktree-rebase-merge` are maintained in [tisfeng/skills](https://github.com/tisfeng/skills). Follow the upstream instructions for those skills and AGENTS.md for project-specific rules.

## Build the app

Easydict uses Swift Package Manager. We recommend Xcode 27 on an Apple silicon Mac running macOS Tahoe 26.6 or later. In Xcode 26.6, `actool` fails when compiling the app icon.

1. Clone the repository and check out `dev`.
2. Open `Easydict.xcodeproj` in Xcode. Wait for dependencies to resolve using the project’s `Package.resolved`, then select the `Easydict` scheme and build and run.
3. If you often debug text selection or OCR, use local Apple Development signing to avoid permission resets after ad hoc builds. Run `./BuildTools/setup-team.sh` with an optional Team ID, `--adhoc`, or `--uninstall`.

Check the current behavior, call sites, and architectural boundaries before editing.

## Open a pull request

- When submitting through an agent, verify the contributor’s identity and complete the [required confirmations](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/docs/agents/submit-pr.md).
- Use `dev` as the default base unless a maintainer specifies another branch. Open the pull request from a dedicated branch.
- Follow the [branch naming conventions](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/.agents/skills/git-commit/references/branch-naming.md). Use Angular-style commit messages and keep each commit focused.
- Link relevant issues in the pull request template. Avoid automatic closing keywords and closing links in the Development sidebar.
- Describe the purpose, main changes, scope, and verification. Attach screenshots or recordings for UI changes, and update relevant tests and user docs when behavior changes.

## Review and verify your changes

Review the final diff and test changes in the app before opening a pull request. Cover the reported problem, the normal workflow, and relevant edge cases. Automated checks and agent reviews complement testing in the app. For documentation-only or static changes, verify the affected links, formatting, or configuration. Report the environment, steps, results, and any coverage gaps.

Easydict uses automated reviews for GitHub pull requests. Once a pull request enters review, Codex can review it against [AGENTS.md](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/AGENTS.md); you can also request [`@codex review`](https://learn.chatgpt.com/docs/third-party/github). Address actionable feedback, explain unsupported findings, and check for conflicts and unresolved comments before asking for another review. Automated review does not replace maintainer judgment.

## Review timing

The project has limited maintainer time, so manual reviews have no fixed turnaround. Focused fixes, changes supported by evidence and verification, and pull requests with clear review discussions are easier to assess. Continue improving and verifying the pull request while waiting. Maintainers make the final decision based on product direction, compatibility, and maintenance cost.

## More resources

- [Localization guide](/docs/localization/)
- [Product and technical design](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/docs/design-docs/README.md)
- [Build and testing](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/docs/agents/build-and-test.md)
- [Coding guidelines](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/docs/agents/coding-guidelines.md)
- [Agent instructions](https://github.com/tisfeng/Easydict/blob/93d8984f4f626001cba37ccfa9f890de0189e80f/AGENTS.md)
