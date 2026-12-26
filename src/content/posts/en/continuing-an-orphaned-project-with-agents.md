---
ref: continuing-an-orphaned-project-with-agents
lang: en
title: "Continuing an orphaned open-source project with agents, and keeping the decisions"
description: "How agents helped me pick up kinesis, a Mac app for the Meta Neural Band: reviewing forks, triaging issues and translating the interface, while merging, posting and testing stayed with a person."
date: 2026-12-29T07:00:00+01:00
author: "Erik Weisser"
tags: [wearables, agents, open-source]
---

![Preview of speaker notes in the lens of smart glasses, with the current slide below and buttons to try the gestures](/images/blog/continuing-an-orphaned-project-with-agents-1.png)

*The interactive glasses preview on the kinesis-v2 project page. It is a prototype; it has not run on real glasses.*

Open source has a quiet failure mode: a useful project stops moving. Pull requests wait, issues collect the same question, and forks each fix a piece of it on their own. I ran into that with [kinesis](https://github.com/callbacked/kinesis), a Mac app by callbacked and Alex that turns gestures on the Meta Neural Band, an EMG wristband, into Mac controls. Its last commit is from 1 October 2026, and it did not pair with the newer firmware on my band.

I continued it as [kinesis-v2](https://github.com/weisser-dev/kinesis-v2). Most of the work happened with coding agents. This post is about where they helped and where I did not let them decide.

## What the agents did

Picking up a project is mostly reading. That is where agents were the clearest win for me (opinion):

- **Forks.** Of 20 forks, five had commits of their own. One agent cloned each candidate, cherry-picked its commits onto the current code, ran the build and the tests, and reported which ones applied, which conflicted and why. Three forks made it in: recorded keyboard shortcuts and push-to-talk holds, a name-based lookup of the band's handwriting settings, and back, forward and scroll actions (built). A Linux port and a CI-only fork did not.
- **Issues.** Another agent read the four open issues against the code and proposed answers, each with what is fixed and what is not verified on hardware.
- **Translation.** Four agents translated the interface into German, Spanish, Russian and Chinese in parallel, and a script checked that every format placeholder survived (built). The app follows the Mac's language (built).

## What stayed with me

The agents could propose; a few things they could not do on their own:

- **Posting on someone else's repository.** Comments on the original pull requests and issues went out only when I had asked for them, and I picked the wording for the pull requests. Each says where the work went and what is verified, nothing more.
- **Taking code from other people.** A clean cherry-pick is not a decision to merge. I chose which forks to take, and their authors stay in the commit history and the credits.
- **Saying something is done.** The handwriting fix is merged and covered by tests, but not confirmed on every band, and the comments say so. Whether the slides actually move when I swipe was a question only the band on my wrist could answer.

I think this split matters more than the speed (opinion). An agent that reads 20 forks in a few minutes is useful. An agent that posts on 20 repositories under my name without asking is not something I want.

## Where wearables come in

The feature I wanted was presenting without a clicker. kinesis-v2 maps swipes to next and previous slide as plain arrow keys, so it works in PowerPoint, Keynote, PDF viewers and HTML decks (built). The other half of a clicker is speaker notes. Meta describes web apps for Ray-Ban Display as receiving directional input from the touchpad and, when available, the Neural Band as arrow keys, which is enough for a notes view that follows the slides. [Meta: input and navigation](https://wearables.developer.meta.com/docs/develop/webapps/build/input-and-navigation) The preview above is that idea; a version on real glasses is planned.

One limit is easy to miss: pairing the band with kinesis makes the Mac its owner, so the band leaves the glasses until it is paired with them again (built, documented on the [project page](https://weisser-dev.github.io/kinesis-v2/#install)). Using the band for slides on a Mac and notes on glasses at the same time is not possible today.

## Try it

kinesis-v2 is an independent open-source project under the MIT license and is not affiliated with Meta. Every push to its main branch is built and released (built), and the [project page](https://weisser-dev.github.io/kinesis-v2/) shows the glasses preview. OpenAgentix is a collection of private, non-commercial open-source experiments by [weisser-dev](https://github.com/weisser-dev).

## Sources

- kinesis, [original repository](https://github.com/callbacked/kinesis), callbacked, accessed 26 December 2026.
- kinesis-v2, [repository and README](https://github.com/weisser-dev/kinesis-v2#readme) and [project page](https://weisser-dev.github.io/kinesis-v2/), weisser-dev, accessed 26 December 2026.
- Meta, [Web Apps for Meta Ray-Ban Display: Input and navigation](https://wearables.developer.meta.com/docs/develop/webapps/build/input-and-navigation), developer documentation, accessed 26 December 2026.
