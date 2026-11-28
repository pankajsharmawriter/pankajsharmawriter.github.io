---
title: How to use Claude Code as a Technical Writer
layout: default
---

# How to use Claude Code as a Technical Writer

Claude Code is an AI tool that works directly inside your project folders. Unlike a chat window, where you paste text back and forth, Claude Code can read your files, suggest edits, and make changes on your computer, with your permission at each step.

This guide shows technical writers who have never used Claude Code how to install it on Windows 11 and use it to write and improve product documentation.

## 1. Introduction

### What Claude Code is

Claude Code is a command-line tool from Anthropic. You open a terminal in your documentation folder, start Claude Code, and give it instructions in plain English. For example, you can ask it to read your product notes and draft a user guide, or to check 20 Markdown files for inconsistent terminology.

### How it differs from chatting with Claude

| Claude chat | Claude Code |
|---|---|
| You paste or upload content | Claude reads the files in your project folder |
| You copy the answer back into your files | Claude edits the files directly, after you approve |
| Good for one-off questions | Good for work across many files |

### Who this guide is for

This guide is for technical writers who:

- Have never used Claude Code
- Work on Windows 11
- Want to speed up product documentation work without giving up control of the content

### What you'll build

By the end, you will have a small demo documentation project. You will have used Claude Code to explore it, draft new topics, improve existing ones, and commit the changes with Git.

## 2. Before you begin

### Prerequisites

- A Windows 11 computer
- An internet connection
- A paid Claude plan (such as Pro or Max) or Anthropic API credits
- A Claude account to sign in with

### Pricing and usage limits

