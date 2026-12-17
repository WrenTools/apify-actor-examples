# Group Permission Report for Jira: documentation

Jira administrators have asked Atlassian since 2019 for one list of the projects a group can reach and the permissions
it holds in each: the feature request JRACLOUD-71967, "Group usage - List of project permission per group", is still
gathering interest.
This app is that list, for Jira administrators.

## Questions people ask

**Which projects can this group see in Jira?**
Pick the group, and the report lists every project where the group holds a permission, Browse projects among them, with
the route that grants each one.

**Does it find a group that only reaches a project through a project role?**
Yes: when a scheme grants a permission to a project role, the report reads that role's members in each project, and
lists the project only where the group is one of them.

**What about "any logged-in user" and public grants?**
Those reach every group, so the report lists them for every group, with the route "Any logged-in user" or "Anyone,
including anonymous".

**Can I give the result to an auditor?**
Yes: download it as a CSV file, one line per project, permission and route, with the projects that could not be checked
at the end.

## Turn it on

1. Once the app is installed, open Jira's settings, then **Apps**, then **Group permission report**.
2. Only a Jira administrator can run the report: it asks Jira first whether you hold Administer Jira.
   There is nothing to set up, and nothing to turn on.

## Run the report

1. Type part of the group's name under "Group name contains", press **Find groups**, and pick the group.
2. Press **Run report**.
   The report reads your projects at most 25 at a time, fewer when your permission schemes take long to read, and shows
   each page as it comes in.
3. The line above the table says how many projects it has read and how many the group reaches.
4. When it has read every project, the CSV file appears above the table: press its download button to save it.

## What it shows

One row per project, permission and route.
The routes are:

| Route | What it means |
|---|---|
| Group in the permission scheme | the project's permission scheme grants the permission to the group itself |
| Project role | the scheme grants it to a project role, and the group is in that role in this project; "Via" names the role |
| Application access | the scheme grants it to an application's users, and the group gives that application; "Via" names the application |
| Any logged-in user | the scheme grants it to every logged-in user, the group's members among them |
| Anyone, including anonymous | the scheme grants it to everyone, signed in or not |

A group is matched by its id, so a group renamed since the grant was made is still found, and another group with the
same name is not.
Each project is read from its own permission scheme.

## What it does not show

Grants to one person, to the project lead, to the reporter, to the assignee or to a custom field are not routes for a
group, so the report leaves them out.
A project role that holds only people, not the group, grants the group nothing.

## Projects it could not check

If the report cannot read a project's permission scheme, a project role or application access, it lists the project as
"Not checked", with the reason, on the page and in the file, and never as a project the group does not reach.

## The CSV file

Its columns are Project key, Project name, Permission, Permission key, Route and Via.
A cell that a spreadsheet would run as a formula starts with an apostrophe, so it opens as plain text.
The file is made in your browser and saved straight to your computer.

## Limits

- If Jira asks the app to slow down for a few seconds, the report waits and goes on by itself; if Jira asks for longer,
  it stops with a message, and **Continue** reads the rest.
- Group search shows at most 20 groups: type more of the name to narrow it.
- The report shows the permissions as they are when you run it, and keeps no history.

## What it never does

It never changes anything in Jira: every permission it asks for only reads.
It keeps nothing and sends nothing outside Atlassian.
