
## Graphite

- https://graphite.dev/

## Aviator

- https://www.aviator.co/aviator-vs-graphite

### Reference

https://docs.aviator.co/aviator-cli

- `av stack sync` rebases branches within the current stack and pushes
- `av stack sync --trunk` like above, but also brings the stack up to date with main/master
- `av stack sync --prune` delete branches for merged PRs
- `av stack sync --all --trunk --prune` This is the closest thing to `gt sync`
- `av stack submit` Create and sync PRs for every branch in the current stack
- `av pr create` Create a PR for the current branch
- `av stack branch` Create a new branch off of the current branch
- `av stack branch-commit -b <BRANCHNAME>` Create a new branch and commit the currently staged files (see --help on this one for more options)
- `av stack switch` - stack-aware TUI for switching branches, like `gt checkout`
- move branch (like `gt move <NEW_PARENT_BRNCH>`)
  - go to the branch you want to move
  - `git rebase <NEW_PARENT_BRANCH>`
  - `av stack sync --parent <NEW_PARENT_BRANCH>`

### Useful aliases
```
alias avpr='av pr create'
alias avb='av stack branch'
alias avbc='av stack branch-commit'
alias avc='av commit'
alias avs='av stack'
alias avco='av stack switch'
alias avsync='av stack sync --prune'
alias avsub='av stack submit'
```

## Other

- https://github.com/luqven/gh-stack
- https://github.com/ezyang/ghstack
- https://github.com/cli/cli/issues/5626