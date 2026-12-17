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

To be honest, I'd sort of given up on the podcast apps I knew. So I built the one I wanted to use myself.

## What it does

It's a free podcast player for iPhone, iPad, Apple TV and CarPlay, and it builds your queue for you. Finish an episode, and the show moves up. Skip one and it moves down. It also picks up the topics of each episode from titles and show notes, so Up Next can line up new episodes about things you actually care about, across series.

The rest is what you'd expect from a podcast app, plus a few things I wanted myself:

- Search through Podcast Index and Apple
- Import from Apple Podcasts via a Shortcut, and OPML export if you want to take your subscriptions elsewhere
- Pick up the last episode where you left it, also on another device
- Video podcasts, with scrubbing
- English and Danish

## What it doesn't do

All of that happens on your device. No account, no analytics, no ads, no tracking, and no Queuecumber server. Sync is optional and runs through your own private iCloud, which I can't read.

If it's free, am I the product? No. It's just good, old-fashioned open source. The code is on GitHub under the Mozilla Public License 2.0.

## How it was built

I built it in a few weeks with Claude as my development team: I set the direction and made the calls, Claude wrote the code, the tests and the pull requests, and I tested every build on my own phone, in the car and on the TV before it shipped. More about how that worked in a later post.

I hope it's useful to others too.

[queuecumber.dk](https://queuecumber.dk)
