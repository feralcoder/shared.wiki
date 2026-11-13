## Up Links
### Public
[[feralcoder public Home|Home]]<br>

### Private
[[(private) Top Level Wiki|https://github.com/feralcoder/workstation/wiki]]<br>
[[(private) Feralcoder IT|https://github.com/feralcoder/workstation/wiki/feralcoder-IT]]<br>


## [[feralcoder CODE|CODE]]
[[garden-tools|CODE: garden-tools]]<br>
[[fcdocs|CODE: fcdocs]]<br>
[[fcenv|CODE: fcenv]]<br>
[[MusicMind|CODE: MusicMind]]<br>

# cornucopulator / AI_Tools
cornucopulator is the collection of tools and resources required to build, operate, and extend itself.

cornucopulator is built on the [[garden / catalog|https://github.com/feralcoder/shared/wiki/CODE:-garden-tools]] system.  It is the catalog, and AI_Tools is the garden instance which is my whole collection of AI tools and knowledge.

AI_Tools is 2 different things at the same time, used together:
- A branch named AI_Tools of the cornucopulator repo, the 'main' of my AI Tools work
- A garden named AI_Tools of the catalog named cornucopulator - see 'Operation' notes

# Bootstrapping
To check out the _existing_ shared AI_Tools garden on a particular location:

```
# 1. Clone the catalog repo
git clone git@github.com:feralcoder/cornucopulator.git catalog-cornucopulator
cd catalog-cornucopulator

# 2. Initialize submodules defined by the catalog (incl. garden-tools)
git submodule update --init

# 3. Stand up the AI_Tools garden — creates the garden worktrees and
#    clones the child repos defined in .garden-catalog
./garden-tools/scripts/garden-init.sh AI_Tools ~/Workspace/repos/GARDENS/cornucopulator/AI_Tools garden/AI_Tools
```
That produces:

- ~/Workspace/repos/GARDENS/cornucopulator/AI_Tools — garden worktree on garden/AI_Tools with all submodules checked out on their target branches
- ~/Workspace/repos/GARDENS/cornucopulator/AI_Tools-main (or {name}-main) — the read-only base mirror worktree

```
cd ~/Workspace/repos/GARDENS/cornucopulator/AI_Tools
./garden-tools/scripts/garden-refresh-base.sh --include-utility --execute   # pull bases, merge up
./garden-tools/scripts/garden-push-state.sh --include-utility --execute     # push state (dry-run without --execute)
```

# Operation
Implemented on the [[garden / catalog|https://github.com/feralcoder/shared/wiki/CODE:-garden-tools]] system, 'main' branch of the cornucopulator repo is for catalog (the abstract collection) management.  Our user-equivalent of 'main' (for the 'AI_Tools' garden, a physical instance of the catalog) is in the 'AI_Tools' branch.  Other branches may also be used functionally, but the _identity_ AI_Tools is stable in configurations created and used by [[garden-tools|https://github.com/feralcoder/shared/wiki/CODE:-garden-tools]].<br>

See [README.catalog.md](https://github.com/feralcoder/cornucopulator/blob/main/README.catalog.md) for catalog overview, clone instructions, and garden bootstrap.

See [PROJECTS.catalog.md](https://github.com/feralcoder/cornucopulator/blob/main/PROJECTS.catalog.md) for the submodule manifest and garden definitions.

CODE: https://github.com/feralcoder/cornucopulator

WIKI: https://github.com/feralcoder/cornucopulator/wiki