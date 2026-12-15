---
layout: post
title: 'The REPL: Issue 147 - November 2026'
date: 2026-12-14 16:45:23.000000000 -08:00
categories:
- web
- writing
- postgres
excerpt_separator: "<!-- more -->"
syndicated:
- platform: bluesky
  url: https://bsky.app/profile/ylan.segal-family.com/post/3n4oawmapf52d
  date: '2026-12-14 17:03:15 -0800'
---

### [Introducing Adaptive Dark Mode](https://webkit.org/blog/18541/introducing-adaptive-dark-mode/)

Extensions already do this, but I love that Apple is building it into Safari. Maybe I can retire my custom Userscripts CSS and its single use case: [My Personal GMail Dark Mode][dark_gmail].

[dark_gmail]: {% post_url 2024-12-20-my-personal-gmail-dark-mode %}

### [Writing as a thinking tool](https://muratbuffalo.blogspot.com/2026/11/writing-as-thinking-tool.html)

This quote captures the spirit of the whole post:

> If you think without writing, you only think you're thinking.
> -- Leslie Lamport

In the age of AI, I type a lot to agents, but less in my own notes, which used to be the engine of my reasoning. I still need to find a way to keep writing down my thoughts, because writing forces you to clarify what you want to say.

Relatedly, I hate it when people send me voice memos. They are always more verbose and rambling than they need to be. They save the sender the time it takes to draft a few connected sentences, at the expense of the receiver, who has to piece the ramblings together. You can't skim them the way you skim text. Automatic transcripts help a bit, but they drive the point home: they are painful to read.

### [A database per git worktree that barely uses any disk space](https://paagman.dev/postgres-18-database-per-worktree/)

This technique is fantastic: an elegant solution for working with worktrees, which are themselves great because they give each agent its own environment. In projects where I am not on Postgres 16.8, I use a less elegant workaround: a script that stops the cluster, copies the database files with copy-on-write (safe because the cluster is stopped), and starts a new cluster pointed at the copy for the worktree. It works, but I recommend the solution in the post.
