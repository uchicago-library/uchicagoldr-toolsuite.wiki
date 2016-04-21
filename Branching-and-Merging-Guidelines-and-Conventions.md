!!! Note !!!

While the LDR tool suite code base is under rapid development these may not be followed to the letter.
They represent the plan for future development as it becomes feasible to implement these guidelines.

## Branch Structure
The repository will always contain at least two branches:

- master: The primary stable code release
- dev: A working development build of the code

The **dev** branch is the only primary branch that should ever be branched from during
the course of regular development. From the dev branch developers should create
a "feature" branch or a "bug fix" branch named to be indicative of the branch
contents (commit messages should provide more granular information). Care should
be taken to abide by the scope provided by the branch name when committing work.

Feature branches should be prefixed with "FEATURE:" and bugfix branches should be prefixed with "BUGFIX:".

Branch structures of feature/bug fix branches are left to the discretion of the author of the
feature or bug-fix. These branches should be properly merged before a pull request back into
dev is issued.

When the time has come for a merge of the development branch into the stable branch
a new branch will be made from dev, dev-finalization-[ISO 8601 date]. This branch
will have finalizing work done in it and will then be merged into the master branch.

### Edge Cases
- Hotfixes: Hotfixes should be named as such and be branched and merged
into the master branch when necessary.
  - Hotfixes should subseqeuntly be merged into the dev environment

---

## Merge Requirements

The following requirements should be met before a pull request is made for the
corresponding scenario.

### $featurebranch -> dev

- A feature is present and functioning
  - if necessary applicable version numbers have been bumped
- In line documentation abides by the standards set out in link\_to\_inline\_doc_specs
- unit tests exist for testing new functionality in the ```tests``` directory
- If necessary the UML diagram has been updated to accurately reflect new functionality / relations

### dev-finalization-[ISO 8601 date] -> master

- A synopsis of new features has been added to the pull request
- Project wide versions have been bumped appropriately
- Tests have been audited
- In-line documentatin has been audited
- New in-line html docs have been generated
- There is an existing corresponding wiki dev branch ready to be pulled into the wiki master in tandem with this merge, if documentation requires updating.