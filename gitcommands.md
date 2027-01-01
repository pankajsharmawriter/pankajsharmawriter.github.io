---
title: How to migrate from GitHub Desktop to Git commands as a technical writer
layout: default
---

# How to migrate from GitHub Desktop to Git commands as a technical writer

## 1. Introduction

### Why technical writers move from GitHub Desktop to Git commands

GitHub Desktop is a friendly way to start working with Git. You select buttons, and the app runs Git commands for you. As you work on larger documentation projects, you need more control and a deeper understanding of what happens behind each button. Many documentation teams also expect writers to use Git commands in a terminal, because commands are the same on every computer, are easy to document, and are the way that developers work every day.

When you move to Git commands, you don't learn a new workflow. You do the same tasks that you already do in GitHub Desktop: clone a repository, create a branch, commit, push, and create a pull request. The only difference is that you type the actions instead of selecting them.

### What this article covers and who it is for

This article is for technical writers who use GitHub Desktop in a docs-as-code workflow and want to start using Git commands. You follow one complete workflow from start to finish:

1. Set up Git on your computer.
2. Create a documentation folder by using commands.
3. Clone the repository that your development team gives you.
4. Create your own branch instead of working on `main`.
5. Open the branch in Visual Studio Code (VS Code).
6. Write your content in Markdown.
7. Commit your changes and push them to GitHub.
8. Create a pull request (PR).
9. Get the HTML output of your content.

### Scope: Windows 11 only

> [!NOTE]
> This article is for Windows 11 only. All commands run in Windows PowerShell. The article doesn't cover macOS, Linux, or Git Bash.

## 2. Prerequisites

### What your development team gives you

Before you start, your development team provides the following items:

- The URL of the GitHub repository that contains the documentation files. This article uses the following repository as an example:

  ```
  https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
  ```

- Access to the repository. The team adds you as a collaborator or gives you write access, so that you can push your branch.

Replace the example URL with the URL of your own team's repository.

### Tools you need

Make sure that you have the following tools:

