---
title: How to migrate from GitHub Desktop to Git commands as a technical writer
layout: default
---

# How to migrate from GitHub Desktop to Git commands as a technical writer

If you use GitHub Desktop for your docs-as-code workflow, you already know the core ideas: you clone a repository, work on a branch, commit your changes, and push them to GitHub. Many documentation teams expect writers to do the same work by using Git commands in a terminal. This article shows you how to move from GitHub Desktop to Git commands on Windows 11, one task at a time.

In this article, you follow the same workflow that a technical writer follows on a real documentation project:

1. Set up Git on your computer.
2. Create a folder for your documentation work.
3. Clone the repository that your development team gives you.
4. Create your own branch instead of working on `main`.
5. Open the branch in Visual Studio Code (VS Code).
6. Write your content in Markdown.
7. Commit and push your changes.
8. Create a pull request (PR).

> [!NOTE]
> This article is for Windows 11 only. All commands run in Windows PowerShell.

## Contents

- [How to migrate from GitHub Desktop to Git commands as a technical writer](#how-to-migrate-from-github-desktop-to-git-commands-as-a-technical-writer)
  - [Contents](#contents)
  - [Prerequisites](#prerequisites)
  - [Compare GitHub Desktop actions with Git commands](#compare-github-desktop-actions-with-git-commands)
  - [Set up Git on Windows 11](#set-up-git-on-windows-11)
    - [Open PowerShell](#open-powershell)
    - [Install Git for Windows](#install-git-for-windows)
    - [Verify the installation](#verify-the-installation)
    - [Configure your name and email address](#configure-your-name-and-email-address)
    - [Authenticate with GitHub](#authenticate-with-github)
  - [Create your documentation folder by using commands](#create-your-documentation-folder-by-using-commands)
  - [Clone the repository](#clone-the-repository)
  - [Create and switch to your own branch](#create-and-switch-to-your-own-branch)
    - [Branch naming conventions](#branch-naming-conventions)
  - [Open the branch in VS Code](#open-the-branch-in-vs-code)
  - [Write your content in Markdown](#write-your-content-in-markdown)
    - [Review your changes](#review-your-changes)
  - [Commit your changes](#commit-your-changes)
    - [Write a good commit message](#write-a-good-commit-message)
  - [Push your changes to GitHub](#push-your-changes-to-github)
  - [Create a pull request](#create-a-pull-request)
    - [Update your pull request](#update-your-pull-request)
    - [After the pull request is merged](#after-the-pull-request-is-merged)
  - [Get the HTML output after you push](#get-the-html-output-after-you-push)
  - [Git commands cheat sheet for technical writers](#git-commands-cheat-sheet-for-technical-writers)
  - [Conclusion](#conclusion)

## Prerequisites

Before you begin, make sure that you have the following items:

- A computer that runs Windows 11.
- A GitHub account.
- Access to the GitHub repository that your development team shares with you. The team gives you the repository URL and adds you as a collaborator or gives you write access.
- [VS Code](https://code.visualstudio.com/) installed on your computer.

This article uses the following repository as an example:

```
https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
```

Replace this URL with the URL of your own team's repository.

## Compare GitHub Desktop actions with Git commands

Every action that you perform in GitHub Desktop has a matching Git command. The following table shows the actions that technical writers use most often.

| Task | In GitHub Desktop | Git command |
|---|---|---|
| Copy a repository to your computer | **File** > **Clone repository** | `git clone <repository-url>` |
| Create a branch | **Current branch** > **New branch** | `git switch -c <branch-name>` |
| Switch to another branch | **Current branch** > select a branch | `git switch <branch-name>` |
| See which files changed | **Changes** tab | `git status` |
| See what changed inside a file | **Changes** tab > select a file | `git diff` |
| Save your changes locally | Enter a summary, and then select **Commit** | `git add` and `git commit -m "<message>"` |
| Send your commits to GitHub | **Push origin** | `git push` |
| Get the latest changes from GitHub | **Fetch origin** or **Pull origin** | `git pull` |
| See the commit history | **History** tab | `git log --oneline` |
| Open the project in a code editor | **Open in Visual Studio Code** | `code .` |

Here are the key terms that this article uses:

- **Repository**: A folder that contains your project files and the history of every change.
- **Clone**: A copy of a remote repository on your computer.
- **Branch**: An independent line of work in a repository. You make changes on a branch without affecting the `main` branch.
- **Commit**: A saved snapshot of your changes, with a message that describes them.
- **Push**: The action of sending your local commits to GitHub.
- **Pull request (PR)**: A request to merge the changes from your branch into another branch, usually `main`.

## Set up Git on Windows 11

In this section, you install Git, check the installation, and tell Git who you are.

### Open PowerShell

1. Select **Start**.
2. Enter **PowerShell**.
3. Select **Windows PowerShell**.

### Install Git for Windows

Run the following command to install Git by using the Windows Package Manager (winget):

```powershell
winget install --id Git.Git -e --source winget
```

After the installation finishes, close PowerShell, and then open it again so that PowerShell recognizes the `git` command.

> [!TIP]
> If you prefer a graphical installer, download Git for Windows from [git-scm.com](https://git-scm.com/download/win), and then run the installer.

### Verify the installation

Run the following command:

```powershell
git --version
```

The command returns the installed version of Git, for example:

```output
git version 2.47.0.windows.1
```

### Configure your name and email address

Git adds your name and email address to every commit that you make. Run the following commands, and replace the values with your own:

```powershell
git config --global user.name "Pankaj Sharma"
git config --global user.email "pankajsharmawriter@gmail.com"
```

To confirm your settings, run the following command:

```powershell
git config --global --list
```

> [!IMPORTANT]
> Use the same email address that's associated with your GitHub account so that GitHub links your commits to your profile.

### Authenticate with GitHub

Git for Windows includes Git Credential Manager. The first time that you push to GitHub, or clone a private repository, a browser window opens and asks you to sign in to GitHub. After you sign in, Git Credential Manager stores your credentials, and you don't need to sign in again for each command.

## Create your documentation folder by using commands

In GitHub Desktop, you choose a local path in a dialog box. With Git commands, you create the folder yourself. In this section, you create a folder named **MarkdownDocs** inside your **Documents** folder.

1. Go to your **Documents** folder:

   ```powershell
   cd "$HOME\Documents"
   ```

   > [!NOTE]
   > If OneDrive backs up your **Documents** folder, the path might be `$HOME\OneDrive\Documents`. To go to your **Documents** folder no matter where it's located, run `cd ([Environment]::GetFolderPath("MyDocuments"))`.

2. Create the **MarkdownDocs** folder:

   ```powershell
   mkdir MarkdownDocs
   ```

3. Go to the new folder:

   ```powershell
   cd MarkdownDocs
   ```

4. Confirm your current location:

   ```powershell
   pwd
   ```

   The command returns the full path, for example `C:\Users\<your-user-name>\Documents\MarkdownDocs`.

## Clone the repository

When you clone a repository, Git creates a new folder for the repository inside your current folder. Because you're in **MarkdownDocs**, the cloned repository is saved inside **MarkdownDocs**.

1. Run the following command, and replace the URL with the URL that your development team gave you:

   ```powershell
   git clone https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
   ```

2. Go to the cloned repository:

   ```powershell
   cd pankajsharmawriter.github.io
   ```

3. List the files in the repository:

   ```powershell
   dir
   ```

The full path to your repository is now `C:\Users\<your-user-name>\Documents\MarkdownDocs\pankajsharmawriter.github.io`.

> [!NOTE]
> In GitHub Desktop, a clone appears in the repository list automatically. With Git commands, you always need to go to the repository folder (`cd`) before you run other Git commands. Git commands work only inside a repository folder.

## Create and switch to your own branch

When you clone a repository, you start on the `main` branch. Don't make changes directly on `main`. Instead, create a branch for your work. A branch keeps your edits separate until a reviewer approves them.

1. Check which branch you're on:

   ```powershell
   git status
   ```

   The first line of the output shows the current branch, for example `On branch main`.

2. Create a branch and switch to it in one step:

   ```powershell
   git switch -c docs/git-migration-article
   ```

   The command returns the following message:

   ```output
   Switched to a new branch 'docs/git-migration-article'
   ```

3. Confirm the branch:

   ```powershell
   git branch
   ```

   An asterisk (`*`) appears next to the branch that you're on.

### Branch naming conventions

Use short, lowercase names with hyphens, and add a prefix that describes the type of work. For example:

- `docs/git-migration-article`
- `docs/update-install-guide`
- `fix/broken-links`

Ask your team whether they use a specific naming convention.

## Open the branch in VS Code

VS Code doesn't open a branch directly. It opens a folder, and the folder shows whichever branch is currently checked out. So the order of your steps matters: switch to your branch first, and then open VS Code from the repository folder.

1. In PowerShell, make sure that you're inside the repository folder and on your new branch:

   ```powershell
   git branch
   ```

   Verify that the asterisk (`*`) appears next to `docs/git-migration-article`.

2. Open the current folder in VS Code:

   ```powershell
   code .
   ```

   The period (`.`) means the current folder.

3. In VS Code, look at the lower-left corner of the status bar. It shows the name of the active branch, `docs/git-migration-article`. If it shows `main`, you opened the repository before you switched branches. Run `git switch docs/git-migration-article` in the VS Code terminal (**Terminal** > **New Terminal**) to fix it.

> [!TIP]
> If `code .` isn't recognized, reinstall VS Code, and make sure that **Add to PATH** is selected during setup. Then close and reopen PowerShell.

## Write your content in Markdown

Now you can create or edit content. VS Code shows every file that you change in the **Source Control** view, the same way that the **Changes** tab works in GitHub Desktop.

1. Create a new Markdown file. In PowerShell, run:

   ```powershell
   New-Item -ItemType File -Name "git-migration-article.md"
   ```

   Or, in VS Code, select **New File** in the **Explorer** pane.

2. Open the file, and then write your content:

   ```powershell
   code git-migration-article.md
   ```

3. To preview your Markdown, press **Ctrl**+**Shift**+**V**. To open the preview next to your file, press **Ctrl**+**K**, and then press **V**.

4. Save your file by pressing **Ctrl**+**S**.

### Review your changes

Before you commit, review what changed. Run the following commands in PowerShell:

```powershell
git status
```

The command lists new, modified, and deleted files. To see the exact lines that changed in files that Git already tracks, run:

```powershell
git diff
```

> [!NOTE]
> The `git diff` command doesn't show new files that Git doesn't track yet. Use `git status` to confirm that Git sees your new file.

## Commit your changes

A commit saves a snapshot of your work on your computer. In GitHub Desktop, you select files and then select **Commit**. With Git commands, you perform two steps: stage your files, and then commit them.

1. Stage your file:

   ```powershell
   git add git-migration-article.md
   ```

   To stage all changed files, run `git add .` instead.

2. Commit your changes with a clear message:

   ```powershell
   git commit -m "Add article on migrating from GitHub Desktop to Git commands"
   ```

3. Review your commit history:

   ```powershell
   git log --oneline
   ```

   Your new commit appears at the top of the list.

### Write a good commit message

- Start with a verb in the imperative mood, such as "Add," "Update," or "Fix."
- Keep the message under 72 characters.
- Describe what changed and why, not how.

## Push your changes to GitHub

Your commit exists only on your computer until you push it. The first time that you push a new branch, you must tell Git where to send it.

1. Push your branch to GitHub:

   ```powershell
   git push -u origin docs/git-migration-article
   ```

   If a browser window opens, sign in to GitHub.

2. Confirm that the push succeeded. The output ends with a message similar to the following one:

   ```output
   branch 'docs/git-migration-article' set up to track 'origin/docs/git-migration-article'.
   ```

3. In your browser, go to your repository on GitHub. Select the branch dropdown list, and verify that your branch appears in the list.

> [!NOTE]
> The `-u` option links your local branch to the branch on GitHub. After the first push, you can run `git push` without any extra options.

## Create a pull request

A pull request asks your team to review your changes and merge them into `main`. You create a pull request on GitHub, not in PowerShell.

1. In your browser, go to your repository on GitHub:

   ```
   https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
   ```

2. Select **Compare & pull request**. This banner appears at the top of the repository page after you push a branch.

   If you don't see the banner, select the **Pull requests** tab, and then select **New pull request**.

3. Choose your branches:
   - For **base**, select `main`.
   - For **compare**, select `docs/git-migration-article`.

4. In the **Add a title** box, enter a short title that describes your change. For example: `Add article on migrating from GitHub Desktop to Git commands`.

5. In the **Add a description** box, describe what you changed, why you changed it, and anything that the reviewer needs to check.

6. (Optional) In the right pane, select **Reviewers** to request a review from a teammate. You can also add labels or assignees.

7. Select **Create pull request**.

> [!TIP]
> To open a pull request that isn't ready for review, select the arrow next to **Create pull request**, and then select **Create draft pull request**.

### Update your pull request

If a reviewer asks for changes, make the edits on the same branch in VS Code, and then run the following commands:

```powershell
git add .
git commit -m "Address review feedback"
git push
```

GitHub adds the new commits to the existing pull request automatically.

### After the pull request is merged

After your team merges the pull request, return to `main` and get the latest changes:

```powershell
git switch main
git pull
```

To delete your local branch, run:

```powershell
git branch -d docs/git-migration-article
```

## Get the HTML output after you push

Documentation teams often convert Markdown files to HTML automatically. This process runs on a server, not on your computer, so you don't need to build the HTML yourself.

On some teams, the process works like this:

1. You push your changes to GitHub.
2. An automated process builds your Markdown files into HTML pages.
3. You receive an email that contains a link to the HTML output.
4. You open the link to preview how your content looks.

The way that your team generates and delivers the HTML output depends on how your developers set up the process. Ask your development team the following questions:

- Does a push to a branch start an HTML build automatically?
- Where do I find the HTML link: in an email, in the pull request, or somewhere else?
- Does the HTML build run for every branch, or only after a pull request is created?

## Git commands cheat sheet for technical writers

| Task | Command |
|---|---|
| Check the Git version | `git --version` |
| Set your name | `git config --global user.name "Your Name"` |
| Set your email address | `git config --global user.email "you@example.com"` |
| Clone a repository | `git clone <repository-url>` |
| Check the current status | `git status` |
| List branches | `git branch` |
| Create and switch to a new branch | `git switch -c <branch-name>` |
| Switch to an existing branch | `git switch <branch-name>` |
| Open the current folder in VS Code | `code .` |
| Review changes | `git diff` |
| Stage one file | `git add <file-name>` |
| Stage all changes | `git add .` |
| Commit staged changes | `git commit -m "<message>"` |
| Push a new branch | `git push -u origin <branch-name>` |
| Push later commits | `git push` |
| Get the latest changes | `git pull` |
| View commit history | `git log --oneline` |

## Conclusion

Git commands give you full control over every step of your documentation workflow, while GitHub Desktop hides many of those steps behind buttons. When you use Git commands, you understand exactly what happens when you clone, branch, commit, and push, so you can solve problems faster. Git commands also work the same way in any terminal, which prepares you for the command-line tools that most development teams use. Commands are repeatable and easy to document, so you can write accurate procedures for other writers and developers. By moving to Git commands, you collaborate more confidently with engineers and build the skills that docs-as-code teams expect.