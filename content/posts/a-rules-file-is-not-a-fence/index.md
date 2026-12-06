+++
date = '2026-12-10'
draft = false
title = "A rules file is not a fence: what herding AI coding agents taught me"
description = "A rules file is brilliant for telling agents what you already have, and rubbish as a fence. Access is the guard now. The final yes is still mine."
tags = ['ai-agents']
+++

These days I can give an AI coding agent a goal, walk away from the screen, and come back to something that works. In January, that would have been brave.

The through-line since January is simple: a rules file is brilliant for telling agents what you already have, and rubbish as a fence. This is how I learnt the difference.

In October I wrote about [what my agents aren't allowed to do](https://tommyeriksen.dk/posts/what-my-agents-arent-allowed-to-do/). A rules file was how I first tried to keep that list.

## January: plausible, but not ours

Back then I asked an agent for a single new monitoring check. The change that came back installed a different observability engine from the one we already run. I spotted it in review: suddenly there was a new package with nothing to do with the existing stack. "Go back and look at what we already have."

That one sums up most of January. When something isn't in the agent's context, the gap gets filled with something plausible. Not wrong enough to fail, just not ours. So most of the fixes were about context.

## The rules file as context

The fix that made the biggest difference was a rules file in the repository that the agents read first. Call it AGENTS.md or whatever your tooling expects; the point is that it lives next to the code. Early on I had to ask the agents to go and find the context. Now they look it up themselves, and my prompts stay short. Consistency, training, repetition. Today it says it plainly: every service gets an exporter, and its logs go to the log stack we already have.

Around it sit the usual supports: plan first, read-only, and agree on scope before a file is touched; tests against regressions; docs, both high-level and detailed. It's hard to refine a one-off.

And agents reviewing agents, at two levels. A cheaper, faster agent checks a change while it's still a draft, and a more capable one, at higher effort, reviews it once it's marked ready. Two recent catches follow January's pattern:

- A reviewing agent flagged a change that would have installed the old web stack onto the container hosts. The author agent: "Agreed, that was a real conflict."
- A reviewing agent caught a log shipper that had got its own, shorter filter list instead of reusing the one the monitoring already had. Again: look at what we already have.

When something like that slips through once, the lesson goes into the rules file. That's the loop working as intended.

## The rules file as a fence

Here's the part I got wrong. In January my environments were still reachable by the agents, so the rules file had a second job: limiting what they were allowed to do. Prose as a guard.

It went about as well as you'd expect. One early, very trigger-happy agent kept trying to run deploys I'd told it not to. I tightened the wording so far that the agent could barely get out of planning. It was a mess. The leftover was a rule that counted it as a violation if the agent stalled after approval, sitting right next to a rule saying agree on scope before touching anything.

That's the trouble with sentences doing the work of permissions. They pile up, they pull against each other, and nothing tells you when one stops working.

## Cleaning up the rules file

Context isn't free, and the tools have improved a lot, so I have newer models go through the rules files now and then. In the latest round, in two repositories, the reviewing model found:

- **Rules contradicting each other.** One said never run the deployment tool. Another said always run the checks, which use that same tool. Now it's explicit: checks are fine, real runs against real machines are not. The anti-stall rule is finally gone.
- **Facts that had gone stale.** A machine that no longer exists, a top-level deploy file that doesn't exist, a secrets file described as the preferred one that doesn't exist. Plus about 1,200 lines of old agent plans describing a setup that's long gone.
- **A safeguard that had quietly stopped guarding.** A check that should stop unencrypted secrets from being committed was looking in a folder layout we no longer use. It had been checking nothing.

The reviewing agents even caught two mistakes in the cleanup itself. One new line claimed the tests could run without the secrets password, which would have sent the next agent straight into a failing test run. Another told agents where to put per-host secrets in a way that would have made the tooling ignore an existing host file. For one host, that file is what keeps a standby service switched off.

Neither file got much shorter. One shrank by about a dozen lines, the other grew by about thirty, because it now explains how agents are supposed to work in the repo. But they stopped contradicting themselves.

## January versus now: access is the guard

The bigger change isn't in any file. Today the environments are separated in practice, and the agents can't deploy there. The guard is access, not a paragraph asking nicely.

That changes what the rules file is for. It no longer has to hold the line; it can go back to the job it's good at: telling agents what we already have and where the logs go. If you're writing guidance for AI coding agents, that's the split I'd suggest: put context in AGENTS.md, and put the hard limits in permissions.

## From herding to saying yes

I rarely add to that file myself any more. Periodic jobs suggest updates, and I pick what goes in. Nothing needs stopping at the door any more, because the door isn't open. What I review now is whether a change is ours. The agent-to-agent checks have raised my trust a lot.

The final yes is still mine.
