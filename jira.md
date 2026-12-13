---
title: How to use JIRA as a Technical Writer
layout: default
---

# How to use Jira as a technical writer

Jira helps you learn what your product team is building, plan your documentation, and show your progress. This article takes you from your first sign-in to a completed documentation task.

## Introduction

### What is Jira?

Jira is a work management tool from Atlassian. Software teams use it to plan, assign, and track work.

### Why technical writers use Jira

With Jira, you can:

- Learn about new features and changes early.
- Find the subject matter experts (SMEs) for each feature.
- Plan documentation alongside development.
- Show your team what you're working on.
- Keep a record of reviews and decisions.

### Who this article is for

This article is for technical writers who are new to Jira Cloud. It uses one example throughout: documenting a new **report export** feature.

> [!NOTE]
> Screens, field names, and options can differ, depending on your team's setup and your permissions.

## Before you begin

### Access and permissions

Ask your Jira administrator for:

- An invitation to your organization's Jira site.
- Access to your team's space.
- Permission to create, edit, assign, and move work items.

### Key terms

| Term | Meaning |
|---|---|
| Space | A container for a team's work. Jira formerly called it a *project*. |
| Work item | A single piece of work. Jira formerly called it an *issue*. |
| Board | A visual view of work items, arranged by status. |
| Backlog | A prioritized list of work that the team plans to do. |
| Sprint | A short, fixed period in which a team completes planned work. |

### How work items relate

```text
Epic: Report export
├── Story: Export a report as a CSV file
│   ├── Subtask: Capture screenshots
│   └── Subtask: Get SME review
└── Task: Write the report export how-to article
```

- An **epic** is a large body of work.
- A **story** describes a feature from the user's point of view.
- A **task** is a specific activity.
- A **subtask** is a smaller part of a story or task.

Stories and tasks usually sit at the same level, directly under an epic.

## Open Jira for the first time

### Accept the invitation and sign in

1. Open the invitation email from Atlassian or your administrator.
2. Select the link to join the site.
3. Create an Atlassian account, or sign in with your work account.
4. Bookmark your site address. It usually looks like `https://your-company.atlassian.net`.

### Tour the home screen

| Area | What you use it for |
|---|---|
| **For you** | See work that's relevant to you and items you viewed recently. |
| **Spaces** | Open your team's spaces. |
| **Filters** | Run and save searches. |
| **Dashboards** | View charts and summaries. |
| **Search** | Find work items, spaces, boards, and people. |
| **Create** | Create a work item. |

### Open your team's space

1. In the sidebar, select **Spaces**.
2. Select your team's space. This article uses a space with the key `DOC`.
3. Select **Board** to see work by status.
4. Select **Backlog** to see planned work and sprints.

> [!TIP]
> Star your team's space so that you can find it quickly.

## Create an epic

Check with your product owner before you create an epic. One might already exist for the feature.

1. Select **Create**. You can also press **C**.
2. In **Space**, select your space.
3. In **Work type**, select **Epic**.
4. In **Summary**, enter `Report export`.
5. In **Description**, enter the goal:

   ```text
   Help users export reports and use the data outside the product.
   This epic covers the feature and its documentation.
   ```

6. Select **Create**.

Jira assigns a unique key to the epic, such as `DOC-1`.

## Create a story

1. Select **Create**.
2. In **Space**, select your space.
3. In **Work type**, select **Story**.
4. In **Summary**, enter `Export a report as a CSV file`.

### Link the story to an epic

In the **Parent** field, select the **Report export** epic.

### Write the user story and acceptance criteria

A user story states who needs something, what they need, and why. Acceptance criteria state the conditions that the finished feature must meet.

In **Description**, enter:

```text
User story
As a report viewer, I want to export a report as a CSV file,
so that I can analyze the data in a spreadsheet.

Acceptance criteria
- The report page has an Export button.
- The user can download the report as a CSV file.
- The file includes the column headings.
- The user sees an error message if the export fails.
```

Select **Create**.

## Create a task and subtasks

### Create a task

