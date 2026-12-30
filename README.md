# Rust Lang Research

Research notes from people working on the design of the Rust language.

Members of the Rust Project use this blog to share ideas that are still taking
shape. Its goals are to

* **Build a foundation for discussion**: Each post should accurately represent
  an idea that can serve as the basis for discussion. Write so that people
  working on related areas in language design can understand, now and in the
  future.
* **Be from the Project, for the Project**: Posts are submitted by
  active members of lang goals or subteams. That group is also the intended
  audience.
* **Embrace imperfection**: Posts capture an author's thinking at one point in
  time, not official lang team decisions or accepted proposals. Favor writing
  things down over perfection or absolute truth.

We encourage project working on language research to cross-post here from their
personal blogs. This blog is meant to aid discoverability, not divert effort
away from something that is already working.

### When should I submit a post?

You might submit a post if you're working on a lang goal and:

* A design meeting or Zulip discussion led to some important outcomes that are
  only clear to a few people at the moment.
* You've fleshed out an idea to a point where you think it's a promising
  direction, and you've asked 1-2 people whose opinions you trust for feedback.
* You explored one direction long enough to find problems that anyone who
  pursues it in the future should know about.
* You notice that active design discussions keep referencing an idea that was
  never captured on the blog.

If you are a community member not directly working on a project goal, please do
not submit posts here unless asked by someone working on that goal. You are
welcome to share them in Zulip instead.

### What about project goal updates?

Project goal updates are for iterative high-level updates about a project goal.
Use this blog when you want to dive deeper into a design topic (typically 1000
words or more), or to help document a design concept that you expect will be
referred to in the future.

When you write project goal updates, it's a good idea to summarize the topic of
recent blog posts about the project goal and their contribution.

## Writing a post

Add a Markdown file under `content/`:

```toml
+++
title = "My idea"
date = 2026-11-01
authors = ["Your Name"]
description = "A one or two sentence summary."
[taxonomies]
tags = ["some-topic"]
[extra]
# All optional:
goals = ["field-projections"]   # project goals this post is about
discussion = "https://rust-lang.zulipchat.com/#narrow/..."  # Zulip topic for feedback
cross_post = "https://example.com/my-original-post"       # becomes rel=canonical
# updated = 2026-11-10        (top-level, next to `date`)
# superseded_by = "/newer-post/"
# audience_banner = false     # hide the "written for Project members" note
+++

Your post here.
```

### Project goals

List the [project goals](https://goals.rust-lang.org/) a post is about in
`extra.goals`. Use the goal's slug, i.e. its file name in
[rust-lang/goals](https://github.com/rust-lang/goals/tree/main/src) without the
period: `field-projections`, not `2026/field-projections`.

- Any slug the goal has had works. Goals that carry over between periods keep
  their tracking issue, so `in-place-initialization` (2025h2) and `in-place-init`
  (2026) are the same goal and share one page at `/projects/in-place-init/`.
- If a slug was used by two different goals, CI asks you to pick one with
  `slug@period`, e.g. `macro-improvements@2026`.
- `goals#395` (the tracking issue) also works.

Each goal with posts gets a "research project" page under `/projects/`.

### Cross-posting

If the post also lives on your own blog, set `extra.cross_post` to its URL. The
original stays the canonical copy for search engines.

Please link back from the original to the post's research project page (e.g.
`https://rust-lang.github.io/lang-research/projects/field-projections/`) or a
tag page. Readers who find your post through search can then discover related
posts by other authors.

### Merging

Anyone with write access to this repository may merge their own post once CI passes.

## Building

The site is built with [Zola](https://www.getzola.org/) (v0.23.6). Its
templates are derived from [blog.rust-lang.org](https://github.com/rust-lang/blog.rust-lang.org);
see [UPSTREAM.md](UPSTREAM.md).

```sh
zola serve --open
```

If you use [mise](https://mise.jdx.dev), `mise run serve` (and `mise run zola`)
use the pinned Zola version and generate project goal data automatically.

The site builds without project goal data, but goal links and goal pages only
appear after you generate it:

```sh
mise run goals

# run periodically to pull the latest goals and regenerate
mise run goals-update
```

Or you can run it manually:

```sh
git clone --depth 1 https://github.com/rust-lang/goals .goals-checkout
cargo run -p goals_index -- .goals-checkout

# run periodically to pull the latest goals and regenerate
git -C .goals-checkout pull
cargo run -p goals_index -- .goals-checkout
```

## License

Like the main Rust blog, this content is licensed under either of
[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option. By submitting
a post you agree to license it under these terms.
