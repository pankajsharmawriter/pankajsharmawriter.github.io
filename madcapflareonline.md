---
title: How to use MadCap Flare Online as a Technical writer
layout: default
---

# How to use MadCap Flare Online as a Technical writer

## Introduction

MadCap Flare Online is a browser-based platform for writing, reviewing, and publishing documentation. This article is for technical writers who are using it for the first time. It assumes that you have a paid license.

### Key terms

| Term | Meaning |
| --- | --- |
| Project | All the files that make up your documentation set |
| Topic | A single page of content, saved as an .htm file |
| TOC | The table of contents, which sets the order of topics |
| Target | The settings for one output, such as PDF or HTML5 |
| Repository | The place where Git stores your project and its history |
| Branch | A separate line of work within a repository |
| Commit | A saved set of changes, with a message that describes it |

## Get access

You don't need to download anything. Flare Online runs in your browser.

### Get a license and an invitation

1. Ask your license administrator to add you as a user.
2. Open the invitation email, and then follow the instructions to create your password.
3. Ask for author permissions. You need them to edit content and project files.

> [!NOTE]
> If you're the buyer, sign up for a Flare Online license on the MadCap Software website, and then invite your team.

### Sign in

1. Open your browser.
2. Go to the sign-in link in your invitation email.
3. Enter your email address and password, and then sign in.

> [!TIP]
> Bookmark the sign-in page so that you can return to it quickly.

## Explore the interface

Take a few minutes to learn the main areas.

| Area | What you do there |
| --- | --- |
| Home | See an overview of your work |
| Projects | Open projects and manage files and branches |
| Workspace | Browse, edit, and commit files |
| Output | Build targets and download builds |
| Sites | Publish output for readers |

### Content Editor

When you select a file, it opens in the editor. Use these tabs to switch views:

- **Content:** Edit text visually.
- **Code:** Edit the underlying markup.
- **Properties:** View and change file settings.
- **Commits:** View the history of the file.

## Set up your first project

### Open a project

1. On the left side, select **Projects**.
2. Select the project that you want to work on.

If you don't see a project, ask your administrator to create one or to give you access.

### Understand the folder structure

| Folder | Contents |
| --- | --- |
| Content | Topics, images, snippets, and stylesheets |
| Project | TOCs, targets, variables, and condition tag sets |

### Add users and assign roles

If you're an administrator:

1. Open the user management area.
2. Invite each user by email.
3. Assign a role, such as author, SME, or viewer.
4. Add users to the project or team that they need.

Give each person only the access that they need.

## Write and organize content

### Create a topic

1. Select **Projects**, and then open your project.
2. Open the **Add File** dialog.
3. For **File Type**, select **Topic**.
4. Enter a file name, and save the topic in the **Content** folder.
5. Add your content in the editor.
6. Select **Commit**.
7. Enter a commit message, and then select **Commit**.

### Format your content

Use the editor toolbar to:

- Apply heading and paragraph styles.
- Create numbered and bulleted lists.
- Insert links, images, and tables.

> [!TIP]
> Add alternative text to every image so that people who use screen readers can understand it.

### Organize the TOC

1. Open your TOC file from the **Project** folder.
2. Add your topics.
3. Arrange them in the order that readers need them.
4. Commit your changes.

## Reuse and style content

### Variables

A variable stores a short piece of text, such as a product name. Change it once, and it updates everywhere you use it.

### Snippets

A snippet stores a larger block of content, such as a warning or a set of steps. Insert it into as many topics as you need.

### Condition tags

A condition tag marks content for a specific audience or output. For example, you can exclude internal notes from customer documentation.

### Stylesheets and page layouts

- A **stylesheet** controls fonts, colors, and spacing.
- A **page layout** controls margins, headers, and footers in print output, such as PDF.

## Collaborate and review

### Write with other authors

More than one author can edit the same file.

1. Open the file, and make your edits.
2. When you finish, set your status to **Ready to Commit**.
3. If you're the last author to finish, select **Commit**.

### Request a review

1. Select the topic that you want reviewed.
2. Create a topic review, and then assign reviewers.
3. Read their comments, and update the topic.
4. Commit your changes.

### Use checklists

Create a checklist to track tasks, such as checking links, images, and terminology before you publish.

## Use Git in Flare Online

### How Git works behind the scenes

Flare Online stores your project in a Git-based repository. You don't need to type Git commands.

### Commit changes

1. Edit and review your file.
2. In the upper-right corner, select **Commit**.
3. Enter a clear message, such as "Add installation steps."
4. Select **Commit**.

Your changes are saved to the online repository. You don't need to push them.

> [!IMPORTANT]
> Commit only when your changes are ready to share.

### View commit history

1. Select **Workspace**, and then select a file.
2. Select the **Commits** tab.
3. Select a commit to see what changed.

### Pull external changes

If someone else updates a file that you have open, a pull banner appears.

1. Select **Pull Changes**.
2. Review the list of files.
3. Select **Pull**.

### Create and switch branches

Use a branch to work on changes without affecting the main content.

1. Go to **Projects** > **Repository** > **Branches**.
2. Create a branch based on your main branch.
3. Select the new branch from the branch list at the top of the page.

Check the selected branch before you edit.

### Merge branches

1. Commit all changes in your branch.
2. Go to **Projects** > **Repository** > **Branches**.
3. Start a merge from your branch into the main branch.
4. Review the changes, and resolve any conflicts.
5. Select **Commit Merge**, enter a message, and then select **Commit**.

## Publish output

### Targets

Each target creates one output. For example, use one target for PDF and another for HTML5.

### Build and download a PDF

1. At the top of the page, select **Output**.
2. Start a new build.
3. Select the project, branch, and PDF target.
4. When the build finishes, select **Download Build**.
5. Extract the ZIP file, and then open the PDF.

### Build and publish an HTML5 site

1. At the top of the page, select **Output**.
2. Build your HTML5 target.
3. On the left side, select **Sites**.
4. Create a site.
5. Select the project, target, branch, and build.
6. Set the site as **Live**.
7. Open the site link, and test navigation, search, and links.

### Public and private sites

| Site type | Who can view it |
| --- | --- |
| Public | Anyone with the link |
| Private | Invited users who sign in |

To restrict a site, open its **Settings** page, and then select **Set private**. The site must also be live. Add viewers to a team that's associated with the site.

## Conclusion

MadCap Flare Online lets you write, review, and publish documentation from your browser. You can create topics, reuse content, and work with your team in one place. Built-in Git features help you commit changes and manage branches without using commands. When your content is ready, you can publish it as PDF or HTML5 output. Start with a small project, and explore more features as you gain confidence.

For any query, contact me at **pankajsharmawriter@gmail.com**.

## Reference

-  [About me](./) 