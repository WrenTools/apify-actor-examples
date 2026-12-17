# Security: Group Permission Report for Jira

## Report a vulnerability

Write to **support@brendenbushman.com** with the subject "Security": what you found, the steps to see it, and your
site's address.
We treat a security report as critical, so we answer within 24 hours, as on our support page.
Please do not test against other customers' sites, and give us the time below to fix it before you publish.

## How fast we fix

We follow Atlassian's Security Bug Fix Policy for cloud apps, by the severity of the issue (its CVSS score):

| Severity | CVSS score | Fixed within |
|---|---|---|
| Critical | 9.0 or more | 10 days of being reported or triaged |
| High | 7.0 or more | 4 weeks |
| Medium | 4.0 or more | 12 weeks |
| Low | under 4.0 | 25 weeks |

A fix ships as a new version of the app.

## What the app can do, and what it keeps

- **Read only:** every permission the app asks for only reads, and every request it makes is a read, so it cannot change
  anything on your site.
- **Jira administrators only:** before it reads anything, the report asks Jira whether the person who opened it holds
  Administer Jira, and refuses anyone who does not.
- **Never more than that person can see:** every request is made as the administrator who opened the report, never as
  the app.
- **Inputs checked:** the report accepts only a group, by its name and id, and a whole-number place in the project list;
  anything else is refused before Jira is asked anything, and every value sent to Jira is encoded by Forge's own route
  tag.
- **Nothing stored:** the report lives only in the open page; the app has no storage of its own.
- **Nothing leaves Atlassian:** the app declares no permission to reach anything outside your Jira site.
- **No log lines of its own:** the app writes none, and an error it raises names only the call and Jira's answer code.
- **A safe file:** in the CSV file, a cell a spreadsheet would run as a formula opens as plain text.
- **No passwords, API tokens or keys of yours:** the app calls Jira through Atlassian's Forge platform.

## If something goes wrong

A security incident, as Atlassian defines it for apps, is any actual or suspected unauthorized access to, or use,
disclosure, change or destruction of, your data that we hold; a compromise of the app; or an issue that materially
degrades Atlassian's systems.
If one happens, we follow Atlassian's steps for an app security incident:

1. **Contain it** as fast as we can, with a new version of the app, and work with Atlassian on any further step.
2. **Tell Atlassian** promptly, and no later than 24 hours, with what we know, and keep them updated.
3. **Find the cause** from the app's code and the history of every version we released: which sites were affected,
   and for how long.
4. **Tell affected customers** within 72 hours of finding the incident where we can, with what happened, what was
   affected and what we are doing.
5. **Fix it** within the times above, and then review what let it happen, so that it does not happen again.
