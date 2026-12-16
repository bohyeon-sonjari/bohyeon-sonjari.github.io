---
layout: default
title: "Claude Code kept 0 of 12 older decisions"
---
Previous: [I was about to give up on running a sub-agent on 6GB. Then I got a 35B model running on it.](6gb-moe)

# 60+ compactions into one Claude Code session, the summary had kept 0 of 12 older decisions

*Notes from building [Sonjari](https://github.com/sonjari/sonjari), a free, open-source local agent.*

I run one long Claude Code session (Opus 5.5, desktop) on a Windows agent project. It started on Sep 30, with CLAUDE.md and auto memory on, and by Oct 21 it had been compacted 62 times.

I expected the compaction summary to keep the decisions we made along the way. So I checked.

## What I found

- I took a stretch from about 10 compactions back and listed 12 decisions we made there.
- The current summary had 0 of the 12.
- Our memory files had about 8. The other 4 were nowhere.
- The most recent stretch was fine: 20 of 21 items were in the summary.

Recent work survives. It's the summary of a summary of a summary that quietly drops the older stuff.

The 4 we lost were not small: a one-line product positioning we had agreed on, a design call about where to do some backend cleanup, a bug we had tracked down, and how to answer one specific comment. I only noticed because I asked "what did we decide about X?" and Claude had to piece the answer back together.

## What we're trying

We built a feature for this in our local agent Sonjari, called Scribe (shipped in 0.4.30, off by default). While Sonjari is idle, it reads the Claude Code transcript on my own GPU and writes cards: what we decided, what we dropped, what's left to do. Each card has the line number and a word-for-word quote, and it's handed back to Claude right after a compaction.

In real use, the cards came back after a compaction and my working rules survived it. But we haven't measured how many decisions survive with versus without it yet, so I can't give you a number.

How do you keep decisions alive in long sessions? A hand-written decision log, a hook before /compact, or just shorter sessions?

(The agent we're building is Sonjari. It's free and open source: https://github.com/sonjari/sonjari)
