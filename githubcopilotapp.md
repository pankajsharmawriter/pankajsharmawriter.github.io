---
title: How to use GitHub Copilot app as a technical writer
layout: default
---

# How to use GitHub Copilot app as a technical writer

GitHub Copilot app is a desktop application where an AI agent helps you work on files in a GitHub repository. You type what you need in plain English, the agent does the work, and you review it.

This article is for technical writers who are using the app for the first time on a Windows 11 laptop. You don't need to know how to code.

## Key terms

| Term | Meaning |
|---|---|
| Repository | A project folder stored on GitHub |
| Clone | Copy a repository to your laptop |
| Agent | An AI assistant that can read and edit files |
| Session | One task or conversation with the agent |
| Prompt | The instruction you type |
| Commit | A saved set of changes |
| Pull request (PR) | A request to review and add your changes to the project |

## GitHub Copilot app, GitHub Desktop, and VS Code

| Tool | What you use it for |
|---|---|
| GitHub Copilot app | Ask AI agents to complete tasks |
| GitHub Desktop | Commit, push, and pull changes using buttons |
| VS Code | Write and edit files yourself, with optional Copilot help |

## Before you begin

Make sure that you have:

- A Windows 11 laptop with an internet connection
- A GitHub account
- A GitHub Copilot plan (Copilot Free works, with usage limits)
- Git installed on your laptop
- A repository that you can edit

If you use a work account, your administrator might need to allow the app.

## Check whether Git is installed

1. Select **Start**, type **Terminal**, and then select **Terminal**.
2. Type the following command, and then press **Enter**:

   ```powershell
   git --version
   ```

3. If you see a version number, Git is installed.

If you see an error, download Git for Windows from [git-scm.com](https://git-scm.com/download/win) and run the installer. The default options are suitable for most users. Then close Terminal, open it again, and repeat the check.

## Download and install the app

Yes, you need to download and install the app. It doesn't run inside your web browser.

1. Open your repository on [GitHub](https://github.com).
2. Above the file list, select the **Code** button.
3. Select the option to open the repository in GitHub Copilot app.
4. If the app isn't installed, go to the [GitHub Copilot app download page](https://github.com/features/ai/github-app).
5. Download the installer for Windows. Most Windows laptops use the **x64** version. To check, go to **Settings** > **System** > **About** > **System type**. If it shows an ARM-based processor, choose the **ARM64** version.
6. Open your **Downloads** folder, and then run the installer.
7. Follow the instructions on the screen.

## Sign in and set up

1. Select **Start**, type **GitHub Copilot**, and then open the app.
2. Select **Sign in to GitHub**.
3. Follow the instructions in your browser to sign in and authorize the app.
4. When the app asks you to choose repositories, select your repository. You can also skip this step.
5. Choose a theme, and then finish the setup.

## Add your repository

If you skipped this step during setup:

1. In the sidebar, next to **Sessions**, select the add (**+**) button.
2. Choose one of these options:
   - **Add GitHub repository:** Select a repository from your GitHub account.
   - **Open local folder:** Select a folder that's already on your laptop.
   - **Clone repository:** Enter the web address of a Git repository.

## Get to know the interface

| Area | What it does |
|---|---|
| New | Starts a new session |
| Sessions | Shows your repositories and active tasks |
| Chats | Lets you ask general questions |
| Issues | Shows tasks and problems logged in GitHub |
| Pull requests | Shows changes waiting for review |
| Automations | Runs saved tasks on a schedule or on demand |
| Search | Searches your repositories |

## Run your first task

Start with a task that doesn't change any files.

1. Start a new session, and then select your repository.
2. From the mode list below the prompt box, select **Interactive**. In this mode, you work with the agent step by step.
3. Type the following prompt, and then press **Enter**:

   ```text
   Explain the structure of this repository in simple English. Don't change any files.
   ```

4. Read the response. If the agent asks for permission or more information, read the request carefully before you respond.

## Use cases for technical writers

### Proofread a document

```text
Proofread api.md for spelling, grammar, and punctuation errors. Follow the Microsoft Style Guide. Don't change the technical meaning.
```

### Find broken links

```text
Check all Markdown and HTML files for broken links. List each broken link with its file name. Don't change any files yet.
```

### Draft a knowledge base article

```text
Create a knowledge base article named git-sign-in-error.md about fixing a Git sign-in error on Windows 11. Include these headings: Symptoms, Cause, Resolution, and More information. Use simple English and numbered steps. Mark anything you can't verify as "Needs review".
```

Test every step yourself before you publish the article.

### Update a README file

```text
Update the README file. Add a short project description and a list of the published articles. Don't remove existing content.
```

## Write good prompts

A good prompt tells the agent:

- **What to do:** Proofread, create, or update
- **Which file:** The exact file name
- **Who will read it:** For example, first-time users
- **Which style to follow:** For example, Microsoft Style Guide
- **What not to change:** For example, code samples or product names

| Weak prompt | Better prompt |
|---|---|
| Fix this file. | Fix grammar errors in install.md. Don't change commands or headings. |

## Review changes and create a pull request

1. Above the prompt box, select **Changes**.
2. Compare the old and new text. Removed and added lines are highlighted.
3. If something is wrong, ask the agent to fix it. For example:

   ```text
   Restore the original product names and keep the other changes.
   ```

4. When you're satisfied, select **Create PR**.
5. Select **PR** to view the pull request.
6. Review it again, and then merge it when it's approved.

> **Important:** If your repository publishes a website with GitHub Pages, merging changes into the publishing branch updates the live site.

## Troubleshooting

| Problem | What to try |
|---|---|
| The app doesn't open from the **Code** button | Install the app, open it once, sign in, and try again |
| You can't find your repository | Check that you're signed in to the correct account |
| The app reports a Git error | Run `git --version` to check that Git is installed |
| You can't use Copilot | Check your Copilot plan, usage limit, or organization settings |

## Best practices

- Start with small tasks.
- Check facts, steps, links, and commands yourself.
- Don't enter passwords or confidential information in prompts.
- Follow your company's policy on AI tools.
- Review all changes before you merge them.

## Conclusion

GitHub Copilot app gives technical writers a simple way to proofread content, find broken links, and draft knowledge base articles using plain English. You don't need to know how to code, but you do need to write clear prompts and review every change. Start with small, low-risk tasks, and then take on larger ones as you gain confidence. Remember that the agent can help with the work, but you're responsible for the accuracy and quality of what you publish.

For any query, contact me at **pankajsharmawriter@gmail.com**.
By - Pankaj Sharma

## Reference

-  [About me](./)