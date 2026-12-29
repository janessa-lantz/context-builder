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
| **Qualified calls** | [The canon's icp component decides fit. Add anything else here, such as a minimum company size, or "Nothing to add."] |
| **Blog ideas** | [Off, or where they go: `folder` (content-ideas/blog/), or the team's content library, with its status names for idea, in progress, published, and dismissed] |
| **New blog ideas a week** | [For example, 3] |
| **Content themes** | [Optional. The themes blog ideas are sorted into, or "None."] |
| **CEO posts** | [Off, or the CEO's (or another executive's) name and title] |
| **CEO channels** | [Each channel, with its angle and audience. For example: LinkedIn, business impact first, for executive buyers; X, technical, for practitioners.] |
| **CEO post destination** | [`folder` (content-ideas/ceo-posts/), or the connected social scheduling tool, with the CEO's profile for each channel and the label for suggestions] |
| **New CEO post ideas per channel a week** | [For example, 2] |
| **Report** | Saved in the workspace's reports (always on) |
| **Email the report** | [No, or the address to send it to] |
| **Post the report to Slack** | [No, or the channel] |
