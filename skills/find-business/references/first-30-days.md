# The first 30 days

`get_impact_report` with `period: "this_month"` says how many applications the broker has started this month. The day they started and their
target are context you bring about the broker; if you don't have them, ask once and keep them in your own memory.

| Days | Do | Tools |
| --- | --- | --- |
| 1 to 2 | The wins already there: unfinished and unsubmitted applications, quotes never sent, promises the broker made. Start bringing in the book. | `get_action_queue`, the inbox passes, `save_opportunity`, `import_clients` |
| 3 to 7 | Finish the import and tidy it. Stale quotes and upcoming renewals. | `scan_book`, `list_opportunities`, `send_opportunity_email` |
| 8 to 14 | Coverage reviews, households where one person has no cover, overdue reviews. | `find_outreach_clients` and `send_outreach` where Outreach is on, else `send_opportunity_email` (`what: "all"`, person by person) or the page's batch email; `create_task` |
| 15 to 30 | Chase replies, book meetings, finish applications, record what happened. | `update_opportunity`, `start_application`, `add_note` |

Each week, in three lines: applications started against the target; open opportunities by stage; whether there are
enough to reach the target, and if not, which pass to run next. Use `get_impact_report` for what the month produced.
Real counts only.

After the first month: run section 1 and 2 of the skill again on the first working day of each month.
