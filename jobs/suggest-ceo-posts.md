# Job: suggest-ceo-posts

**When:** Step 6 of [weekly-run](weekly-run.md), after suggest-blog-posts, if config turns CEO posts on, or on demand: "Suggest CEO posts," or with a lens or a slice, such as "Suggest CEO posts: objections," "for fintech," "for CFOs," or "last 30 days."

**Needs:** Access to the workspace. If config names a social scheduling tool as the destination, a connector to it that can read posts and ideas and create ideas. Its post analytics are needed only for the "fresh take on a winner" lens.

**Reads:** [config.md](config.md); the [canon](../canon/); everything new since the last run, as in [suggest-blog-posts](suggest-blog-posts.md); blog ideas; every CEO post idea, dismissed or archived ones included; and the CEO's own posts from the last 90 days, with their analytics when the tool has them.

**Writes:** CEO post ideas only, in [content-ideas/ceo-posts/](../content-ideas/ceo-posts/) or the social tool config names: new ideas, and updates to the header of existing ones. Never a scheduled post, a calendar entry, a new label, or a new field.

## Steps

1. **Pick this run's lenses:** the three standing lenses, plus the next rotating lens after the one in last week's run log, or the lens named on demand (see [Ways to find topics](../content-ideas/ceo-posts/README.md#ways-to-find-topics)).
2. **Gather** what's new since the last run, labelling every call and judging each prospect's fit (see the [content-ideas README](../content-ideas/README.md)). Then read every CEO post idea and the CEO's posts from the last 90 days, so the job doesn't suggest what's already been posted, and knows which posts did best.
3. **Run each lens** and write down the points it finds. One post makes one point. The same point on two channels is two ideas.
4. **Match** each point against existing ideas and the CEO's recent posts. Add evidence to a matching open idea. Skip a point that matches a dismissed or archived idea, or one the CEO already posted (unless the fresh-take lens found new material and 30 days have passed). Create a new idea only when nothing matches.
5. **Copy every quote from the transcript,** never from a summary. A line from the CEO keeps their exact words; if the draft edits it, quote the original in Whose words.
6. **Set the signal** (see [Signal](../content-ideas/README.md#signal)).
7. **Write each new idea** in the format of [ceo-post-template.md](../content-ideas/ceo-posts/ceo-post-template.md), with a full draft in the CEO's voice. In a social tool, create it on the CEO's profile for that channel with config's label, and put only the header lines in its notes: no Evidence section.
8. **Create at most the number of new ideas per channel per week that config sets** (two if it doesn't say), highest signal first. Fresh takes count toward it. There's no limit on adding evidence. If nothing is strong enough, write "Quiet week."
9. **Save** the way the workspace's setup file says. In GitHub, commit as `suggest-ceo-posts <YYYY-MM-DD>: <N> new, <N> updated`. Ideas in a social tool are saved there; the commit covers only what changed in the workspace.

## Done when

- [ ] Every point found this week added evidence to an existing idea, created a new one, or was skipped as covered, already posted, or dismissed.
- [ ] Every idea touched has Signal and Last updated set to today.
- [ ] Every quote was copied from a transcript, and every line from the company's people says whose words it is.
- [ ] Every call used is labelled, and nothing a customer said about the company itself became an idea.
- [ ] No copy or title names or describes a customer, prospect, partner, or call, and nothing includes pricing or deal terms.
- [ ] In a social tool, the notes hold only header lines, with no account, call, or relationship details.
- [ ] Every fresh take links its original post, adds material the original didn't have, and comes at least 30 days after it.
- [ ] No more new ideas per channel than config allows, each with a Key.
- [ ] Nothing scheduled, and no change to the copy, title, or labels of an existing idea.

## Report

Which lenses ran, and the next rotating lens. The top posts the fresh-take lens looked at, with their engagement rate and whether new material turned up (or "Skipped: no analytics"). New ideas per channel with their signal, first line, lens, and link. Ideas whose signal went up, and ideas that got new evidence. When the destination is a social tool, the call-level evidence for each idea (account, relationship, call link, quote), since it stays out of the tool. Account feedback (not content).
