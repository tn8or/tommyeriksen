+++
date = '2027-01-14'
draft = false
title = "Claude built it. I decided."
description = "Claude wrote the code for my podcast app. What it couldn't do was decide what the app should be, or whether a build was good enough to ship."
tags = ['ai-agents', 'ai-in-practice', 'ways-of-working']
images = ['who-did-what_wide.png']
+++

![A flow of six steps building Queuecumber: draft requirements (me), draft pull request, automatic review and fix the findings (Claude), test on a real phone and merge (me). Below, a note about going back to the pull request when it didn't hold up on the phone.](who-did-what_wide.png)

Claude wrote the code for my podcast app. What it couldn't do was decide what the app should be, or whether a build was good enough to ship.

Honestly, I'd sort of given up on the podcast apps I knew. So I set out to build the one I wanted to use myself, and [Queuecumber](/posts/queuecumber-is-out/) went live in the App Store in December.

## The setup

It was fairly plain:

- I wrote the requirements as issues on a board in itsaplan.
- Claude took one issue per thread, opened a draft pull request, had it reviewed automatically, fixed what came back and told me when it was ready.
- I installed the build from TestFlight, used it, and merged it myself.

One issue, one thread, one pull request. That kept each change small enough to look at properly, and it meant I always knew what a build was supposed to have changed.

## The step I kept

The last step is the one I wouldn't hand over. Video seeking worked fine in the simulator. On a real phone it didn't, and it took several rounds before it was right. Nothing in the pull request would have told me that. Using the thing did.

The same went for security. CodeQL and Aikido findings were gone through rather than waved past, because a green check only tells you the check ran.

## The calls that have a price

Some decisions aren't code at all. No analytics means I don't know how people use the app. No server means sync only runs through the user's own iCloud. Those are product decisions, and the cost was mine to accept.

## The boring bits that paid off

- CI started on my MacBook Air, moved to GitHub-hosted runners, and ended up as a mix of the two for capacity. It only runs the tests for the platform that changed.
- The App Store screenshots are generated in CI, with made-up shows, in both languages and on every device. Nobody has to redo them by hand when the UI changes.

## What's left for the human

If you're handing the building to an agent, what's left is knowing what good looks like, and checking it on the real thing.
