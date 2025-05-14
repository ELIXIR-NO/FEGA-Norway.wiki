## Audience

This FAQ is intended as an internal resource for people working on the FEGA Norway source code in this mono repo.

## Commits
* How to name new branches
* How to write commit messages

## Pull Requests

- How to [name PRs](https://www.conventionalcommits.org/en/v1.0.0/):  type<scope>: description
- How to merge PRs:  First “rebase” (if necessary) then use “merge commit”

## Versioning Conventions

- How to bump minor/major versions.
- How to edit commit message in case of a mistake.

## Various
* How to increment the minor/major version number of an artifact (rather than the automatic patch-increment)
* SpotlessCheck and spotlessApply

## Secrets
* Where are the keys
* how to rotate them
* Where is the GPG signing key published (public servers)

## GitHub workflows
* Which workflows are triggered when and how

## e2eTest
* Missing parts of how to run e2etest (only available as comments in a merged [PR](https://github.com/ELIXIR-NO/FEGA-Norway/pull/333)#)
* What to do when the e2etest is not working? (not relying on IDE/Intellij)

## Web pages
* How to maintain the FEGA Norway Web Pages (or link to it in the other "FEGA Norway Web pages" repo)

> The FEGA Norway web pages are static web pages maintained in a separate repo (link).
>
> A checked-out version of the web pages must be available in a folder that is mounted by the LocalEGATSDProxy service to serve this content. An update to the content on a web server can then simply be done by pulling updates from GitHub.
>
> NB! Access to the .github folder inside this web-site folder needs to be blocked at nginx or similar level
>
> NB2! Although static, the web-pages have a LS AAI login button integrated needing parameters including redirection to REST API endpoints in the LocalEGATSDProxy service upon completion.