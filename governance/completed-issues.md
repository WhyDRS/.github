# Keep completed issues out of the active board

**Status: proposed for [WhyDRS/.github#13](https://github.com/WhyDRS/.github/issues/13).** This is a configuration proposal, not a change to the live project.

Keep one project with two saved views. Make the active board the entry point, and keep completed issues in a separate table in the same project. This keeps newcomers focused on available work without duplicating records or dropping the history behind them.

| View | Layout | Filter | Suggested fields |
| --- | --- | --- | --- |
| Active issues | Board grouped by Status | `is:issue is:open` | Repository, assignees, and priority if already used |
| Completed issues | Table | `is:issue is:closed reason:completed` | Issue link, repository, and Status |

Use the [GitHub Projects filter guide](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/filtering-projects) to save both filters. An open issue with no Status stays visible; an issue closed as not planned does not count as completed. A reopened issue returns to the active view. Close reason and project Status are separate; these views use the issue's actual state instead of assuming every item in a Done column shipped.

Keep completed issues already in the project. Don't import every historical closure. For a monthly review, select the period by the issue's actual closure date, not its last update, and cite the original issue and any related merged pull request. Assignees and closers aren't necessarily the people who did the work. Reviewing that evidence is separate from any decision about recognition or rewards.

Before changing the default view, preview both views against an open issue with no Status, a completed issue, and an issue closed as not planned. Keep the old view until the filters are confirmed. If the completed history eventually needs archiving, use the [project archive](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/archiving-items-automatically) rather than deleting items; archived items keep their project fields but no longer appear in saved views.
