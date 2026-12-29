# Blog ideas

One file per idea, `<key>.md`, built from [blog-idea-template.md](blog-idea-template.md). See [blog-idea-example.md](blog-idea-example.md) for a finished one. The [suggest-blog-posts](../../jobs/suggest-blog-posts.md) job writes them. The rules every idea follows are in the [content-ideas README](../README.md).

## Where ideas live

- **In GitHub,** in this folder, one file per idea.
- **In Notion,** as rows in a Blog Ideas database, with the idea as the row's page.
- **If the team already keeps a content library** (a Notion database, a spreadsheet, a content calendar), config names it, and ideas go there as rows. Titles start "Suggested: ", and the job uses the library's existing fields and statuses. It never adds a field, a view, or a status.

## Statuses

| Status | What the job may do |
|--------|---------------------|
| `idea`, `in progress` | Add evidence. On ideas the job created, it may also refresh the header, Why this topic matters, and Limits. On ideas a person wrote, it only adds or updates the Evidence section at the end, and changes nothing else. |
| `published` | Nothing. The piece now counts as covered when checking for gaps. |
| `dismissed` | Nothing, ever. Don't raise the idea again, even if new evidence turns up. |

Only a person changes the status. A person dismissing an idea can add a line at the top, `Dismissed: [reason]`, which the job reads before deciding whether a new topic is the same idea.

In a content library, map these to the library's own statuses in config (for example, "💡 Idea" for `idea`, "Dismissed" for `dismissed`).

## Matching a topic

A topic is one question a reader wants answered or one point worth making. Five calls asking the same thing are one topic with five pieces of evidence. Check each topic against every idea, whatever its status, and against the [blog index](../../content-index/blog/) and [other content](../../content-index/other/):

- **Already published:** skip it, unless buyers describe it in different words from the published piece. Then it's a new-angle idea that links to the piece.
- **Matches an open idea:** add the evidence there.
- **Matches a dismissed idea:** drop it.
- **Nothing matches:** create a new idea at low signal.

## Themes

If config lists content themes, each idea gets one. A topic that fits none leaves Theme empty and adds a New theme candidate line. On the first run of each month, the report rolls up open ideas by theme, and flags any new-theme candidate that now has three or more ideas.
