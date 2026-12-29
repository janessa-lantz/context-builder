# Config

The answers from [setup](setup.md). Every job reads this file. Setup fills it in, and a person can edit it at any time. Only settings a job reads go here: no setup dates, run dates, or progress.

| Setting | Value |
|---------|-------|
| **Workspace** | [GitHub or Notion. See [setup-github.md](setup-github.md) or [setup-notion.md](setup-notion.md).] |
| **Company** | [Company name] |
| **Domain** | [company.com, plus any separate blog, docs, or changelog domains] |
| **Run day and time** | [For example, Monday 7:00 America/Chicago. Add it once the weekly run is scheduled.] |
| **Transcript source** | [`folder` (transcripts are dropped into sales-calls/transcripts/ by hand), or the connected tool, such as a meeting-notes tool or call recorder] |
| **Which calls count** | [For example, external calls with prospects or customers. Leave out internal meetings.] |
| **Report** | Saved in the workspace's reports (always on) |
| **Email the report** | [No, or the address to send it to] |
| **Post the report to Slack** | [No, or the channel] |
