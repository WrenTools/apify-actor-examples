# Group Permission Report for Jira: privacy policy

Group Permission Report for Jira ("the app") is made by Wrenkit.

## What the app reads

Only what it needs to show which projects one group can reach, from your Jira site, and only while a Jira
administrator has the report open:
- whether the person who opened the report holds Jira's Administer Jira permission, asked of Jira as that person before
  anything else is read;
- the names and ids of the groups whose names contain the text the administrator types;
- the site's projects, their keys and names, page by page;
- each project's permission scheme and its grants;
- the members of a project role in a project, read only when the scheme grants a permission to that role;
- which groups give each Jira application, read only when the scheme grants a permission to an application's users.

It never asks Jira for an issue, a comment, an attachment or any person's details.
Every request it makes only reads, and none changes anything on your site.

## Never more than the person can see

Every request is made as the administrator who opened the report, so the report can never show more than that person
could read in Jira themselves.

## What the app keeps

Nothing: the report lives only in the open page, and leaving the page forgets it.
The app has no storage of its own, in Atlassian or anywhere else, so it keeps no group, project, permission or person.

## What leaves Atlassian

Nothing: the app runs on Atlassian's Forge platform, and its manifest declares no permission to reach anything outside
your Jira site.
The CSV file is made in your browser and saved by your browser to your own computer.

## Logs

The app writes no log lines of its own.
When a request to Jira fails, the error it raises names only the call and Jira's answer code, never a project, group or
person.
Atlassian's Forge platform keeps its own records of the app's runs, and shows them to us for the past 30 days only.

## Who sees it

Wrenkit sees the app's usage figures (how much computing the app used) in Atlassian's developer console.
We hold nothing of yours outside Atlassian, so we have nothing of yours to sell or share.

## Data processing

Atlassian processes the app's data under the Forge Terms and Atlassian's data processing addendum, and we have no other
processor.

## When you uninstall

The app keeps nothing, so there is nothing of yours left to delete when you uninstall it.

## Contact

support@brendenbushman.com.
