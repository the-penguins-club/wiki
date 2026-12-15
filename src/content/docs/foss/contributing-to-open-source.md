---
title: Contributing to Open Source
description: How to find a project, make your first contribution (code or not), write a good bug report and handle code review.
sidebar:
  order: 3
---

Open source projects are built by people like you. You do not need to be an expert programmer to help. This page walks through finding a project, the different ways to contribute, and what to expect when you send your first change.

## Finding a project

The best project to contribute to is **one you already use**. You know what it does, you have noticed its rough edges, and you care about it.

Other ways to find something:

- Look for issues labelled **`good first issue`** or **`help wanted`**. On GitHub you can search across all projects with `label:"good first issue"` in the issue search. GitLab, Codeberg and other forges have similar labels.
- Check the tools in your daily workflow: your distro, your editor, your terminal, a library you import.
- Start small. A short project with active maintainers is easier than a giant one where your pull request may wait months.

Signs a project is friendly to newcomers:

- Recent commits and replies on issues.
- A `CONTRIBUTING.md` file and a code of conduct.
- Maintainers who answer questions politely.

## Read before you start

Before writing anything, read these files in the repository:

- **`README.md`**: what the project is and how to build it.
- **`CONTRIBUTING.md`**: how the project wants contributions. It may cover code style, how to run tests, commit message format, whether to open an issue first, and whether you need to sign a CLA (Contributor License Agreement) or add a `Signed-off-by` line to your commits.
- **Code of conduct** (often `CODE_OF_CONDUCT.md`): the rules for how people treat each other in the project. Follow it.
- **The license**: your contribution will be released under it. See [Open Source Licenses](/foss/licenses/).

:::tip[Ask before big changes]
For anything larger than a small fix, open an issue or comment on an existing one first. Ask if the maintainers want the change and if anyone is already working on it. This saves you from spending a week on something that will not be merged.
:::

## Contributions that are not code

Many projects need these more than they need code:

- **Documentation.** Fix typos, unclear steps and outdated screenshots. Write the guide you wish had existed when you started.
- **Translation.** Many projects use platforms like Weblate to translate their interface into other languages.
- **Bug reports.** A clear, reproducible bug report is a real contribution.
- **Testing.** Try beta releases or pull requests and report what works and what breaks.
- **Triage.** Help sort issues: check whether old bugs still happen, find duplicates, ask reporters for missing details.
- **Answering questions** in forums, chat rooms or discussion boards.
- **Design and accessibility.** Icons, user interface feedback, checking that the app works with a screen reader.

## Writing a good bug report

A good bug report lets a maintainer reproduce the problem on their own machine. Before you file, search existing issues to avoid a duplicate, and check that the bug still happens on the latest version.

Include:

1. **A short, specific title.** "Crash when opening a PNG larger than 4 GB" is better than "App broken".
2. **Steps to reproduce**, numbered, starting from a fresh start of the app.
3. **What you expected** to happen.
4. **What actually happened**, including the exact error message.
5. **Your environment**: app version, OS and version (for example Fedora 43, Ubuntu 24.04), and how you installed it (distro package, Flatpak, built from source).
6. **Logs or screenshots** if they help. Paste text as text in a code block, not as a picture.

:::caution
Check logs and screenshots for passwords, tokens, email addresses and other private data before you post them. Issue trackers are public.
:::

If you think you found a **security vulnerability**, do not open a public issue. Look for a `SECURITY.md` file or a security contact and report it privately.

## The code contribution flow

Most projects on GitHub, GitLab and Codeberg use the same basic flow:

1. **Fork** the repository: make your own copy of it on the forge.
2. **Clone** your fork to your computer.
3. **Create a branch** for your change, for example `fix-typo-in-install-docs`.
4. **Make your change** and run the project's tests.
5. **Commit** with a clear message that explains what changed and why.
6. **Push** the branch to your fork.
7. **Open a pull request** (PR; GitLab calls it a merge request) against the original project. Describe what you changed, why, and how you tested it. Link the issue it fixes.

The commands for each step are in [Git Basics](/dev-tools/git-basics/). To push to GitHub without typing a password, set up [SSH keys for Git](/dev-tools/ssh-keys-for-git/).

Tips:

- Keep each pull request **small and focused** on one thing. Small PRs get reviewed faster.
- Follow the project's code style, even if you prefer another.
- Do not mix unrelated changes, such as reformatting a whole file while fixing one bug.

## Handling review

After you open a pull request, a maintainer will review it. They may ask for changes. This is normal and does not mean your work is bad.

- **Be patient.** Many maintainers are volunteers. Waiting a week or more is common. A polite reminder after a couple of weeks is fine.
- **Do not take it personally.** Review comments are about the code, not about you.
- **Respond to every comment.** Either make the change or explain politely why you think it should stay as it is.
- **Push fixes to the same branch.** The pull request updates automatically. Some projects ask you to squash (combine) commits at the end; follow what they ask.
- **Ask if you are unsure.** "I'm not sure what you mean here, could you give an example?" is a perfectly good reply.
- **Accept a "no" gracefully.** Sometimes a change does not fit the project's plans. You still learned something, and you can keep the change in your fork.

Once it is merged, congratulations: you are an open source contributor.

## See also

- [Git Basics](/dev-tools/git-basics/)
- [Open Source Licenses](/foss/licenses/)
- [Free and Open Source Software (FOSS)](/foss/)
