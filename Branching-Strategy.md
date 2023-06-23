This page aims to document the branching strategy which is used for this project.

TBC - This is a live document, and work in progress! It welcomes contributions from all contributors!

- The branching strategy proposed is a modified Git Flow strategy
- All reverse integrations will be carried out via pull requests, after code review.

## Branches

| Branch Name | Prefix | Purpose | When Deleted? |
|-------------|--------|---------|---------------|
| main        |        | Should represent the code in the production environment at all times | Never |
| develop     |        | Should represent all of the fully developed features and non-hotfix bug fixes that are not yet released to production, and hence not yet merged to `main`. Should always be runnable code. | Never |
| collab    | `collab/` | A "collaboration branch", used as a sub-develop branch for a large feature which is built up from two or more small features. Should always be runnable code. Always branched from `develop`. Merged back into `develop`, via a pull request, when the full feature is complete.| After merge to `develop` |
| feature | `feature/` | Used to develop a single feature in its entirety. branched from either `develop` or a collab branch. Merged back into its parent branch, either `develop` or a collab, via a pull request, when the full feature is complete. | After merge to parent, either `develop` or a collab. |
| hotfix | `hotfix/`| A branch for applying hot-fix patches to the `main` branch. Branched from `main`. | After merge|
|||||

```mermaid
gitGraph
    commit id: "Initial Commit"
    commit id: "Tag: 1.0.0"
    branch develop
    commit
    branch "feature #1"
    commit
    commit
    commit
    checkout develop
    merge "feature #1"
    checkout main
    branch "Hotfix #1"
    commit
    checkout main
    merge "Hotfix #1"
```
