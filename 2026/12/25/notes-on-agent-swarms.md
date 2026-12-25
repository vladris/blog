# Notes on Agent Swarms

This post is a follow up to my [Notes on Software
Factories](https://vladris.com/blog/2026/11/22/notes-on-software-factories.html)
post. In the previous post I talked about setting up the software factory,
bottlenecks, and best practices. In this post I want to reflect on agent swarm
behavior.

Over the past couple of months I used agent swarms for a couple of very large
refactors, with sessions running around the clock for days or weeks.

The topology I've been using is multiple [dev
boxes](https://devbox.microsoft.com/), each hosting about two long-running
agents. Depending on what the agents do, the number can vary. Two was mostly
to avoid CPU contention for Rust builds.

## Coordination

The big labs use agent swarms too. I don't know if models are specifically
trained for this, but they do a great job of coordinating. What I mean by
this is I name one of the agents the coordinator and I only interact with
it - it owns distributing work to the rest of the fleet. What I noticed is
the coordinator knows how to set this up without me giving it any directions
or special tools.

For one project I ran in Azure DevOps, it used the ADO issue tracker to
coordinate. For GitHub, it used GitHub issues. Workers post updates on an
issue until it hits the comment limit, then they move to a new issue. They
heartbeat so the coordinator can tell me when an agent is down. It's quite
an interersting setup and it worked for long running tasks. And, again, all
of this was designed by the coordinator agent without my steering. This leads
me to believe that, indeed, the best thing we should plan to do in the long
term is to get out of the model's way (the [Pi](https://pi.dev/) philosophy).

The coordinator always ends up scheduling a handful of recurring tasks for
itself: one to periodically check in on fleet status and assing work, one to
send me an update on Teams etc. Then it runs in a loop, processing the scheduled
tasks in turn and keeping the show going.

## Manual Setup

I set up the fleet manually, which is something I ended up regretting. On each
devbox, I ran GitHub Copilot CLI and asked the coordinator for a prompt to paste
into the new session. This prompt usually included the agent's identity,
toolchain setup instructions, and how to report in.

The main reason I did this automatically is I started small then ended up having
to add more and more boxes.

The reason I started regretting it is I ended up spending a lot of time on
keeping everything running. For example, a dev box might restart automatically
to install an update; a GitHub Copilot CLI session might crash etc. There are
many failure modes and running a fleet of many boxes means every few hours
something needs attention.

## Swarm Control Plane

What I really need is a swarm control plane, which I started building now and
I plan to deploy on my next large project. This would handle all the areas
where I had to spend time manually keeping the fleet going.

For example: environment should be containerized per project. Each project has
its own toolchain requirements. These can go inside a container and spinning up
an agent would mean pulling the container image and running. A local deamon
that restarts the containers on a box after reboot.

Another example: PAT rotation. GitHub PAT can live inside an Azure key vault and
PAT rotation can be done automatically across the fleet.

My goal is to have to run a single scrips on a fresh dev box and have everything
work seamlessly afterwards, including downloading and booting containers,
starting agents, and joining them to the fleet.

## Other Gotchas

On one hand, I was impressed how well the coordinator juggled everything: I
could chat with it and steer it while at the same time it constantly checked in
on all the works, assigned tasks, handle releases and so on.

On the other hand, it made some pretty silly mistakes. For example the PR queue
ended up clogged, with agents putting up PRs but not merging, to the point where
work started getting duplicated. Open unmerged PRs contained work that other
agents were redoing since it didn't land on main.

Another one was validation: too many rounds of validation on any change ended
up costing a lot of time.

I had to keep an eye on how things progress and nudge the coordinator to improve
the process.

I used Opus 5.5 with a large context window for these efforts. I have not tried
other models so can't tell if there are better ones but, as I said, I was quite
impressed with how Opus handled this.

One thing I did not get a chance to experiment with yet is multiple swarms
collaborating on a project. The current setup works well for myself and the
swarm I spun up, but if someone else wants to join the project it would disrupt
things since the coordinator needs visibility on everything that is going on.

I expect there is some better multi-player design that enables collaboration
between different swarms but that might be a topic for a future blog post.

## Conclusions

I got a glimpse at the future of software engineering and it is fascinating.

The projects I used swarms for are not trivial. They would've historically
required huge human engineering effort.

Models are good at organizing swarms very much out-of-the-box. Dozens of
agents can divvy up the work and make fast progress on large projects.

What's missing, at least in my current setup, is a control plane to keep
everything running. I am planning on building something for this as I am
positive I will be using swarms more and more going forward.
