# Contributing to the project

This is a small hobby project maintained by a group of friends and currently not marketed in any way, so first of all, congratulations and heartfelt thanks on finding such an obscure piece of software and on top of that, wanting to contribute.

**Before proceeding any further make sure you follow the [code of conduct](https://github.com/softgitron/potku-console/wiki/Code-of-conduct) in all your contributions.**

Follow the following links to get info on specific ways you can contribute:

[If you want to report a bug or suggest a feature, go here](#opening-an-issue)

[If you want to work on an existing issue, go here](#working-on)

[If you have a bug you want to fix or a feature you want to implement yourself, go here](#creating-a-new-feature-or-fixing-a-bug-with-no-issue)

---

## Opening an issue

---

When reporting a new bug or suggesting a new feature, opening an issue is the way to go. The core team treats accepted issues as tickets in a backlog, so if you don't want to implement the fix or feature yourself, write a good issue that gets approved into the development queue.

Use the provided issue templates and fill the description to the best of your ability. With bugs pay specific attention to the steps to reproduce and with feature suggestions, the user story.

Issues that are accepted into the development backlog get a specific tag depending on their priority level. You can check your issues for the tag to know whether they have been reviewed and accepted into the development backlog.

---

## Working on an issue

---

If you want to work on an existing issue, feel free to do so. However, when making a pull request, make sure to link the issue you worked on. Also make sure your pull request only concerns one issue, as bigger pull requests are too big for reviewing and will get automatically declined citing the reason "pr concerning more than one issue".

To make sure your pull request will get approved, make sure it fulfills all the [qualities of a good pull request.](#the-qualities-of-a-good-pull-request) The pull request will be merged if it is [approved.](#getting-a-pull-request-approved)

---

## Contributing code with no existing issue

---

Making a pull request that fixes an unreported bug is accepted, as long as the pull request fullfills all the [qualities of a good pull request.](#the-qualities-of-a-good-pull-request) However, new feature implementations into the project are always to be considered by project maintainers. Thus if you want to implement a feature without a ticket, fork the repository, and implement the feature in your own fork.

If want to get your feature included in the main project, you have to go through [submitting a new issue.](#opening-an-issue) You can create a draft pull request linked to the issue before the issue is accepted into development, just make sure to only make the actual pull request after the issue is accepted into development. Don't forget to adhere to the [qualities of a good pull request.](#the-qualities-of-a-good-pull-request)

---

## The qualities of a good pull request

---

* Name should be "Fix #ISSUENUM - ISSUENAME"
  * Exception: bug fixes contributed without an existing issue should emulate the issue naming format, prefixed with "Fix"
* The pull request comment should explain the main content of the pull request in more depth.
* All debatable decisions made and other relevant information should be included in the pull request comment.
* Pull request fixes one, and only one, issue.
* The code adheres to the [style guide.](https://github.com/softgitron/potku-console/wiki/Code-style)

---

## Getting a pull request approved

---

At the moment we do not have automated testing in the repository workflow, but that will be added. Before that an approved code review from 2 project maintaners is required. Merging approved requests is the responsibility of project maintainers.