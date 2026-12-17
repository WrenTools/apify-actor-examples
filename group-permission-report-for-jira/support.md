# Group Permission Report for Jira: support

Write to **support@brendenbushman.com** with your site's address, the group you chose, and what you expected and saw.

- We answer within 5 business days, and within 24 hours when Atlassian marks a request critical.
- Security reports go to the same address, with the subject "Security", and we treat them as critical.
- We never ask for your password, an API token, or access to your site: the app needs none of them, because it calls
  Jira through Atlassian's Forge platform, as the administrator who opened the report.

If the report says "Only a Jira administrator can run this report.", the person who opened it does not hold Jira's
Administer Jira permission, which the report needs before it reads anything.

If it says "run the report again in a moment", Jira asked the app to slow down for longer than a few seconds; wait a
moment, then press Continue to read the rest.

If a project is listed as "Not checked", the report could not read its permission scheme, a project role or application
access, and the reason beside it says why: which call failed and Jira's answer code, or what came back missing.
