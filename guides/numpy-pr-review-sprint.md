---
layout: default
title: NumPy PR Review Sprint Guide
description: A practical guide to reviewing NumPy pull requests and exploring open bug reports at the PyData St. Louis holiday coding session.
permalink: /guides/numpy-pr-review-sprint/
---

<section class="hero">
  <p class="eyebrow">Contribution guide</p>
  <h1>NumPy PR Review Sprint</h1>
  <p class="lede">A starting point for the <a href="/meetups/acm-ieee-pydata-holiday-open-source-coding-session/">December 19 holiday open-source coding session</a>.</p>
</section>

<section class="meetups-section event-detail-copy" markdown="1">

## Start here

Our main activity is **reviewing open NumPy pull requests**. You can contribute useful feedback even if you do not plan to write code. Read [NumPy's contribution guide](https://numpy.org/doc/stable/dev/) and its [review guidance](https://numpy.org/contribute/#reviewing-pull-requests), then open the [NumPy pull request list](https://github.com/numpy/numpy/pulls). Pick a PR whose topic you understand, or ask someone at the session to pair with you.

Before commenting, read the PR description, linked issue, existing discussion, and any contributor guidance. Check whether the change addresses the stated problem, whether tests cover the important cases, and whether documentation needs updating. If you can run the code locally, follow the setup and test instructions in NumPy's guide. Leave specific, constructive comments that explain what you observed and how the author can act on it. If you cannot verify a behavior, phrase it as a question.

## Explore open bugs

NumPy calls its bug label **`00 - Bug`**. Open the [issue tracker filtered to open bug reports](https://github.com/numpy/numpy/issues?q=is%3Aissue+is%3Aopen+label%3A%2200+-+Bug%22). Read the report and discussion before choosing one. Look for a clear reproducer, expected versus actual behavior, and whether anyone is already working on a fix. You can help by confirming the behavior, narrowing the reproducer, checking the documentation, or linking a relevant PR. Avoid posting a duplicate issue or claiming a fix without checking the existing conversation.

For a guided coding task, also browse [issues labeled Sprintable](https://github.com/numpy/numpy/issues?q=is%3Aissue+is%3Aopen+label%3ASprintable). NumPy uses that label for issues suitable for a sprint with guidance; difficulty varies.

## Before you leave

Share a concise summary of your review or investigation with your working group. If you posted on GitHub, include the PR or issue link so others can follow up. A thoughtful question, a confirmed reproducer, or a useful review comment is a contribution.

</section>
