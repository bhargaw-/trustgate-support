# TrustGate privacy policy

Last updated: 16 December 2026

TrustGate is a Jira and Confluence app that runs on Atlassian Forge. It has no servers of its own and does not send
data to third parties.

**What it reads.** When you run a scan, TrustGate reads the Jira issues in scope, including their comments, change
history and links. It uses this data to produce the result and does not keep a copy of it.

**What it stores.** In Atlassian Forge storage, for each project:

- your policy settings, including the chosen Confluence space ID
- the latest 25 audit snapshots: project key, release name, framework, pass mark, time, totals, the key, score and
  verdict of each issue, a SHA-256 digest, the report link, and the Atlassian account ID of the person who ran the scan
- if you create the sample data: its progress, meaning the keys of the sample issues and the time it was started

TrustGate does not store names or email addresses in Forge storage.

**Error logs.** When something fails, TrustGate writes the error to the Atlassian Forge app log, which the developer can
read to fix problems. An error can contain a project key, an issue key or title, or a page title. Your administrator can
turn off the developer's access to these logs at admin.atlassian.com.

**What it creates when you ask it to.** Jira subtasks, sample data, and Confluence reports. Reports contain issue
summaries, assignee names and the name of the person who created the report. They are stored in your own Jira and
Confluence, where your permissions apply and you can delete them.

**Rovo.** If you use the TrustGate agent or its tools, scan results are passed to Atlassian Rovo, or to an AI client
that your administrator has connected. Their own terms apply.

**Contact.** Open an issue at https://github.com/bhargaw-/trustgate-support/issues. Issues are public, so do not include
confidential data.
