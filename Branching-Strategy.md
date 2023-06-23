This page aims to document the branching strategy which is used for this project.

TBC - This is a live document, and work in progress! It welcomes contributions from all contributors!

- The branching strategy proposed is a modified Git Flow strategy
- All reverse integrations will be carried out via pull requests, after code review.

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
