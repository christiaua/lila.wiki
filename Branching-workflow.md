# Branching workflow
There are two main branches, `develop` and `master`, in this repository. Contributors will not be authorized to push commits directly to these two branches as they are protected. Please create an appropriate branch and a pull request once the changes are complete.

## `master`
The `master` branch is the reference branch, and must always be stable and deployable. This way, most changes on master must not be reverted and the history of the branch must not be re-written. 

As the current development team does not require continuous deployment, the `master` branch can be deployed when the administrator decides to release a newer version of the software.

## `develop`

`develop` is the “work in progress” branch: it is where all current development occurs. It is basically an integration branch: its goal is to receive all the new code, as soon as it’s ready to be merged and to see if all the latest changes are compatible with each other.
As new (possibly breaking) changes are being merged continually,`develop` is not alway stable. Before releasing, we should ensure the branch is in a stable state, before freezing the code and merging it to `master`.

## Branch name

All branches pushed to our GitHub repository have to respect the following convention. It must start with either:  feature, bugfix, or hotfix. This is followed by a `/`  and then lowercase letters or numbers, containing a short descriptive name for your branch. Otherwise, an error will be displayed in your terminal indicating that the commit was rejected and that your branch name needs to be valid.

The branch types have different purposes:

- `feature`: a new functionality to be integrated;
- `bugfix`: fix for a low-priority bug, or a bug currently affecting `develop`;
- `hotfix`: fix for a high-priority bug currently affecting `master`.

Example branch names:

- `feature/add_friend_button`
- `bugfix/friend_button_dark_mode`
- `hotfix/remove_infinite_loop`

## Pull requests

Pull requests for `feature` and `bugfix` branches must target `develop`, while pull requests for `hotfix` branches and `develop` should target `master`.

We need the following for a pull request to be merged:
- All GitHub actions must pass;
- At least one maintainer has to review the code and approve the PR.

### Pull request template

Remove non applicable sections for each pull request. 

```
🔖 Description
- (short description of what the PR does, and related Github issues)

⚠️ Important things to check
- (precise particular topics where you need a precise feedback)

🧱 Features
- (list of new features made possible by this PR)

🔨 Fixes
- (list of fixes done by this PR)

⚙️ Refactoring
- (list of technical tasks done by this PR. Basically they are 
   non functional and non-fixes tasks you wish to highlight).

🧪 How to test
- (some context for the reviewer, steps to reproduce a bug, etc.)
```

## Commit message

The title of the commit should be less than 50 characters. If necessary, the commit could include a body if more information about the commit is necessary such as references or issues solved.

The title of your commit should be able to complete the following sentence: **If applied, this commit will _your commit title_.**

Examples.
```
[BUGFIX] Fix the alignment of the chess board

```
```
[FEATURE] Add color palettes to the main page


Add a button allowing the user to toggle the color palette. 
Currently, this feature only supports dark and light modes.
```

## Stale branches

Branches which have not been updated in the last 12 months are considered stale, this timeframe can be updated to better suit lila's workflow. This avoids clutter in the repository. If the given feature that you are working on will be postponed, consider rebasing the branch if it’ll be done in the future. Otherwise, if no commits have been pushed to the branch within a year, the following script ran once a month will delete your stale branch.

Usage:

```
chmod +x delete.sh
./delete.sh
```