+++
date = '2027-01-14'
draft = false
title = "Claude built it. I decided."
description = "Claude wrote the code for my podcast app. What it couldn't do was decide what the app should be, or whether a build was good enough to ship."
tags = ['ai-agents', 'ai-in-practice', 'lessons-learned']
images = ['who-did-what_wide.png']
+++

![A flow of six steps building Queuecumber: draft requirements (me), draft pull request, automatic review and fix the findings (Claude), test on a real phone and merge (me). Below, a note about going back to the pull request when it didn't hold up on the phone.](who-did-what_wide.png)

Claude wrote the code for my podcast app. What it couldn't do was decide what the app should be, or whether a build was good enough to ship.

Honestly, I'd sort of given up on the podcast apps I knew. So I set out to build the one I wanted to use myself. [Queuecumber](/posts/queuecumber-is-out/) went from the first pull request on 3 December to App Store approval on 16 December. Under two weeks, 115 pull requests, and it runs on iPhone, iPad, Apple TV and CarPlay.

The code, the issues and the reviews are all [on GitHub](https://github.com/tn8or/QueueCumber), if you want to check my homework.

## The setup

It was fairly plain:

- I wrote the requirements as issues on a board in itsaplan.
- Claude took one issue per thread, opened a draft pull request, had it reviewed automatically, fixed what came back and told me when it was ready.
- I installed the build from TestFlight, used it, and merged it myself.

One issue, one thread, one pull request. That kept each change small enough to look at properly, and it meant I always knew what a build was supposed to have changed.

## Green isn't the same as ready

The last step is the one I wouldn't hand over, and two things showed why.

Video seeking worked perfectly in the synthetic tests. In the car, where a video podcast just plays as audio, a seek took several seconds, because the phone had to stream a new part of the video. To keep things smooth, the audio carried on playing while it fetched. Which meant that when you pressed "skip 30 seconds", nothing happened that you could notice. So now it pauses until it has found the new spot. Slightly less smooth, but you can feel that it reacted. No test would have told me that. Driving did.

Then App Review on Apple TV turned down the background audio capability I'd asked for, because it hadn't shown up when they tried the app. CI was green, the build was fine, and it still wasn't ready. I recorded a video showing how it works and sent it back for review.

The same went for security. CodeQL and Aikido findings were gone through rather than waved past, because a green check only tells you the check ran.

## The calls that have a price

Some decisions aren't code at all. No analytics, no tracking and no server mean I don't know how people use the app. No server also means sync only runs through the user's own iCloud. Those are product decisions, and the cost is mine to accept.

So far, feedback comes through the support page and text messages, because I know some of the first users personally. That works while it's small. But without telemetry from people's devices, I can't look over anyone's shoulder when something goes wrong, so I'm waiting with some excitement for the first really tricky bug report.

## The boring bits that paid off

- CI started on my MacBook Air, moved to GitHub-hosted runners, and ended up as a mix of the two for capacity. It only runs the tests for the platform that changed.
- The App Store screenshots are generated in CI, with made-up shows, in both languages and on every device. Nobody has to redo them by hand when the UI changes.

## Would I do it differently?

Not much, so far. The interesting part starts now: there's an Android version in the works, built against the same shared tests. If the idea holds, those tests should keep the two apps behaving like one product. If it doesn't, I'll find out soon enough.

If you're on Android 10 or newer and want to help find out, I'm looking for testers. Join the [test group](https://groups.google.com/g/queuecumber-test/about), and you'll hear from me when the test is ready.

## One thing to steal

Write the requirement as an issue before you ask for code. If you can't describe what good looks like, the agent can't build it, and you won't be able to tell whether it did.
