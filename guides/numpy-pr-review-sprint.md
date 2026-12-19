---
layout: default
title: NumPy Triage and PR Review Sprint Guide
permalink: /guides/numpy-pr-review-sprint/
---

<section class="hero">
  <p class="eyebrow">Contribution guide</p>
  <h1>NumPy triage and PR review sprint</h1>
  <p class="lede">A starting point for the <a href="/meetups/acm-ieee-pydata-holiday-open-source-coding-session/">December 19 holiday open-source coding session</a>.</p>
  <p class="lede"><a href="https://hackmd.io/@inessapawson/rJ8E87NbXx">Sprint tracker</a> - add your contributions throughout the day.</p>
</section>

<section class="meetups-section event-detail-copy" markdown="1">

## Ground rules

- The [NumPy Code of Conduct](https://numpy.org/code-of-conduct) and the [PyData Code of Conduct](https://pydata.org/code-of-conduct/) apply.
- Prioritize quality over quantity. Taking the time to thoroughly review a pull request or triage an issue benefits the project and your development as a contributor.

## Schedule

- **Kickoff (first 60 min of the event):** introductions, development environment setup (follow the step-by-step instructions in the [Contributor Guide](https://numpy.org/doc/stable/dev/development_environment.html)).
- **Working session:** pair newcomers with experienced contributors.
- **Share-out (last 60 min of the event):** what we closed, unblocked, or learned. Record every item touched in the [sprint tracker](https://hackmd.io/@inessapawson/rJ8E87NbXx) so follow-ups don't get lost.

## Before you start

- Read the [NumPy Contributor Guide](https://numpy.org/doc/stable/dev/index.html#devindex).
- Read the [NumPy AI policy](https://numpy.org/devdocs/dev/ai_policy.html).

**TL;DR** NumPy allows the use of AI-powered tools, but contributors remain fully responsible for their contributions. You must understand and be able to explain your changes. Please don’t use AI to communicate on your behalf, we want to hear your own thoughts!

## Issue triage

For each issue you pick up:

1. **Reproduce** it on the latest release and on `main`. Post a minimal reproducer and the output of `np.show_runtime()` to help maintainers diagnose environment-specific problems.
2. **Check for duplicates** and link related issues or PRs.
3. If the issue is already fixed, not reproducible, out of scope, or a usage question better suited to the forum, recommend for closing.
4. **Leave one summary comment** ending with *"Triaged at the PyData STL sprint"*.

### Useful searches on the [NumPy issue tracker](https://github.com/numpy/numpy/issues)

- Issues with no replies: `is:issue is:open comments:0`
- PRs awaiting first review: `is:pr is:open draft:false review:none`

## Pull request review

Start with small, docs, and test PRs that are waiting for a first review. For each one, check:

- It addresses the linked issue and nothing more.
- Tests cover the change.
- Docstrings and docs are updated.
- User-facing changes include a release note in `doc/release/upcoming_changes/`.
- CI is green, or the failure is understood and unrelated.
- AI use is disclosed, as the AI policy requires.

**Review etiquette**

- Start your review by highlighting what works well and thanking the author for their contribution.
- Use [GitHub's suggestions](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) for small fixes.
- For inactive PRs, politely follow up with the author. If there is no response within 2 weeks, feel free to take the lead in moving the PR forward, make sure the original author receives credit (use `Co-authored-by: Name <email@example.com>`).

## Issues reserved for the PyData STL sprint

[Browse issues reserved for the sprint](https://github.com/numpy/numpy/issues?q=is%3Aissue+state%3Aopen+label%3Asustain-2026).

If you have some experience contributing to open source and are an advanced NumPy user, feel free to pick one of these issues to work on and submit a pull request.

</section>