1. Select **Create**.
2. In **Work type**, select **Task**.
3. In **Summary**, enter `Write the report export how-to article`.
4. In **Parent**, select the **Report export** epic.
5. Add a description. For a template, see [Write a clear description](#write-a-clear-description).
6. Select **Create**.

### Create subtasks

1. Open the task.
2. Select the option to add a subtask. You might find it under the **+** button.
3. Enter a summary, and then press **Enter**.
4. Repeat for each step, for example:
   - Interview the SME
   - Write the first draft
   - Capture screenshots
   - Get the technical review
   - Publish the article

## Write a clear description

A good description lets a teammate understand the work without asking you.

### Description template for documentation work

```text
Goal:
Help report viewers export a report as a CSV file.

Audience:
Report viewers who are new to the product.

Scope:
Included: Export steps, file format, and error messages.
Not included: Scheduled exports.

Deliverables:
One how-to article with screenshots.

SMEs:
Developer: <name>
Product owner: <name>

Sources:
Story link, design link, and test environment.

Definition of done:
- The SME approves the technical content.
- The editorial review is complete.
- The article is published and linked to this task.
```

### Format text and add links, images, and tables

1. Open the work item, and select the **Description** field.
2. Use the editor toolbar to add headings, lists, links, tables, or images. You can also enter `/` to see the available elements.
3. To mention a teammate, enter **@** and their name.
4. Select **Save**.

## Complete the other fields

Open the work item to fill in its fields. If you don't see a field, ask your Jira administrator.

### Summary, status, and priority

| Field | What to enter | Example |
|---|---|---|
| **Summary** | A short title that starts with a verb | `Write the report export how-to article` |
| **Status** | The current stage of the work | **To Do** |
| **Priority** | How urgent the work is | **High** |

### Assignee and reporter

- **Assignee:** The person who does the work.
- **Reporter:** The person who raised the work. Jira usually fills in your name when you create an item.

### Parent, labels, and components

- **Parent:** The epic for a story or task.
- **Labels:** Keywords that help you search, such as `documentation`.
- **Components:** Parts of the product, such as `Reporting`.

### Sprint, fix versions, and dates

- **Sprint:** The sprint in which you plan to do the work.
- **Fix versions:** The release that includes the work, such as `2.5`.
- **Start date:** The day you plan to begin.
- **Due date:** The day the work must be complete.

### Attachments and linked work items

To attach a file, drag it onto the work item. Don't attach files that contain passwords or private customer data.

To link your task to the story:

1. Open the task.
2. Select the option to link a work item.
3. Select a relationship, such as **relates to** or **is blocked by**.
4. Search for the story, select it, and then select **Link**.

## Assign work and add watchers

### Assign a work item to yourself

1. Open the work item.
2. Select the **Assignee** field.
3. Select your name, or select **Assign to me** if you see it.

### Add watchers

*Watchers* are people who follow a work item and can receive notifications about it.

1. Open the work item.
2. Select the watch (eye) icon.
3. To follow the item yourself, select the option to start watching.
4. To add someone else, search for their name and select it.

> [!NOTE]
> Adding other people as watchers requires permission. Adding a watcher doesn't give that person access to a restricted item.

### Mention teammates in comments

In the **Comments** area, enter **@** followed by the person's name:

```text
@Priya Can you confirm the maximum number of rows in an export?
```

## Assign story points

### What story points are

*Story points* are a relative measure of effort. They reflect the size, complexity, and uncertainty of work. They aren't the same as hours.

Many teams use the sequence 1, 2, 3, 5, 8, and 13.

### Estimate documentation work

The following values are examples. Agree on a scale with your team.

| Points | Documentation work |
|---|---|
| 1 | Fix a typo or update one step. |
| 2 | Update an article and one screenshot. |
| 3 | Write a short how-to article with a known process. |
| 5 | Write a new how-to article that needs SME interviews and testing. |
| 8 | Document a complex feature in several articles. |
| 13 | Too large. Split the work into smaller items. |

For the report export article, 5 points is a reasonable estimate.

### Add story points to a work item

1. Open the work item.
2. Find **Story points** or **Story point estimate**. The name depends on the type of space.
3. Enter `5`.
4. Press **Enter** to save.

If the field is missing, ask your space administrator to turn on estimation or add the field.

## Track your work

### Add work to a sprint

1. Open **Backlog**.
2. Drag your work item into the planned sprint.

Agree on changes to an active sprint with your team.

### Move work items across the board

1. Open **Board**.
2. Drag your item to the next column as the work progresses.

| Status | What you do |
|---|---|
| **To Do** | Plan the content and identify SMEs. |
| **In Progress** | Research and write the draft. |
| **In Review** | Collect feedback from SMEs and editors. |
| **Done** | Publish the content and add the link to the item. |

Your team's status names might differ.

### Add comments and log time

Use comments to record progress, decisions, and blockers:

```text
First draft is ready for technical review: <draft link>
Please share feedback by Friday.
```

If your team tracks time:

1. Open the work item.
2. Select **Log work** from the more actions (**...**) menu, or select the time tracking field.
3. Enter the time spent, such as `2h 30m`.
4. Add a short note, and then save.

## Find work with search, filters, and JQL

Use **Search** to find a work item by its key or words in its summary. To narrow the results, filter by space, work type, status, or assignee.

Jira Query Language (JQL) gives you more precise results. Open the work item search from **Filters**, and then switch to **JQL**.

| To find | Query |
|---|---|
| Your open work | `assignee = currentUser() AND statusCategory != Done` |
| Documentation work | `labels = documentation ORDER BY updated DESC` |
| Items you watch | `watcher = currentUser()` |
| Items under an epic | `parent = DOC-1` |
| Your work in open sprints | `assignee = currentUser() AND sprint in openSprints()` |

To reuse a query, save it as a filter and give it a clear name.

## Best practices and common mistakes

| Do | Avoid |
|---|---|
| Create documentation work during planning. | Waiting until the feature is released. |
| Link your task to its epic and story. | Creating tasks without context. |
| Write a definition of done. | Leaving the expected result unclear. |
| Update the status when the work changes. | Leaving old items in progress. |
| Include review time in estimates. | Estimating only writing time. |
| Record decisions in comments. | Keeping decisions only in chat or email. |

## Conclusion

You've learned how to open Jira and create epics, stories, tasks, and subtasks.
You can now write clear descriptions, assign work, add watchers, and estimate effort with story points.
You also know how to track progress and find work with filters and JQL.
Start with one documentation task, and update it as you work.
With practice, Jira helps you plan earlier, work closely with your team, and publish on time.

For any query, contact me at **pankajsharmawriter@gmail.com**.

## Reference

-  [About me](./)