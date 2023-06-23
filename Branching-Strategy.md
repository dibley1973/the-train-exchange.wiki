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
