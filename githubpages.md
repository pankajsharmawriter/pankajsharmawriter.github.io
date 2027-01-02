---
title: How to publish Markdown documentation with GitHub Pages
layout: default
---

# How to publish Markdown documentation with GitHub Pages

GitHub Pages turns the Markdown files in a GitHub repository into a website. This article shows technical writers how to publish documentation by using Git commands and Visual Studio Code.

## Introduction

Here are the key terms:

- **Git** tracks the changes you make to your files.
- **GitHub** stores your files and their history online.
- **Repository** is a project folder that Git tracks.
- **GitHub Pages** publishes the files in a repository as a website.

| Task | Command |
|---|---|
| Download a repository | `git clone` |
| Check the status of your files | `git status` |
| Select files to commit | `git add` |
| Save a snapshot | `git commit` |
| Upload your commits | `git push` |
| Download the latest changes | `git pull` |

## Prerequisites

Before you begin, make sure you have:

- A web browser and an email address
- [Git](https://git-scm.com/downloads)
- [Visual Studio Code](https://code.visualstudio.com/)

Open VS Code, and then press **Ctrl+~** to open the terminal. The **~** key is usually below **Esc**, and you don't need to press **Shift**.

To confirm that Git is installed, run:

```bash
git --version
```

## Create a GitHub account

1. Go to [github.com](https://github.com/) and select **Sign up**.
2. Enter your email address, a password, and a username.
3. Follow the prompts to verify your email address.

Your username becomes part of your site address.

## Create a repository

A user site uses a repository named `username.github.io` and is published at `https://username.github.io/`.

1. In the upper-right corner of GitHub, select **+** > **New repository**.
2. For the repository name, enter `username.github.io`. Replace `username` with your GitHub username.
3. Set the visibility to **Public**.
4. Turn on the option to add a README file.
5. Select **Create repository**.

## Clone the repository and open it in VS Code

### Set your Git name and email

In the terminal, run these commands with your own details:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Your email address is visible in public commits. To keep it private, use the `noreply` address from your GitHub email settings.

### Clone the repository

Replace `username` with your GitHub username, and then run:

```bash
git clone https://github.com/username/username.github.io.git
cd username.github.io
code .
```

The last command opens the folder in VS Code. If it doesn't work, select **File** > **Open Folder**.

In the window that shows your repository, press **Ctrl+~** to open the terminal. Use it for the remaining commands.

## Configure your site

In the **Explorer**, create a file named `_config.yml` in the root folder. Add the following content, replacing the values with your own:

```yaml
title: Welcome to my Documentation
description: Portfolio of Pankaj Sharma, Senior Technical Writer
theme: jekyll-theme-slate
```

## Write your first article

### Create the home page

Create a file named `index.md` in the root folder:

```markdown
# My documentation

Welcome to my documentation portfolio.

## Articles

- [GitHub workflow](githubworkflow.md)
```

### Add an article

Create a file named `githubworkflow.md` in the root folder:

```markdown
# GitHub workflow

This article describes how I publish documentation.
```

To add an image, save it in an `images` folder, and then reference it:

```markdown
![Pages settings with the main branch selected](images/pages-settings.png)
```

To preview a file, press **Ctrl+Shift+V**. The preview doesn't show the Slate theme.

## Commit and push your changes

1. Save your files.

2. Check which files changed:

   ```bash
   git status
   ```

3. Stage your files:

   ```bash
   git add _config.yml index.md githubworkflow.md
   ```

   If you added images, also run `git add images/`.

4. Review the staged changes:

   ```bash
   git diff --staged
   ```

   If the output fills the screen, press **Q** to exit.

5. Commit the changes:

   ```bash
   git commit -m "Add home page and first article"
   ```

6. Push the commit to GitHub:

   ```bash
   git push origin main
   ```

   If prompted, sign in to GitHub in your browser.

7. Confirm that your branch is up to date:

   ```bash
   git status
   ```

## Configure GitHub Pages settings

1. On GitHub, open your repository and select **Settings** > **Pages**.
2. Under **Build and deployment**, for **Source**, select **Deploy from a branch**.
3. For **Branch**, select **main** and **/ (root)**.
4. Select **Save**.

A user site might already have these values selected.

## Test your live site

1. On the **Pages** screen, look for **Your site is live at**.
2. Select **Visit site** to open your home page, such as `https://pankajsharmawriter.github.io/`.
3. Check the title, description, theme, links, and images.
4. Check that the pages are readable on a computer and a phone.

If the home page doesn't appear:

1. Confirm that your changes are committed and pushed:

   ```bash
   git status
   git log origin/main --oneline -5
   ```

2. Check that `index.md` is in the root folder.
3. On the **Actions** tab, review any failed deployment.
4. Wait a few minutes, and then press **Ctrl+F5**.

## Update published content

1. Get the latest version:

   ```bash
   git pull origin main
   ```

2. Edit and save your article.

3. Publish the update:

   ```bash
   git status
   git add githubworkflow.md
   git commit -m "Update GitHub workflow article"
   git push origin main
   ```

4. After the deployment finishes, refresh your site.

## Conclusion

GitHub Pages gives technical writers a simple way to publish Markdown documentation.
After a one-time setup, you write in VS Code and publish with a few Git commands.
Use `git add`, `git commit`, and `git push` to send your work to GitHub.
GitHub then builds and updates your site for you.
Start with one article, and grow your portfolio from there.

## Next steps

To understand how to use Git commands from the basics, see [Git commands](https://pankajsharmawriter.github.io/gitcommands.html).

For any query, contact me at **pankajsharmawriter@gmail.com**.


## Reference

-  [About me](./)