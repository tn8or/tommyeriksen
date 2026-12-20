+++
date = '2026-12-21'
draft = false
title = "Queuecumber is out"
description = "A free, open source podcast player for iPhone, iPad, Apple TV and CarPlay that builds your queue on your device. No account, no analytics, no server."
tags = ['ai-agents', 'ai-in-practice']
images = ['queuecumber-site_wide.png']
+++

![The Queuecumber website: "Your podcasts, lined up and kept to yourself." Next to it, an iPhone shows the app's Up Next queue, with checkmarks for no account, no tracking, no Queuecumber server and open source.](queuecumber-site.png)

Queuecumber is out on the App Store.

[![Download on the App Store](app-store-badge.svg)](https://apps.apple.com/app/id6842800112)

To be honest, I'd sort of given up on the podcast apps I knew. So I built the one I wanted to use myself.

## What it does

It's a free podcast player for iPhone, iPad, Apple TV and CarPlay, and it builds your queue for you. Finish an episode, and the show moves up. Skip one and it moves down. It also picks up the topics of each episode from titles and show notes, so Up Next can line up new episodes about things you actually care about, across series.

The rest is what you'd expect from a podcast app, plus a few things I wanted myself:

- Search through Podcast Index and Apple
- Import from Apple Podcasts via a Shortcut, and OPML export if you want to take your subscriptions elsewhere
- Pick up the last episode where you left it, also on another device
- Video podcasts, with scrubbing
- English and Danish

![The Topics view of Up Next on an iPhone: new episodes from different shows, each marked with a topic you like, such as privacy, nature or science.](topics.jpg)

## What it doesn't do

All of that happens on your device. No account, no analytics, no ads, no tracking, and no Queuecumber server. Sync is optional and runs through your own private iCloud, which I can't read.

If it's free, am I the product? No. It's just good, old-fashioned open source. The code is [on GitHub](https://github.com/tn8or/QueueCumber) under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).

## How it was built

I built it in under two weeks with Claude as my development team: I set the direction and made the calls, Claude wrote the code, the tests and the pull requests, and I tested every build on my own phone, in the car and on the TV before it shipped. More about how that worked in a later post.

## Try it

It's at its best in the car: with CarPlay, your Up Next queue is right there on the dashboard.

I hope it's useful to others too. If you find a bug or miss something, [open an issue on GitHub](https://github.com/tn8or/QueueCumber/issues). That's where I'll look first.

[Get it on the App Store](https://apps.apple.com/app/id6842800112), or read more at [queuecumber.dk](https://queuecumber.dk).