- A computer that runs Windows 11.
- A GitHub account. If you don't have one, create an account at [github.com](https://github.com).
- Git for Windows. You install it in a later chapter.
- [VS Code](https://code.visualstudio.com/).

## 3. Understanding the mapping: GitHub Desktop vs Git commands

### Side-by-side comparison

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
| Create a pull request | **Create pull request** | On github.com, select **Compare & pull request** |

### Key terms

- **Repository**: A folder that contains your project files and the history of every change.
- **Clone**: A copy of a remote repository on your computer.
- **Branch**: An independent line of work in a repository. You make changes on a branch without affecting the `main` branch.
- **Commit**: A saved snapshot of your changes, with a message that describes them.
- **Push**: The action of sending your local commits to GitHub.
- **Pull request (PR)**: A request to merge the changes from your branch into another branch, usually `main`.

## 4. Setting up Git on Windows 11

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

If the browser sign-in isn't available, use a personal access token instead:

1. On GitHub, select your profile picture, and then select **Settings**.
2. Select **Developer settings** > **Personal access tokens**, and then create a token that has access to your repository.
3. When Git prompts you for a password, paste the token.

> [!NOTE]
> GitHub doesn't accept your account password for Git commands. Use browser sign-in or a personal access token.

## 5. Creating your documentation project folder by using commands

In GitHub Desktop, you choose a local path in a dialog box. With Git commands, you create the folder yourself. In this chapter, you create a folder named **MarkdownDocs** inside your **Documents** folder.

### Navigate to your Documents folder

Run the following command:

```powershell
cd "$HOME\Documents"
```

> [!NOTE]
> If OneDrive backs up your **Documents** folder, the path might be `$HOME\OneDrive\Documents`. To go to your **Documents** folder no matter where it's located, run `cd ([Environment]::GetFolderPath("MyDocuments"))`.

To confirm your current location, run the following command:

```powershell
pwd
```

### Create the MarkdownDocs folder

Run the following commands:

```powershell
mkdir MarkdownDocs
cd MarkdownDocs
```

### Verify the folder

Run the following command:

```powershell
pwd
```

The command returns the full path, for example:

```output
C:\Users\<your-user-name>\Documents\MarkdownDocs
```

To list the contents of the current folder, run `dir`. The folder is empty now.

## 6. Cloning the repository

### Get the repository URL

Your development team gives you the repository URL. If you have access to the repository, you can also copy the URL yourself. On the repository page on GitHub, select **Code**, and then copy the HTTPS URL.

### Run git clone

When you clone a repository, Git creates a new folder for the repository inside your current folder. Because you're in **MarkdownDocs**, Git saves the cloned repository inside **MarkdownDocs**.

1. Run the following command. Replace the URL with the URL that your development team gave you.

   ```powershell
   git clone https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
   ```

2. Go to the cloned repository:

   ```powershell
   cd pankajsharmawriter.github.io
   ```

### Explore the cloned folder structure

To list the files and folders in the repository, run the following command:

```powershell
dir
```

To include hidden items, run the following command:

```powershell
dir -Force
```

The hidden `.git` folder contains the history and settings of your repository. Don't edit or delete it.

The full path to your repository is now:

```output
C:\Users\<your-user-name>\Documents\MarkdownDocs\pankajsharmawriter.github.io
```

### What changes compared to cloning in GitHub Desktop

- In GitHub Desktop, the cloned repository appears in the repository list automatically. With Git commands, you must go to the repository folder (`cd`) before you run other Git commands. Git commands work only inside a repository folder.
- In GitHub Desktop, you select the local path in a dialog box. With Git commands, the clone is saved in the folder where you run the command.
- In GitHub Desktop, you see the current branch at the top of the window. With Git commands, you run `git status` or `git branch` to check it.

## 7. Creating and switching to your own branch

### Why technical writers shouldn't work on main

When you clone a repository, you start on the `main` branch. The `main` branch contains the reviewed, approved content. If you edit `main` directly, you risk publishing unreviewed changes and creating conflicts with your teammates. Instead, create a branch for your work. A branch keeps your edits separate until a reviewer approves them.

### Check the current branch

Run the following command:

```powershell
git status
```

The first line of the output shows the current branch:

```output
On branch main
Your branch is up to date with 'origin/main'.
```

To list all local branches, run the following command:

```powershell
git branch
```

An asterisk (`*`) appears next to the branch that you're on.

### Create and switch to a new branch

Run the following command to create a branch and switch to it in one step:

```powershell
git switch -c docs/git-migration-article
```

The command returns the following message:

```output
Switched to a new branch 'docs/git-migration-article'
```

To confirm the branch, run `git branch` again. The asterisk now appears next to `docs/git-migration-article`.

### Branch naming conventions

Use short, lowercase names with hyphens, and add a prefix that describes the type of work. For example:

- `docs/git-migration-article`
- `docs/update-install-guide`
- `fix/broken-links`

Ask your team whether they use a specific naming convention.

## 8. Opening the branch in VS Code

### Launch VS Code from the command line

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

> [!TIP]
> If `code .` isn't recognized, reinstall VS Code, and make sure that **Add to PATH** is selected during setup. Then close and reopen PowerShell.

### Confirm the active branch in the VS Code status bar

In VS Code, look at the lower-left corner of the status bar. It shows the name of the active branch, `docs/git-migration-article`.

If the status bar shows `main`, you opened the repository before you switched branches. To fix it, open the terminal in VS Code (**Terminal** > **New Terminal**), and then run the following command:

```powershell
git switch docs/git-migration-article
```

### Recommended extensions for Markdown writing

Install the following extensions to make Markdown writing easier. In the VS Code terminal, run:

```powershell
code --install-extension yzhang.markdown-all-in-one
code --install-extension DavidAnson.vscode-markdownlint
code --install-extension streetsidesoftware.code-spell-checker
```

| Extension | What it does |
|---|---|
| Markdown All in One | Adds keyboard shortcuts, a table of contents generator, and list editing |
| markdownlint | Highlights Markdown formatting problems |
| Code Spell Checker | Finds spelling mistakes in your content |

## 9. Writing your content in Markdown

### Create or edit a Markdown file

1. Create a new Markdown file. In PowerShell, run:

   ```powershell
   New-Item -ItemType File -Name "git-migration-article.md"
   ```

   Or, in VS Code, select **New File** in the **Explorer** pane.

2. Open the file in VS Code:

   ```powershell
   code git-migration-article.md
   ```

3. Write your content, and then save the file by pressing **Ctrl**+**S**.

### Preview Markdown in VS Code

- To open a preview, press **Ctrl**+**Shift**+**V**.
- To open the preview next to your file, press **Ctrl**+**K**, and then press **V**.

### View your changes with git status and git diff

Before you commit, review what changed. Run the following command:

```powershell
git status
```

The command lists new, modified, and deleted files. To see the exact lines that changed in files that Git already tracks, run the following command:

```powershell
git diff
```

> [!NOTE]
> The `git diff` command doesn't show new files that Git doesn't track yet. Use `git status` to confirm that Git sees your new file.

VS Code also shows your changes in the **Source Control** view, which works like the **Changes** tab in GitHub Desktop.

## 10. Committing your changes

A commit saves a snapshot of your work on your computer. In GitHub Desktop, you select files and then select **Commit**. With Git commands, you perform two steps: stage your files, and then commit them.

### Stage your files

Run the following command to stage one file:

```powershell
git add git-migration-article.md
```

To stage all changed files, run the following command:

```powershell
git add .
```

### Write a clear commit message

- Start with a verb in the imperative mood, such as "Add," "Update," or "Fix."
- Keep the message under 72 characters.
- Describe what changed and why, not how.

### Commit your changes

Run the following command:

```powershell
git commit -m "Add article on migrating from GitHub Desktop to Git commands"
```

### Review your commit history

Run the following command:

```powershell
git log --oneline
```

Your new commit appears at the top of the list.

## 11. Pushing your changes to GitHub

Your commit exists only on your computer until you push it. The first time that you push a new branch, you must tell Git where to send it.

### Push a new branch for the first time

Run the following command:

```powershell
git push -u origin docs/git-migration-article
```

If a browser window opens, sign in to GitHub. The output ends with a message similar to the following one:

```output
branch 'docs/git-migration-article' set up to track 'origin/docs/git-migration-article'.
```

> [!NOTE]
> The `-u` option links your local branch to the branch on GitHub. After the first push, you can run `git push` without any extra options.

### Verify the branch on GitHub

1. In your browser, go to your repository on GitHub.
2. Select the branch dropdown list.
3. Verify that `docs/git-migration-article` appears in the list.

## 12. Creating a pull request

A pull request asks your team to review your changes and merge them into `main`. You create a pull request on GitHub, not in PowerShell.

### Open a pull request from your branch

1. In your browser, go to your repository on GitHub:

   ```
   https://github.com/pankajsharmawriter/pankajsharmawriter.github.io
   ```

2. Select **Compare & pull request**. This banner appears at the top of the repository page after you push a branch.

   If you don't see the banner, select the **Pull requests** tab, and then select **New pull request**.

3. Choose your branches:
   - For **base**, select `main`.
   - For **compare**, select `docs/git-migration-article`.

### Write a useful PR title and description

1. In the **Add a title** box, enter a short title that describes your change. For example: `Add article on migrating from GitHub Desktop to Git commands`.

2. In the **Add a description** box, describe what you changed, why you changed it, and anything that the reviewer needs to check.

### Request reviewers and create the pull request

1. (Optional) In the right pane, select **Reviewers** to request a review from a teammate. You can also add labels or assignees.

2. Select **Create pull request**.

> [!TIP]
> To open a pull request that isn't ready for review, select the arrow next to **Create pull request**, and then select **Create draft pull request**.

### Respond to feedback and push follow-up commits

If a reviewer asks for changes, make the edits on the same branch in VS Code, and then run the following commands:

```powershell
git add gitcommands.md
git commit -m "Address review feedback"
git push
```

GitHub adds the new commits to the existing pull request automatically.

### Merge the pull request

Your changes appear in the published output only after they're merged into `main`. After a reviewer approves your pull request, merge it:

1. On the pull request page, select **Merge pull request**.
2. Select **Confirm merge**.

> [!NOTE]
> On a team repository, a reviewer usually merges the pull request, or your team's rules decide who can merge. In your own personal repository, you can merge your own pull request.




### After the pull request is merged

After your team merges the pull request, return to `main` and get the latest changes:

```powershell
git switch main
git pull
```

To delete your local branch, run the following command:

```powershell
git branch -d docs/git-migration-article
```

## 13. Create a pull request with GitHub CLI

Pushing a branch with `git push` uploads your commits, but it doesn't create a pull request. If a pull request is already open for that branch, your new commits are added to it. Otherwise, you need to create one. GitHub CLI (`gh`) is a command-line tool that lets you work with GitHub features, such as pull requests, without leaving VS Code.

To install GitHub CLI on Windows, run this command in the VS Code terminal:

```terminal
winget install --id GitHub.cli
```

Close all VS Code windows, open VS Code again, and then check that GitHub CLI is installed:

```terminal
gh --version
```
If you get an error that says `gh` isn't recognized, run these commands to reload the PATH environment variable, and then check the version again:

```terminal
$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
gh --version
```

Next, sign in to your GitHub account:

```terminal
gh auth login
```

Select **GitHub.com**, **HTTPS**, and then **Login with a web browser**. If you're asked to authenticate Git with your GitHub credentials, select **Yes**. Copy the one-time code from the terminal, enter it in the browser, and then authorize GitHub CLI.

Check that you're signed in:

```terminal
gh auth status
```

Finally, make sure you're on the branch you pushed, and then create the pull request:

```terminal
gh pr create --base main --fill
```

The `--base main` option sets the branch you want to merge into, and `--fill` uses your commit information for the title and description. Open the link shown in the terminal to review and merge the pull request.

## 14. Getting the HTML output after you push

### How automated publishing pipelines typically work

Documentation teams often convert Markdown files to HTML automatically. This process runs on a server, not on your computer, so you don't need to build the HTML yourself. A typical build and preview process works like this:

1. You push your changes to GitHub.
2. An automated process builds your Markdown files into HTML pages.
3. You receive an email that contains a link to the HTML output.
4. You open the link to preview how your content looks.

The email arrives automatically after you push your changes. You don't need to run any extra command.

### How to find out how your team generates the output

The way that your team generates and delivers the HTML output depends on how your developers set up the process. Ask your development team the following questions:

- Does a push to a branch start an HTML build automatically?
- Where do I find the HTML link: in an email, in the pull request, or somewhere else?
- Does the HTML build run for every branch, or only after a pull request is created?
- Who do I contact if the build fails or the email doesn't arrive?

## 15. Git commands cheat sheet for technical writers

| Task | Command |
|---|---|
| Check the Git version | `git --version` |
| Set your name | `git config --global user.name "Your Name"` |
| Set your email address | `git config --global user.email "you@example.com"` |
| Go to a folder | `cd <folder-path>` |
| Create a folder | `mkdir <folder-name>` |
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
| Delete a merged local branch | `git branch -d <branch-name>` |

## 16. Conclusion

Git commands give you full control over every step of your documentation workflow, while GitHub Desktop hides many of those steps behind buttons. When you use Git commands, you understand exactly what happens when you clone, branch, commit, and push, so you can solve problems faster. Git commands also work the same way in any terminal, which prepares you for the command-line tools that most development teams use. Commands are repeatable and easy to document, so you can write accurate procedures for other writers and developers. By moving to Git commands, you collaborate more confidently with engineers and build the skills that docs-as-code teams expect.

For any query, contact me at **pankajsharmawriter@gmail.com**.

By Pankaj Sharma

## Reference

-  [About me](./)
