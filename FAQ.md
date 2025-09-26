## Audience

This FAQ is intended as an internal resource for people working on the FEGA Norway source code in this mono repo.

## Commits
* How to name new branches
* How to write commit messages

## Pull Requests

- How to [name PRs](https://www.conventionalcommits.org/en/v1.0.0/):  type<scope>: description
- How to merge PRs:  First “rebase” (if necessary) then use “merge commit”

## Versioning and Tagging Rules

### Components

We have these components:

* **lega-commander**
* **e2eTests**
* **clearinghouse**
* **crypt4gh**
* **tsd-file-api-client**
* **cega-mock**
* **localega-tsd-proxy**
* **mq-interceptor**
* **tsd-api-mock**

### Triggering a New Tag

* A new tag for a component is triggered when there are changes in that component’s path.

### Default Behavior

* By default, when a component changes, the **patch** part of its version is incremented.

### Overriding the Default

* To bump the **major** or **minor** part instead of patch, you must explicitly mark it in a commit message.

#### Supported Formats

```
#major_componentName  
#minor_componentName  
#patch_componentName
```

#### Example

```text
implement getVisa() #minor_clearinghouse
```

This bumps the **minor** version of `clearinghouse`.
Other changed components in the same branch will follow the default patch bump unless explicitly marked.

### Commit Message Check
There is a workflow that validates commit messages for correct _component names_. If your commit message includes #major, #minor, or #patch, the workflow checks that the referenced component name matches an existing component. The workflow fails if there is a mismatch.
### Multiple Components in One Branch

* You can specify bumps for multiple components across different commit messages in the **same branch**.
* Each mentioned component will bump according to the highest specified level (major > minor > patch).
* This allows you to bump versions of different components even if the bump markers are spread across multiple commits.

**Example:**

```text
update encryption #minor_crypt4gh
add new API endpoint #major_clearinghouse
```

This bumps the **minor** version of `clearinghouse` and the **major** version of `crypt4gh`.

### Multiple Components in One Commit

* You can mention multiple components in the same commit message.
* Each mentioned component will bump according to the specified level.

**Example:**

```text
upgrade to Java 25 #major_clearinghouse #major_crypt4gh
```

This bumps the **major** version of both `clearinghouse` and `crypt4gh`.

### Conflicting Bumps

* If multiple bump markers are specified for the **same component** in the same branch, the **highest level** takes effect.

Priority order:

1. **major**
2. **minor**
3. **patch**

**Example:**

```text
refactor X #minor_clearinghouse #major_clearinghouse
or
refactor X #minor_clearinghouse
upgrade X #major_clearinghouse
```

This results in a **major** bump for `clearinghouse`.

### Important note
* As it was said, a new tag for a component is triggered **only when there are changes in that component’s path**.
* If a commit message includes a bump for a component that has **no changes** in that branch, **no new tag will be created** for it.

**Example:**

```text
add new feature #minor_clearinghouse
```

If there are no changes under the `/clearinghouse` path, no new package will be released for `clearinghouse`.


### Forgot to Add a Bump Marker?

If you forget to include a bump marker (e.g. `#minor_clearinghouse`) in your commit message, you have two options before merging:

#### 1. Amend the Commit (recommended if it’s the most recent commit)

Suppose your last commit was:

```text
git commit -m "implement getVisa()"
```

You realize you forgot the bump marker for `clearinghouse`. Amend the commit:

```bash
git commit --amend
```

Edit the commit message to:

```text
implement getVisa() #minor_clearinghouse
```

Then push the updated commit (force-push if the branch was already pushed):

```bash
git push --force
```

Now, when the branch is merged:

* Changes in `/clearinghouse` will trigger a **minor** version bump.
* Other components follow default behavior unless explicitly marked.

#### 2. Add a New Commit (alternative if you don’t want to rewrite history)

If you prefer not to amend, you can create a new commit just for the missing marker:

```text
add missing marker #minor_clearinghouse
```

When the branch is merged:

* The bump marker will still be recognized.
* Other components follow their default behavior unless explicitly marked.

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
* How to maintain the FEGA Norway Web Pages 

> The FEGA Norway web pages are static web pages maintained in a separate repo ([link](https://github.com/ELIXIR-NO/FEGA-Norway-webpages)).
>
> A checked-out version of the web pages must be available in a folder that is mounted by the LocalEGA-TSD-Proxy service to serve this content. An update to the content on a web server can then simply be done by pulling updates from GitHub.
>
> NB! Access to the .github folder inside this web-site folder needs to be blocked at nginx or similar level
>
> NB2! Although static, the web-pages have a LS AAI login button integrated needing parameters including redirection to REST API endpoints in the LocalEGATSDProxy service upon completion.