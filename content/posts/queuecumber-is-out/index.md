+++
date = '2026-12-21'
draft = false
title = "Queuecumber is out"
seoTitle = "Queuecumber is out: a private, open source podcast app"
description = "A free, open source podcast player for iPhone, iPad, Apple TV and CarPlay that builds your queue on your device. No account, no analytics, no server."
tags = ['ai-agents', 'ai-in-practice']
images = ['queuecumber-site_wide.png']
+++

![The Queuecumber website: "Your podcasts, lined up and kept to yourself." Next to it, an iPhone shows the app's Up Next queue, with checkmarks for no account, no tracking, no Queuecumber server and open source.](queuecumber-site.png)

I wanted a podcast app that works out what I want to hear next, by itself. Without selling me as the product along the way.

So I built one. Queuecumber is out on the App Store, free, for iPhone, iPad, Apple TV and CarPlay.

[![Download on the App Store](app-store-badge.svg)](https://apps.apple.com/app/id6842800112)

## What it does

You subscribe and listen, and it does the sorting:

- Finish an episode, and the show moves up. Skip one, and it moves down. Stop halfway to play something else, and nothing counts against it.
- It picks up the topics of each episode from the title and show notes. Once a topic has held your attention across a couple of shows, new episodes about it line up in their own Topics list.
- Every so often, it slips in a show you haven't heard for a while, so the queue doesn't shrink to your three favourites.
- Downloads follow the queue, so the next few episodes are on the phone before you need them.

The rest is what you'd expect from a podcast app, plus a few things I wanted myself:

- Search through Podcast Index and Apple
- Import from Apple Podcasts via a Shortcut, and OPML export if you want to take your subscriptions elsewhere
- Pick up the last episode where you left it, also on another device
- Video podcasts, with scrubbing
- English and Danish

![The Topics view of Up Next on an iPhone: new episodes from different shows, each marked with a topic you like, such as privacy, nature or science.](topics.jpg)

## Why it stays on your phone

The privacy part is what makes that possible rather than creepy. All of the ranking and tagging happens on your device. No account, no analytics, no ads, no tracking, and no Queuecumber server. Sync is optional and runs through your own private iCloud, which I can't read. Search goes to Podcast Index and Apple, which is the one place something you typed leaves the phone.

If it's free, am I the product? No. It's just good, old-fashioned open source. The code is [on GitHub](https://github.com/tn8or/QueueCumber) under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).

## How it was built

I built it in under two weeks with Claude as my development team: I set the direction and made the calls, Claude wrote the code, the tests and the pull requests, and I tested every build on my own phone, in the car and on the TV before it shipped. More about how that worked in a later post.

## Try it

It's at its best in the car: with CarPlay, your Up Next queue is right there on the dashboard.

Not there yet: reordering Up Next by hand and pinning shows.

On Android 10 or newer? A version is on its way, and I'm looking for testers. Join the [test group](https://groups.google.com/g/queuecumber-test/about), and you'll get an email when the test starts.

I hope it's useful to others too. If you find a bug or miss something, [open an issue on GitHub](https://github.com/tn8or/QueueCumber/issues). That's where I'll look first.

[Get it on the App Store](https://apps.apple.com/app/id6842800112), or read more at [queuecumber.dk](https://queuecumber.dk).
