+++
# The homepage (WEBS-33): this guide, then the newest posts (layouts/home.html).
# Title and meta description come from params.seo.homeTitle and
# params.description in hugo.toml. /start-here/ was its old address.
aliases = ['/start-here/']
heading = 'Cloud & platform architect, geek at heart'
+++

Hi, I'm Tommy Eriksen, a senior cloud and platform architect in Denmark. I've spent 25 years on infrastructure and platforms: building them, running them and deciding where they should go next. Eight of those years were in Danish banking technology, where I led departments and owned platforms supporting more than 20% of Danish banking customers. Today I own GitHub and Palo Alto Cortex Cloud and govern AWS and Azure at Lundbeck, and I'm the infrastructure architect behind We Are Falcon's live-TV software, where AI agents write a good part of the infrastructure code and I own the architecture and the guardrails.

Most of what I write here comes back to two questions. Underneath both sits the same rule of thumb: if a decision is expensive to redo, a human makes it.

## How do you let AI agents do real work without handing over the responsibility?

- [Making myself redundant?]({{< ref "posts/making-myself-redundant" >}})
- [What my agents aren't allowed to do]({{< ref "posts/what-my-agents-arent-allowed-to-do" >}})
- [A rules file is not a fence]({{< ref "posts/a-rules-file-is-not-a-fence" >}})
- [Brilliant at filtering, rubbish at being you]({{< ref "posts/ai-and-job-applications" >}})

## How do you set a platform direction that actually lands in production?

- [The backup that needed the network]({{< ref "posts/the-backup-that-needed-the-network" >}})
- [Why I'm suspicious of an empty queue]({{< ref "posts/suspicious-of-an-empty-queue" >}})
- [From dead box to log in]({{< ref "posts/from-dead-box-to-log-in" >}})

## And a bit of the person behind it

- [The day we got phished]({{< ref "posts/the-day-we-got-phished" >}})

## Things I'm building on the side

- [Queuecumber](https://queuecumber.dk/) is a podcast app that guesses what you want to hear next, so you don't have to fiddle with a queue. It does the guessing on your own device, and it doesn't sell you as the product. Free on the App Store for iPhone and iPad, and [open source](https://github.com/tn8or/Queuecumber).
- [Late Developer](https://latedeveloper.dk/) is an app for the photos you took and forgot about. It goes through your library on the phone, picks out a few good ones and develops them while you are busy. Still in the darkroom, for iPhone and Android.
- [Rootcellar](https://rootcellar.dk/) is an [open-source](https://github.com/tn8or/rootcellar) backup app for Mac and Windows, currently in development. It will make encrypted backups to your own storage with restic and email you when something needs attention.

If you'd rather follow along, I'm on [LinkedIn](https://www.linkedin.com/in/toeriksen/) and [Bluesky](https://bsky.app/profile/tommyeriksen.dk).

For the full background, see [About]({{< ref "about.md" >}}) and my [CV]({{< ref "cv.md" >}}).
