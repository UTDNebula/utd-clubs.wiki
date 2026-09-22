# How to Contribute

Thank you for your interest in contributing to `utd-clubs`! This guide covers our development workflow, coding standards, and more. If you're a bit unsure what you're doing, feel free to ask for help on the [Nebula Labs Discord server](https://discord.utdnebula.com)!

If you need a refresher on how to use Git and/or GitHub, check out [Nebula's Git Workshop](https://github.com/UTDNebula/git-workshop).

## Find something to work on

You can find something cool to work on in these locations:

- [**Issues page**](https://github.com/UTDNebula/utd-clubs/issues) - The first place to look! We put every task here. You could even [create your own issue](https://github.com/UTDNebula/utd-clubs/issues/new/choose).
- [**Project board**](https://github.com/orgs/UTDNebula/projects/33/views/6) - Alternative view of the above page
- [**Recommended for Recruits**](https://github.com/UTDNebula/utd-clubs/issues/views/MDI0OlJlcG9zaXRvcnlTZWFyY2hTaG9ydGN1dDE2MTQ1) - Are you new? Find something easy to work on here!

Make sure the issue isn't already claimed or has a pull request that resolves it! Here's how you can check:

- Make sure the issue is **Open**, not **Closed**.
- Check the Assignees section at the top of the right sidebar. Make sure it says there's no one assigned, like so:

  ![Empty assignees section on a GitHub issue page](https://github.com/user-attachments/assets/d191860c-2e98-45ed-9f1e-92359bdf17fb)

- Check the Development section lower down in the right sidebar. Make sure it's empty and doesn't like any PRs that resolve the issue, like so:

  ![Empty development section on a GitHub issue page](https://github.com/user-attachments/assets/620e675d-e38a-4304-97f3-c39cc041fdab)

Once you find an issue, claim it by assigning it to yourself (click the "Assign yourself" button from above). Please also add a comment to the issue saying that you've claimed it! You can either work independently or collaborate on an issue.

**If an issue is confusing, let us know!** Ask a question on the issue's GitHub page, or send a message on our Discord, or ask in person during meetings.

## Create a branch

Nebula recruits and members should make their changes on a branch in the `utd-clubs` repository. External contributors should work off of a fork, as they do not have permission to make a branch.

> [!NOTE]
>
> When creating a branch, please follow our naming convention:
>
> ```bash
> <issue-number>-<short-description-of-issue>
> ```
>
> For example, `123-new-feature-name` is acceptable.

**Make sure you create a branch from the latest version of the `develop` branch!** _Always_ use the following terminal commands before creating a new branch:

```bash
git checkout develop
git pull
```

Then, you can create a branch using either [GitHub Desktop](https://github.com/apps/desktop) or the following terminal command:

```bash
git checkout -b '123-branch-name'
```

> [!TIP]
>
> GitHub can automatically create a branch for you that follows this naming convention. On the page for your issue, select "Create a branch" under the Development section in the right sidebar:
>
> ![Development section on a GitHub issue page](https://github.com/user-attachments/assets/620e675d-e38a-4304-97f3-c39cc041fdab)

## Make your changes

It's time to code!

Anytime you're at a good stopping point, make sure to stage your changes and create a commit:

```bash
git stage .
git commit -m "<scope>: <brief description of changes>"
```

Make sure you're _not_ committing to the `develop` branch. Running `git branch --show-current` in your terminal should show the branch name you used earlier.

> [!NOTE]
>
> When creating a commit, please follow our commit message convention:
>
> - Replace `<scope>` with the [system](Project-Structure.md#srcsystems-folder) or scope[^1] that you made your changes.
> - Replace `<brief description of changes>` with a short sentence that lists the > main changes of the commit.
>
> For example, `events: add event collaboration` and `docs: update FAQ page` are acceptable.

Don't forget to format and check your code periodically:

```bash
npm run format
npm run lint
npm run type:check
```

Discuss your progress frequently on Discord, on the GitHub issue, or during meetings. Avoid using AI to write code for your first contribution.

If you ever get stuck, feel free to ask. You can also create a draft pull request ([see below](#make-a-pull-request-pr)) so we can see your progress and help out!

## Push your branch to GitHub

Right now, your changes are only stored on your local machine. You need to push your commits to GitHub so other people can view them.

Before you push your changes, check your code one last time:

```bash
npm run format
npm run lint
npm run type:check
```

To push to GitHub, you can use [GitHub Desktop](https://github.com/apps/desktop) to do this easily or use the terminal:

```bash
# For the first time on each branch.
git push -u origin '123-branch-name'

# For subsequent pushes
git push
```

Make sure to replace `'123-branch-name'` with the branch name you used earlier! You can find the current branch name using: `git branch --show-current`

## Make a Pull Request (PR)

Once you've pushed your branch to GitHub, open the [pull request page](https://github.com/UTDNebula/utd-clubs/pulls) and create a PR. To create a pull request:

1. Click the "New pull request" button at the top right, which will open the compare page.
2. Select your branch from the list (under the "compare" dropdown), then click the green "Create pull request" button
3. Fill out the description, then press "Create pull request" one last time
   - If you're not finished with your changes, select "Create draft pull request" under the dropdown.

> [!TIP]
> If you're creating a PR right after pushing your branch, GitHub will often show this banner:
>
> ![GitHub banner says a branch had recent pushes](https://github.com/user-attachments/assets/d319ed84-6964-4090-9daa-399e29eba11a)
>
> If the branch name matches yours, then you can just click "Compare & pull request" then fill out the description.

Sometime during the next week, maintainers will review your PR and may provide suggestions before approving it. Don't take suggestions personally, we're just looking to help!

When your pull request is approved, it will be "merged," or accepted. Your changes will then be immediately visible on the [development version of UTD Clubs](https://dev.clubs.utdnebula.com). Whenever your project lead publishes a [release](https://github.com/UTDNebula/utd-clubs/releases), only then will your feature be visible on the main website.

In the meantime, you can find another issue to work on!

[^1]: For a list of **Systems**, see here: [Project Structure](Project-Structure.md#srcsystems-folder). As for **Scope**, this can include things like `docs`, `nebula-library`, `components`, `utils`, `styles`, `modules`, `server`, or any other scope you think is relevant.