Claude Code is not included in the free Claude plan. Subscription plans have usage limits, so a long session can use up your allowance. Plan details and prices change, and they can differ by country, so check the [Claude pricing page](https://www.anthropic.com/pricing) before you subscribe.

### Confidentiality

Claude Code reads the files in the folder where you start it, and the content is processed by Anthropic's service. Before you use it on work projects:

- Check your company's policy on AI tools.
- Never use it on files that contain passwords, API keys, customer data, or unreleased product details unless your company has approved it.
- Practice on a demo project first, as this guide does.

## 3. Install the required tools on Windows 11

### Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com/) and download the Windows installer.
2. Run the installer. On the **Select Additional Tasks** page, select **Add to PATH** if it is offered, so that you can open folders from the terminal.
3. Finish the installation.

### Install Git for Windows

Git tracks changes to your files. You need it for the Git chapter later in this guide, and Claude Code can use it to run commands.

1. Go to [git-scm.com/downloads/win](https://git-scm.com/downloads/win) and download the installer.
2. Run the installer and accept the default options.
3. Finish the installation.

### Verify both installations

1. Open the **Start** menu, type **PowerShell**, and open **Windows PowerShell**.
2. Run the following commands:

```powershell
git --version
code --version
```

Each command should print a version number. If Windows says that a command is not recognized, close PowerShell, open it again, and retry. If it still fails, restart your computer.

## 4. Install Claude Code and sign in

### Install Claude Code

1. Open PowerShell. You don't need to run it as an administrator.
2. Run the install command:

```powershell
irm https://claude.ai/install.ps1 | iex
```

3. When the command finishes, close PowerShell and open it again.

#### How to open PowerShell in Windows 11
1. From the Start menu: Click **Start**, type **PowerShell**, and select **Windows PowerShell** from the results.


> **Note:** Installation commands can change. If the command fails, check the official [Claude Code setup page](https://code.claude.com/docs/en/setup) for the current instructions.

### Verify the installation

```powershell
claude --version
```

The command prints the installed version number.

### Sign in

1. In PowerShell, run:

```powershell
claude
```

2. On first use, Claude Code asks you to sign in. Choose the option to sign in with your Claude account.
3. A browser window opens. Sign in with your Claude account and approve the connection.
4. Return to PowerShell. When you see the Claude Code prompt, you are ready to start.

Type `/exit` to close Claude Code.

## 5. Set up a sample project

You will practice on a fictional product called **TaskPilot**, a simple task-management app. Using a demo project means you can experiment without risking real work.

### Create the project folder

In PowerShell, run:

```powershell
cd $HOME\Documents
mkdir taskpilot-docs
cd taskpilot-docs
mkdir docs
git init
```

### Add product notes

Claude Code needs source material to write from. In VS Code, create these files.

**Create `notes.txt` in the project folder:**

```text
Product: TaskPilot (task-management web app)
Version: 2.1

Features:
- Create tasks with a title, due date, and priority (Low, Medium, High)
- Assign tasks to team members
- Filter tasks by status: To do, In progress, Done
- Email reminders sent 24 hours before the due date
- Export tasks to CSV from Settings > Export

New in 2.1:
- Recurring tasks (daily, weekly, monthly)
- Dark mode
- Fixed: reminders were sent twice for tasks due at midnight

Known limits:
- Maximum 500 tasks per project
- CSV export includes only the first 1,000 rows
```

**Create `docs\getting-started.md`:**

```markdown
# Getting started

To use TaskPilot, you make an account and then you can create your first task. Click on the New Task button and fill the form. Then click save.
```

This draft is intentionally weak so that you can improve it later.

### Open the project in VS Code and start Claude Code

1. In PowerShell, from the `taskpilot-docs` folder, run:

```powershell
code .
```

2. In VS Code, open the integrated terminal by selecting **Terminal** > **New Terminal**.
3. Start Claude Code:

```powershell
claude
```

Always start Claude Code from your project folder. It works with the files in the folder where you start it.

### A quick tour of the interface

- **Prompt:** Type your instruction in plain English and press **Enter**.
- **Slash commands:** Commands that start with `/` control Claude Code itself. Type `/help` to see the list, `/clear` to start a fresh conversation, and `/exit` to quit.
- **Permission requests:** Before Claude Code edits a file or runs a command, it asks for your approval. Read each request before you approve it.

## 6. Your first session: explore before you write

Before you ask Claude Code to write anything, ask it to explain what it sees. This confirms that it can read your files and shows how it understands your project.

### Ask Claude to explain the project

```text
Explain the structure of this project. List each file and what it contains.
```

### Ask questions about the product

You can use Claude Code to learn a product quickly. Try:

```text
Based on notes.txt, what are the main features of TaskPilot? Who is the likely audience for the documentation?
```

```text
What information is missing from notes.txt that a user would need to use the Export feature?
```

The second question is useful in real projects. Claude can point out gaps that you then take to a developer or product manager.

### Understand permissions

When Claude Code wants to change something, it shows what it intends to do and waits for your decision. Read the proposed change before you approve it. For now, approve actions one at a time rather than allowing everything automatically. This keeps you in control while you learn.

## 7. Teach Claude your documentation standards

Without guidance, Claude writes in a generic style. A `CLAUDE.md` file solves this. Claude Code reads it automatically at the start of each session, so you don't have to repeat your rules.

### Create a CLAUDE.md file

In the project folder, create a file named `CLAUDE.md`. You can also ask Claude Code to generate a starting version by running `/init`, and then edit it.

### Add your standards

Add rules such as these:

```markdown
# Documentation standards

## Product
- Product name: TaskPilot (always capitalized as shown)
- Audience: new users with no technical background

## Style
- Follow the Microsoft Writing Style Guide
- Use sentence-style capitalization for headings
- Use second person ("you") and present tense
- Use active voice
- Write numbered steps for procedures. One action per step.
- Bold UI element names, for example **New Task**
- Keep sentences under 25 words

## Terminology
- Use "select", not "click on"
- Use "sign in", not "log in"
- Use "task", not "ticket" or "item"

## Structure
- Every how-to topic has: a one-sentence introduction, prerequisites (if any), numbered steps, and a result statement
- Store topics in the docs folder as Markdown files
```

### Before and after

Restart Claude Code (`/exit`, then `claude`) so that it loads the new file. Then ask:

```text
Rewrite docs/getting-started.md to follow our documentation standards.
```

Without `CLAUDE.md`, the result tends to be generic and inconsistent. With it, Claude uses your terminology, structure, and tone. Compare the output against the original `getting-started.md` to see the difference.

## 8. Write product documentation with Claude Code

This is where Claude Code saves the most time. In every case, give it source material, state the format you want, and review the result.

### Draft a feature topic from source material

```text
Using notes.txt, write a feature topic for recurring tasks. Save it as docs/recurring-tasks.md. Include what the feature does, who it is for, and how to set it up. Mark anything you are unsure about with [VERIFY].
```

The `[VERIFY]` instruction is a good habit. It makes Claude flag guesses instead of presenting them as facts.

### Write a how-to topic

```text
Write a how-to topic called "Export tasks to CSV" in docs/export-tasks.md. Use only the information in notes.txt. Follow our standards in CLAUDE.md. Include the known limit on exported rows as a note.
```

### Create a README

```text
Create a README.md for this documentation project. Explain what is in each folder and how to add a new topic.
```

### Create an API reference entry

If you have an API specification or code in your project, point Claude at it:

```text
Read openapi.yaml and write a reference entry for the POST /tasks endpoint. Include the description, parameters, an example request, an example response, and error codes.
```

### Write release notes

```text
Write release notes for version 2.1 from the "New in 2.1" section of notes.txt. Group the items under New features and Fixes. Use customer-friendly language. Save as docs/release-notes-2.1.md.
```

### Prompting tips

- **Be specific.** Name the file, the audience, and the format.
- **Give context.** Say where the source material is.
- **Limit the sources.** "Use only notes.txt" reduces invented details.
- **Ask for structure first.** For long topics, ask for an outline, approve it, and then ask for the full draft.
- **Work in small steps.** One topic per request is easier to review than ten.

## 9. Edit and improve existing documentation

Claude Code is also useful for improving content that already exists.

### Fix grammar, consistency, and style

```text
Review all Markdown files in the docs folder against CLAUDE.md. List every violation by file and line before making changes.
```

Asking for a list first lets you decide what to change. When you agree, ask Claude to apply the fixes.

### Find inconsistent terms

```text
Search all files in docs for inconsistent terminology, for example "log in" and "sign in", or "task" and "ticket". Report what you find.
```

### Find broken links and outdated content

```text
Check all links in the docs folder. List any that point to files that do not exist.
```

```text
Compare the docs folder with notes.txt. List any statements in the docs that no longer match the product notes.
```

### Restructure content

```text
Suggest a better structure for the docs folder. Show the proposed file names and order. Don't move anything yet.
```

## 10. Review everything Claude produces

Claude Code is fast, but it is not always right. You are the technical writer, and you are responsible for accuracy.

### Verify technical accuracy

- Check every fact against a reliable source, such as the product, a specification, or a subject matter expert.
- Test every procedure yourself, step by step.
- Resolve every `[VERIFY]` marker before publishing.
- Have a developer or product owner review technical content.

### Read the diff before accepting changes

A diff shows exactly what changed. In VS Code, open the **Source Control** view to see the changed files and compare each one with the previous version. You can also run:

```powershell
git diff
```

If a change is wrong, you can undo it by discarding that file's changes in VS Code or by asking Claude to revert it.

### Common errors to watch for

- Invented features, menu names, or settings that do not exist
- Steps in the wrong order or with missing steps
- Wrong version numbers, limits, or default values
- Terminology that drifts from your standards
- Content that sounds confident but cannot be traced to a source

## 11. Use Claude Code with Git

Git records every change you make, which gives you a safety net. If you do not have a remote repository such as GitHub yet, you can still use Git locally.

### Create a branch and review changes

Before you start a larger task, work on a separate branch. Ask Claude Code:

```text
Create a new Git branch called update-getting-started.
```

Approve the command when Claude asks. After Claude edits files, review the changes:

```powershell
git status
git diff
```

### Commit with Claude's help

```text
Commit the changes to the docs folder with a clear commit message.
```

Claude drafts a message and asks for your approval before it runs the commit. Read the message, and edit it if it is unclear.

If you work with a remote repository, you can also ask Claude to push the branch. You can approve each step or run the commands yourself.

### Draft a pull request description

```text
Write a pull request description for the changes on this branch. Summarize what changed and why, and list what a reviewer should check.
```

Copy the description into your pull request on GitHub.

## 12. Conclusion

Claude Code helps technical writers build product documentation faster by reading source material, drafting topics, and applying style rules across many files at once. It handles repetitive work such as consistency checks, release notes, and first drafts, so you can spend more time on accuracy, structure, and the reader's experience. Because it works directly in your project and asks for approval before each change, you stay in control of the content. It does not replace your judgment: you still verify every fact and decide what is published. Used this way, it works like a fast assistant that frees you to do the thinking that only a technical writer can do.