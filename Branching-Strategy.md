This page aims to document the branching strategy which is used for this project.

TBC - This is a live document, and work in progress! It welcomes contributions from all contributors!

- The branching strategy proposed is a modified Git Flow strategy
- All reverse integrations will be carried out via pull requests, after code review.
- Always perform a forward integration from the target branch before raising a pull request*
- Always perform a forward integration from the target branch before completing a pull request*

*To ensure merge conflicts are handled in the feature / collab branch

## Branches

| Branch Name | Branched From | Prefix | Purpose | When Deleted? |
|-------------|---------------|-------|---------|---------------|
| main        | N/A | N/A     | Should represent the code in the production environment at all times | Never |
| develop     | `main` | N/A    | Should represent all of the fully developed features and non-hotfix bug fixes that are not yet released to production, and hence not yet merged to `main`. Should always be runnable code. | Never |
| collab    | `develop` | `collab/` | A "collaboration branch", used as a sub-develop branch for a large feature which is built up from two or more small features. Should always be runnable code. Always branched from `develop`. Merged back into `develop`, via a pull request, when the full feature is complete.| After final merge in to `develop` |
| feature | `develop` or a colab | `feature/` | Used to develop a single feature in its entirety. branched from either `develop` or a collab branch. Merged back into its parent branch, either `develop` or a collab, via a pull request, when the full feature is complete. | After the final merge into the parent, either `develop` or a collab. |
| bugfix| `develop` or a colab | `bugfix/` | Used to fix a non-time critical bug. Branched from either `develop` or a collab branch. Merged back into its parent branch, either `develop` or a collab, via a pull request, when the full bugfix is complete. | After the final merge into the parent, either `develop` or a collab. |
| hotfix | `main` | `hotfix/`| A branch for applying hot-fix patches to the `main` branch. Branched from `main`. | After merge |
||||||


:warning: The graph below is a WIP!!!


```mermaid
gitGraph
    commit id: "Initial Commit"
    commit tag: "1.0.0"
    branch develop
    commit
    branch "feature #1"
    commit
    commit
    checkout develop
    branch "feature #2"
    commit
    checkout develop
    merge "feature #2"
    checkout "feature #1"
    commit
    merge develop
    checkout develop
    merge "feature #1"
    checkout main
    merge develop id: "pull request"
    commit tag: "1.0.1"
    checkout main
    branch "Hotfix #11"
    commit
    checkout main
    merge "Hotfix #11"
    commit tag: "1.0.2"
    checkout develop
```

## Branch name format

The suggested format for branch names is:
`<branch-type-prefix>/<issue-number>_description-of-the-work`

### Branch Type Prefix
Refer to the branch prefixes in the table above. In some IDEs the prefix will be shown as a folder, allowing similarly prefixed branches to be grouped together.

### Forward Slash
What it says on the tin. The slash delimits for the folder from the rest of the branch name.

### Issue Number
Relates to the number of the issue the branch is for

## Underscore
The underscore character

### Description of the Work
What is says on the tin. A short but descriptive summary of the feature or bug

### Example

- feature/25_add-sorting-for-user-list
- hotfix/99_fix-failing-user-search


# Commits
## General Rules:
* Commit messages should include the issue number with a `#` so to be able to link to the associated issue
* Commit messages should be descriptive enough to describe the change but not too wordy
* Commit messages should include the type of the change.
* Commit messages should include the scope of the change


## Commit Format
Commits to git should be in the format:
`#<issue-number> - type - (scope) - comment`

### example:
`#456 - bugfix - (UI, API and Domain) - fix issues where logged in used is shown as logged out`

Where the segments are defined as:

| Segment | Description | Example |
| ------- | ----------- | ------- |
| # | Always a hash, so the issue number will link||
| Issue number | Follow the hash immediately with the commit number so commit messages can be linked to the parent issue | 456 |
| Type | The type of action the commit is for. See Type table. Written in lower case. | `bugfix`, or `merge` |
| Scope | The scope of the solution which is covered for the commit. Wrapped in parenthesis. Multiple areas can be specified. "all" can be specified if the whole stack is affected by the commit. Written in lowercase | (infrastructure) |
| Comment | A descriptive comment for what the commit contains. Use full English. Capitalisation and punctuation is preferred. | Merge from `develop` into `main` |

### Type
| Type | Description |
|------|-------------|
| bugfix | A change to fix a bug in the `develop`, a collab or a feature branch. |
| build | A change to build configuration or frameworks. NPM, etc. |
| config | A change to configuration settings |
| docs | A change to documentation |
| feature | A change which introduced a new feature |
| hot fix | A bug fix to the main or release branch |
| perf | A change to improve performance |
| merge | A merge from one branch to another |
| refactor | Refactoring, for example changing code structure without changing behviour |
| style | A change to the appearance of the UI |
| test | A change to a test, unit, integration, UI |

### Scope
| Scope | Description |
|-------|-------------|
| all | Covers all areas of the stack, from UI to database |
| api | Changes to the API layer |
| database | Changes to the database |
| domain | Changes to the domain layer |
| infrastructure | Changes to the infrastructure layer |
| tests | change to the test projects |
| ui | Changes to the UI layer |
