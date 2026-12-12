---
title: How to use JIRA as a Technical Writer
layout: default
---

# How to use JIRA as a Technical Writer

Jira helps you see what your product team is building, plan your documentation, and show your progress. This article explains how to use Jira in your daily work as a technical writer.

## Introduction

### What is Jira?

Jira is a work management tool from Atlassian. Software teams use it to plan, assign, and track work.

### Why technical writers use Jira

Jira helps you:

- Learn about new features and changes early.
- Find subject matter experts (SMEs) for each feature.
- Plan documentation alongside development.
- Show your team what you're working on.
- Collect information for release notes.

## Before you begin

Ask your Jira administrator for access to your team's site and spaces. Your permissions and your team's setup control which options you see.

Learn these key terms:

| Term | Meaning |
|---|---|
| Space | A container for a team's work. Jira formerly called it a *project*. |
| Work item | A single piece of work. Jira formerly called it an *issue*. |
| Board | A visual view of work items, arranged by status. |
| Sprint | A short, fixed period in which a team completes planned work. |
| Backlog | A prioritized list of work that the team plans to do. |

## Understand work item types

Teams often use the following types. Your team might use different names.

| Type | Purpose | Documentation example |
|---|---|---|
| Epic | A large body of work | Document the new reporting module |
| Story | A feature from the user's point of view | As a user, I want to export reports |
| Task | A specific activity | Write the export how-to article |
| Bug | A problem to fix | A setup step is incorrect |
| Subtask | A smaller part of a work item | Capture screenshots |

## Find documentation work

### Read stories and acceptance criteria

Open the developer's story and review:

- The description, to learn what's changing and why.
- The acceptance criteria, to learn how the feature should behave.
- The comments and attachments, to find decisions and designs.
- The assignee, to find out whom to ask.

### Search with filters and JQL

Use basic filters to search by space, type, status, or assignee. For more precise results, use Jira Query Language (JQL).

To find your open work, enter the following query:

```text
assignee = currentUser() AND statusCategory != Done
```

To find work that has the `documentation` label, enter this query:

```text
labels = documentation ORDER BY updated DESC
```

Save the searches that you use often as filters.

### Watch work items

Select the watch (eye) icon on a work item that affects your content. Jira can then notify you about updates, based on your notification settings.

## Create a documentation task

1. Select **Create**.
2. Select your space, and then select **Task** as the work type.
3. Enter a clear summary, such as *Write how-to article for report export*.
4. In the description, add the audience, scope, deliverables, SMEs, and definition of done.
5. Set the assignee, priority, labels, and due date.
6. Select **Create**.
7. Open the task, and link it to the related story or epic.

> [!TIP]
> Start each summary with a verb, such as *Write*, *Update*, or *Review*.

## Track your work

Move each task across the board as you work. A typical workflow looks like this:

| Status | What you do |
|---|---|
| To Do | Plan the content and identify SMEs. |
| In Progress | Research and write the draft. |
| In Review | Collect feedback from SMEs and editors. |
| Done | Publish the content and add the link to the task. |

Use comments to record decisions. To ask for a review, enter **@** followed by the reviewer's name, and include a link to your draft.

## Work in an Agile team

Agile meetings help you plan documentation with the rest of the team:

- **Sprint planning:** Identify stories that need documentation.
- **Daily stand-up:** Share your progress and any blockers.
- **Retrospective:** Suggest ways to improve reviews and handoffs.

To estimate documentation effort, consider the feature's complexity, the number of articles, SME availability, screenshots, and review time.

## Plan release notes

If your team uses the **Fix versions** field, you can find the completed work for a release. Replace `2.5` with your version name:

```text
fixVersion = "2.5" AND statusCategory = Done
```

Review the results, remove internal-only changes, and rewrite technical summaries for your users. For example:

- **Work item summary:** Fix null error in export service
- **Release note:** You can now export reports that contain empty fields.

Confirm each change with the developer before you publish.

## Connect Jira with other tools

### Confluence

Use Confluence to draft plans and content, and then link each page to its Jira work item. Reviewers can move between the task and the draft easily.

### GitHub

If your administrator connects GitHub to Jira, include the work item key in your branch name, commit message, and pull request title. Jira then shows the related development activity on the work item.

In the following example, replace `DOC-123` with your work item key:

```bash
git switch -c docs/DOC-123-export-article
git commit -m "DOC-123 Add report export article"
git push -u origin docs/DOC-123-export-article
```

## Best practices and common mistakes

| Do | Avoid |
|---|---|
| Create documentation tasks during planning. | Waiting until the release is complete. |
| Link each task to its feature. | Creating tasks without context. |
| Update the status as work changes. | Leaving old tasks in progress. |
| Record decisions in comments. | Keeping decisions only in chat or email. |
| Include review time in estimates. | Estimating only writing time. |

## Conclusion

Jira connects your documentation to the product work behind it. Start by finding your open work, creating one well-defined task, and linking it to a feature. As you build the habit, you can plan earlier, collaborate with developers, and publish on time.

For any query, contact me at **pankajsharmawriter@gmail.com**.

## Reference

-  [About me](./)