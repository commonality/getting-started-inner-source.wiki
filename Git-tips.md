[![git logo][git-logo]](git-tips)

> Collection of `git-tips`, want to add your tips? Checkout [contributing.md ![link-external][icon-octicon-link-external]](https://github.com/git-tips/tips/blob/master/contributing.md)

[English](http://git.io/git-tips) | [中文](https://github.com/521xueweihan/git-tips) | [Русский](https://github.com/Imangazaliev/git-tips) | [한국어](https://github.com/mingrammer/git-tips) | [Tiếng Việt](https://github.com/hprobotic/git-tips)

### __Tools:__

[`git-tip`](https://www.npmjs.com/package/git-tip) - A handy CLI to make optimum use of these tips. ([Here in a Docker container ![link-external][icon-octicon-link-external]](https://github.com/djoudi5/docker-git-tip).)

## Table of contents

> ![info][icon-octicon-info] All these commands were tested on `git version 2.7.4 (Apple Git-66)`.

<!-- @doxie.inject start toc -->
<!-- Don’t remove or change the comment above – that can break automatic updates. -->
1. [Everyday Git in twenty commands or so](#everyday-git-in-twenty-commands-or-so)
1. [Show helpful guides that come with Git](#show-helpful-guides-that-come-with-git)
1. [Search change by content](#search-change-by-content)
1. [Remove sensitive data from history, after a push](#remove-sensitive-data-from-history-after-a-push)
1. [Sync with remote, overwrite local changes](#sync-with-remote-overwrite-local-changes)
1. [List of all files till a commit](#list-of-all-files-till-a-commit)
1. [Git reset first commit](#git-reset-first-commit)
1. [List all the conflicted files](#list-all-the-conflicted-files)
1. [List of all files changed in a commit](#list-of-all-files-changed-in-a-commit)
1. [Unstaged changes since last commit](#unstaged-changes-since-last-commit)
1. [Changes staged for commit](#changes-staged-for-commit)
1. [Show both staged and unstaged changes](#show-both-staged-and-unstaged-changes)
1. [List all branches that are already merged into master](#list-all-branches-that-are-already-merged-into-master)
1. [Quickly switch to the previous branch](#quickly-switch-to-the-previous-branch)
1. [Remove branches that have already been merged with master](#remove-branches-that-have-already-been-merged-with-master)
1. [List all branches and their upstreams, as well as last commit on branch](#list-all-branches-and-their-upstreams-as-well-as-last-commit-on-branch)
1. [Track upstream branch](#track-upstream-branch)
1. [Delete local branch](#delete-local-branch)
1. [Delete remote branch](#delete-remote-branch)
1. [Delete local tag](#delete-local-tag)
1. [Delete remote tag](#delete-remote-tag)
1. [Undo local changes with the last content in head](#undo-local-changes-with-the-last-content-in-head)
1. [Revert: Undo a commit by creating a new commit](#revert-undo-a-commit-by-creating-a-new-commit)
1. [Reset: Discard commits, advised for private branch](#reset-discard-commits-advised-for-private-branch)
1. [Reword the previous commit message](#reword-the-previous-commit-message)
1. [See commit history for just the current branch](#see-commit-history-for-just-the-current-branch)
1. [Amend author.](#amend-author)
1. [Reset author, after author has been changed in the global config.](#reset-author-after-author-has-been-changed-in-the-global-config)
1. [Changing a remote's URL](#changing-a-remotes-url)
1. [Get list of all remote references](#get-list-of-all-remote-references)
1. [Get list of all local and remote branches](#get-list-of-all-local-and-remote-branches)
1. [Get only remote branches](#get-only-remote-branches)
1. [Stage parts of a changed file, instead of the entire file](#stage-parts-of-a-changed-file-instead-of-the-entire-file)
1. [Get git bash completion](#get-git-bash-completion)
1. [What changed since two weeks?](#what-changed-since-two-weeks)
1. [See all commits made since forking from master](#see-all-commits-made-since-forking-from-master)
1. [Pick commits across branches using cherry-pick](#pick-commits-across-branches-using-cherry-pick)
1. [Find out branches containing commit-hash](#find-out-branches-containing-commit-hash)
1. [Git Aliases](#git-aliases)
1. [Saving current state of tracked files without commiting](#saving-current-state-of-tracked-files-without-commiting)
1. [Saving current state of unstaged changes to tracked files](#saving-current-state-of-unstaged-changes-to-tracked-files)
1. [Saving current state including untracked files](#saving-current-state-including-untracked-files)
1. [Saving current state with message](#saving-current-state-with-message)
1. [Saving current state of all files (ignored, untracked, and tracked)](#saving-current-state-of-all-files-ignored-untracked-and-tracked)
1. [Show list of all saved stashes](#show-list-of-all-saved-stashes)
1. [Apply any stash without deleting from the stashed list](#apply-any-stash-without-deleting-from-the-stashed-list)
1. [Apply last stashed state and delete it from stashed list](#apply-last-stashed-state-and-delete-it-from-stashed-list)
1. [Delete all stored stashes](#delete-all-stored-stashes)
1. [Grab a single file from a stash](#grab-a-single-file-from-a-stash)
1. [Show all tracked files](#show-all-tracked-files)
1. [Show all untracked files](#show-all-untracked-files)
1. [Show all ignored files](#show-all-ignored-files)
1. [Create new working tree from a repository (git 2.5)](#create-new-working-tree-from-a-repository-git-25)
1. [Create new working tree from HEAD state](#create-new-working-tree-from-head-state)
1. [Untrack files without deleting](#untrack-files-without-deleting)
1. [Before deleting untracked files/directory, do a dry run to get the list of these files/directories](#before-deleting-untracked-filesdirectory-do-a-dry-run-to-get-the-list-of-these-filesdirectories)
1. [Forcefully remove untracked files](#forcefully-remove-untracked-files)
1. [Forcefully remove untracked directory](#forcefully-remove-untracked-directory)
1. [Update all the submodules](#update-all-the-submodules)
1. [Show all commits in the current branch yet to be merged to master](#show-all-commits-in-the-current-branch-yet-to-be-merged-to-master)
1. [Rename a branch](#rename-a-branch)
1. [Rebases 'feature' to 'master' and merges it in to master ](#rebases-feature-to-master-and-merges-it-in-to-master)
1. [Archive the `master` branch](#archive-the-master-branch)
1. [Modify previous commit without modifying the commit message](#modify-previous-commit-without-modifying-the-commit-message)
1. [Prunes references to remote branches that have been deleted in the remote.](#prunes-references-to-remote-branches-that-have-been-deleted-in-the-remote)
1. [Retrieve the commit hash of the initial revision.](#retrieve-the-commit-hash-of-the-initial-revision)
1. [Visualize the version tree.](#visualize-the-version-tree)
1. [Deploying git tracked subfolder to gh-pages](#deploying-git-tracked-subfolder-to-gh-pages)
1. [Adding a project to repo using subtree](#adding-a-project-to-repo-using-subtree)
1. [Get latest changes in your repo for a linked project using subtree](#get-latest-changes-in-your-repo-for-a-linked-project-using-subtree)
1. [Export a branch with history to a file.](#export-a-branch-with-history-to-a-file)
1. [Import from a bundle](#import-from-a-bundle)
1. [Get the name of current branch.](#get-the-name-of-current-branch)
1. [Ignore one file on commit (e.g. Changelog).](#ignore-one-file-on-commit-eg-changelog)
1. [Stash changes before rebasing](#stash-changes-before-rebasing)
1. [Fetch pull request by ID to a local branch](#fetch-pull-request-by-id-to-a-local-branch)
1. [Show the most recent tag on the current branch.](#show-the-most-recent-tag-on-the-current-branch)
1. [Show inline word diff.](#show-inline-word-diff)
1. [Show changes using common diff tools.](#show-changes-using-common-diff-tools)
1. [Don’t consider changes for tracked file.](#dont-consider-changes-for-tracked-file)
1. [Undo assume-unchanged.](#undo-assume-unchanged)
1. [Clean the files from `.gitignore`.](#clean-the-files-from-gitignore)
1. [Restore deleted file.](#restore-deleted-file)
1. [Restore file to a specific commit-hash](#restore-file-to-a-specific-commit-hash)
1. [Always rebase instead of merge on pull.](#always-rebase-instead-of-merge-on-pull)
1. [List all the alias and configs.](#list-all-the-alias-and-configs)
1. [Make git case sensitive.](#make-git-case-sensitive)
1. [Add custom editors.](#add-custom-editors)
1. [Auto correct typos.](#auto-correct-typos)
1. [Check if the change was a part of a release.](#check-if-the-change-was-a-part-of-a-release)
1. [Dry run. (any command that supports dry-run flag should do.)](#dry-run-any-command-that-supports-dry-run-flag-should-do)
1. [Marks your commit as a fix of a previous commit.](#marks-your-commit-as-a-fix-of-a-previous-commit)
1. [Squash fixup commits normal commits.](#squash-fixup-commits-normal-commits)
1. [Skip staging area during commit.](#skip-staging-area-during-commit)
1. [Interactive staging.](#interactive-staging)
1. [List ignored files.](#list-ignored-files)
1. [Status of ignored files.](#status-of-ignored-files)
1. [Commits in Branch1 that are not in Branch2](#commits-in-branch1-that-are-not-in-branch2)
1. [List n last commits](#list-n-last-commits)
1. [Reuse recorded resolution, record and reuse previous conflicts resolutions.](#reuse-recorded-resolution-record-and-reuse-previous-conflicts-resolutions)
1. [Open all conflicted files in an editor.](#open-all-conflicted-files-in-an-editor)
1. [Count unpacked number of objects and their disk consumption.](#count-unpacked-number-of-objects-and-their-disk-consumption)
1. [Prune all unreachable objects from the object database.](#prune-all-unreachable-objects-from-the-object-database)
1. [Instantly browse your working repository in gitweb.](#instantly-browse-your-working-repository-in-gitweb)
1. [View the GPG signatures in the commit log](#view-the-gpg-signatures-in-the-commit-log)
1. [Remove entry in the global config.](#remove-entry-in-the-global-config)
1. [Checkout a new branch without any history](#checkout-a-new-branch-without-any-history)
1. [Extract file from another branch.](#extract-file-from-another-branch)
1. [List only the root and merge commits.](#list-only-the-root-and-merge-commits)
1. [Change previous two commits with an interactive rebase.](#change-previous-two-commits-with-an-interactive-rebase)
1. [List all branch is WIP](#list-all-branch-is-wip)
1. [Find guilty with binary search](#find-guilty-with-binary-search)
1. [Bypass pre-commit and commit-msg githooks](#bypass-pre-commit-and-commit-msg-githooks)
1. [List commits and changes to a specific file (even through renaming)](#list-commits-and-changes-to-a-specific-file-even-through-renaming)
1. [Clone a single branch](#clone-a-single-branch)
1. [Create and switch new branch](#create-and-switch-new-branch)
1. [Ignore file mode changes on commits](#ignore-file-mode-changes-on-commits)
1. [Turn off git colored terminal output](#turn-off-git-colored-terminal-output)
1. [Specific color settings](#specific-color-settings)
1. [Show all local branches ordered by recent commits](#show-all-local-branches-ordered-by-recent-commits)
1. [Find lines matching the pattern (regex or string) in tracked files](#find-lines-matching-the-pattern-regex-or-string-in-tracked-files)
1. [Clone a shallow copy of a repository](#clone-a-shallow-copy-of-a-repository)
1. [Search Commit log across all branches for given text](#search-commit-log-across-all-branches-for-given-text)
1. [Get first commit in a branch (from master)](#get-first-commit-in-a-branch-from-master)
1. [Unstaging Staged file](#unstaging-staged-file)
1. [Force push to Remote Repository](#force-push-to-remote-repository)
1. [Adding Remote name](#adding-remote-name)
1. [Show the author, time and last revision made to each line of a given file](#show-the-author-time-and-last-revision-made-to-each-line-of-a-given-file)
1. [Group commits by authors and title](#group-commits-by-authors-and-title)
1. [Forced push but still ensure you don't overwrite other's work](#forced-push-but-still-ensure-you-dont-overwrite-others-work)
1. [Show how many lines does an author contribute](#show-how-many-lines-does-an-author-contribute)
1. [Revert: Reverting an entire merge](#revert-reverting-an-entire-merge)
1. [Number of commits in a branch](#number-of-commits-in-a-branch)
1. [Alias: git undo](#alias-git-undo)
1. [Add object notes](#add-object-notes)
1. [Show all the git-notes](#show-all-the-git-notes)
1. [Apply commit from another repository](#apply-commit-from-another-repository)
1. [Specific fetch reference](#specific-fetch-reference)
1. [Find common ancestor of two branches](#find-common-ancestor-of-two-branches)
1. [List unpushed git commits](#list-unpushed-git-commits)
1. [Add everything, but whitespace changes](#add-everything-but-whitespace-changes)
1. [Edit [local/global] git config](#edit-localglobal-git-config)
1. [blame on certain range](#blame-on-certain-range)
1. [Show a Git logical variable.](#show-a-git-logical-variable)
1. [Preformatted patch file.](#preformatted-patch-file)
1. [Get the repo name.](#get-the-repo-name)
1. [logs between date range](#logs-between-date-range)
1. [Exclude author from logs](#exclude-author-from-logs)
1. [Generates a summary of pending changes](#generates-a-summary-of-pending-changes)
1. [List references in a remote repository](#list-references-in-a-remote-repository)
1. [Backup untracked files.](#backup-untracked-files)
1. [List all git aliases](#list-all-git-aliases)
1. [Show git status short](#show-git-status-short)
1. [Checkout a commit prior to a day ago](#checkout-a-commit-prior-to-a-day-ago)
1. [Push a new local branch to remote repository and track](#push-a-new-local-branch-to-remote-repository-and-track)
1. [Change a branch base](#change-a-branch-base)

<!-- Don’t remove or change the comment below – that can break automatic updates. More info at <http://npm.im/doxie.inject>. -->
<!-- @doxie.inject end toc -->


<!-- @doxie.inject start -->
<!-- Don’t remove or change the comment above – that can break automatic updates. -->
[:top: Back to TOC][toc]

## Everyday Git in twenty commands or so


```sh
git help everyday
```

[:top: Back to TOC][toc]

## Show helpful guides that come with Git


```sh
git help -g
```

[:top: Back to TOC][toc]

## Search change by content


```sh
git log -S'<a term in the source>'
```

[:top: Back to TOC][toc]

## Remove sensitive data from history, after a push


```sh
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch <path-to-your-file>' --prune-empty --tag-name-filter cat -- --all && git push origin --force --all
```

[:top: Back to TOC][toc]

## Sync with remote, overwrite local changes


```sh
git fetch origin && git reset --hard origin/master && git clean -f -d
```

[:top: Back to TOC][toc]

## List of all files till a commit


```sh
git ls-tree --name-only -r <commit-ish>
```

[:top: Back to TOC][toc]

## Git reset first commit


```sh
git update-ref -d HEAD
```

[:top: Back to TOC][toc]

## List all the conflicted files


```sh
git diff --name-only --diff-filter=U
```

[:top: Back to TOC][toc]

## List of all files changed in a commit


```sh
git diff-tree --no-commit-id --name-only -r <commit-ish>
```

[:top: Back to TOC][toc]

## Unstaged changes since last commit


```sh
git diff
```

[:top: Back to TOC][toc]

## Changes staged for commit


```sh
git diff --cached
```


__Alternatives:__
```sh
git diff --staged
```

[:top: Back to TOC][toc]

## Show both staged and unstaged changes


```sh
git diff HEAD
```

[:top: Back to TOC][toc]

## List all branches that are already merged into master


```sh
git branch --merged master
```

[:top: Back to TOC][toc]

## Quickly switch to the previous branch


```sh
git checkout -
```


__Alternatives:__
```sh
git checkout @{-1}
```

[:top: Back to TOC][toc]

## Remove branches that have already been merged with master


```sh
git branch --merged master | grep -v '^\*' | xargs -n 1 git branch -d
```


__Alternatives:__
```sh
git branch --merged master | grep -v '^\*\|  master' | xargs -n 1 git branch -d # will not delete master if master is not checked out
```

[:top: Back to TOC][toc]

## List all branches and their upstreams, as well as last commit on branch


```sh
git branch -vv
```

[:top: Back to TOC][toc]

## Track upstream branch


```sh
git branch -u origin/mybranch
```

[:top: Back to TOC][toc]

## Delete local branch


```sh
git branch -d <local_branchname>
```

[:top: Back to TOC][toc]

## Delete remote branch


```sh
git push origin --delete <remote_branchname>
```


__Alternatives:__
```sh
git push origin :<remote_branchname>
```

[:top: Back to TOC][toc]

## Delete local tag


```sh
git tag -d <tag-name>
```

[:top: Back to TOC][toc]

## Delete remote tag


```sh
git push origin :refs/tags/<tag-name>
```

[:top: Back to TOC][toc]

## Undo local changes with the last content in head


```sh
git checkout -- <file_name>
```

[:top: Back to TOC][toc]

## Revert: Undo a commit by creating a new commit


```sh
git revert <commit-ish>
```

[:top: Back to TOC][toc]

## Reset: Discard commits, advised for private branch


```sh
git reset <commit-ish>
```

[:top: Back to TOC][toc]

## Reword the previous commit message


```sh
git commit -v --amend
```

[:top: Back to TOC][toc]

## See commit history for just the current branch


```sh
git cherry -v master
```

[:top: Back to TOC][toc]

## Amend author.


```sh
git commit --amend --author='Author Name <email@address.com>'
```

[:top: Back to TOC][toc]

## Reset author, after author has been changed in the global config.


```sh
git commit --amend --reset-author --no-edit
```

[:top: Back to TOC][toc]

## Changing a remote's URL


```sh
git remote set-url origin <URL>
```

[:top: Back to TOC][toc]

## Get list of all remote references


```sh
git remote
```


__Alternatives:__
```sh
git remote show
```

[:top: Back to TOC][toc]

## Get list of all local and remote branches


```sh
git branch -a
```

[:top: Back to TOC][toc]

## Get only remote branches


```sh
git branch -r
```

[:top: Back to TOC][toc]

## Stage parts of a changed file, instead of the entire file


```sh
git add -p
```

[:top: Back to TOC][toc]

## Get git bash completion


```sh
curl http://git.io/vfhol > ~/.git-completion.bash && echo '[ -f ~/.git-completion.bash ] && . ~/.git-completion.bash' >> ~/.bashrc
```

[:top: Back to TOC][toc]

## What changed since two weeks?


```sh
git log --no-merges --raw --since='2 weeks ago'
```


__Alternatives:__
```sh
git whatchanged --since='2 weeks ago'
```

[:top: Back to TOC][toc]

## See all commits made since forking from master


```sh
git log --no-merges --stat --reverse master..
```

[:top: Back to TOC][toc]

## Pick commits across branches using cherry-pick


```sh
git checkout <branch-name> && git cherry-pick <commit-ish>
```

[:top: Back to TOC][toc]

## Find out branches containing commit-hash


```sh
git branch -a --contains <commit-ish>
```


__Alternatives:__
```sh
git branch --contains <commit-ish>
```

[:top: Back to TOC][toc]

## Git Aliases


```sh
git config --global alias.<handle> <command> 
git config --global alias.st status
```

[:top: Back to TOC][toc]

## Saving current state of tracked files without commiting


```sh
git stash
```


__Alternatives:__
```sh
git stash save
```

[:top: Back to TOC][toc]

## Saving current state of unstaged changes to tracked files


```sh
git stash -k
```


__Alternatives:__
```sh
git stash --keep-index
```


```sh
git stash save --keep-index
```

[:top: Back to TOC][toc]

## Saving current state including untracked files


```sh
git stash -u
```


__Alternatives:__
```sh
git stash save -u
```


```sh
git stash save --include-untracked
```

[:top: Back to TOC][toc]

## Saving current state with message


```sh
git stash save <message>
```

[:top: Back to TOC][toc]

## Saving current state of all files (ignored, untracked, and tracked)


```sh
git stash -a
```


__Alternatives:__
```sh
git stash --all
```


```sh
git stash save --all
```

[:top: Back to TOC][toc]

## Show list of all saved stashes


```sh
git stash list
```

[:top: Back to TOC][toc]

## Apply any stash without deleting from the stashed list


```sh
git stash apply <stash@{n}>
```

[:top: Back to TOC][toc]

## Apply last stashed state and delete it from stashed list


```sh
git stash pop
```


__Alternatives:__
```sh
git stash apply stash@{0} && git stash drop stash@{0}
```

[:top: Back to TOC][toc]

## Delete all stored stashes


```sh
git stash clear
```


__Alternatives:__
```sh
git stash drop <stash@{n}>
```

[:top: Back to TOC][toc]

## Grab a single file from a stash


```sh
git checkout <stash@{n}> -- <file_path>
```


__Alternatives:__
```sh
git checkout stash@{0} -- <file_path>
```

[:top: Back to TOC][toc]

## Show all tracked files


```sh
git ls-files -t
```

[:top: Back to TOC][toc]

## Show all untracked files


```sh
git ls-files --others
```

[:top: Back to TOC][toc]

## Show all ignored files


```sh
git ls-files --others -i --exclude-standard
```

[:top: Back to TOC][toc]

## Create new working tree from a repository (git 2.5)


```sh
git worktree add -b <branch-name> <path> <start-point>
```

[:top: Back to TOC][toc]

## Create new working tree from HEAD state


```sh
git worktree add --detach <path> HEAD
```

[:top: Back to TOC][toc]

## Untrack files without deleting


```sh
git rm --cached <file_path>
```


__Alternatives:__
```sh
git rm --cached -r <directory_path>
```

[:top: Back to TOC][toc]

## Before deleting untracked files/directory, do a dry run to get the list of these files/directories


```sh
git clean -n
```

[:top: Back to TOC][toc]

## Forcefully remove untracked files


```sh
git clean -f
```

[:top: Back to TOC][toc]

## Forcefully remove untracked directory


```sh
git clean -f -d
```

[:top: Back to TOC][toc]

## Update all the submodules


```sh
git submodule foreach git pull
```


__Alternatives:__
```sh
git submodule update --init --recursive
```


```sh
git submodule update --remote
```

[:top: Back to TOC][toc]

## Show all commits in the current branch yet to be merged to master


```sh
git cherry -v master
```


__Alternatives:__
```sh
git cherry -v master <branch-to-be-merged>
```

[:top: Back to TOC][toc]

## Rename a branch


```sh
git branch -m <new-branch-name>
```


__Alternatives:__
```sh
git branch -m [<old-branch-name>] <new-branch-name>
```

[:top: Back to TOC][toc]

## Rebases 'feature' to 'master' and merges it in to master 


```sh
git rebase master feature && git checkout master && git merge -
```

[:top: Back to TOC][toc]

## Archive the `master` branch


```sh
git archive master --format=zip --output=master.zip
```

[:top: Back to TOC][toc]

## Modify previous commit without modifying the commit message


```sh
git add --all && git commit --amend --no-edit
```

[:top: Back to TOC][toc]

## Prunes references to remote branches that have been deleted in the remote.


```sh
git fetch -p
```


__Alternatives:__
```sh
git remote prune origin
```

[:top: Back to TOC][toc]

## Retrieve the commit hash of the initial revision.


```sh
 git rev-list --reverse HEAD | head -1
```


__Alternatives:__
```sh
git rev-list --max-parents=0 HEAD
```


```sh
git log --pretty=oneline | tail -1 | cut -c 1-40
```


```sh
git log --pretty=oneline --reverse | head -1 | cut -c 1-40
```

[:top: Back to TOC][toc]

## Visualize the version tree.


```sh
git log --pretty=oneline --graph --decorate --all
```


__Alternatives:__
```sh
gitk --all
```


```sh
git log --graph --pretty=format:'%C(auto) %h | %s | %an | %ar%d'
```

[:top: Back to TOC][toc]

## Deploying git tracked subfolder to gh-pages


```sh
git subtree push --prefix subfolder_name origin gh-pages
```

[:top: Back to TOC][toc]

## Adding a project to repo using subtree


```sh
git subtree add --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master
```

[:top: Back to TOC][toc]

## Get latest changes in your repo for a linked project using subtree


```sh
git subtree pull --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master
```

[:top: Back to TOC][toc]

## Export a branch with history to a file.


```sh
git bundle create <file> <branch-name>
```

[:top: Back to TOC][toc]

## Import from a bundle


```sh
git clone repo.bundle <repo-dir> -b <branch-name>
```

[:top: Back to TOC][toc]

## Get the name of current branch.


```sh
git rev-parse --abbrev-ref HEAD
```

[:top: Back to TOC][toc]

## Ignore one file on commit (e.g. Changelog).


```sh
git update-index --assume-unchanged Changelog; git commit -a; git update-index --no-assume-unchanged Changelog
```

[:top: Back to TOC][toc]

## Stash changes before rebasing


```sh
git rebase --autostash
```

[:top: Back to TOC][toc]

## Fetch pull request by ID to a local branch


```sh
git fetch origin pull/<id>/head:<branch-name>
```


__Alternatives:__
```sh
git pull origin pull/<id>/head:<branch-name>
```

[:top: Back to TOC][toc]

## Show the most recent tag on the current branch.


```sh
git describe --tags --abbrev=0
```

[:top: Back to TOC][toc]

## Show inline word diff.


```sh
git diff --word-diff
```

[:top: Back to TOC][toc]

## Show changes using common diff tools.


```sh
git difftool [-t <tool>] <commit1> <commit2> <path>
```

[:top: Back to TOC][toc]

## Don’t consider changes for tracked file.


```sh
git update-index --assume-unchanged <file_name>
```

[:top: Back to TOC][toc]

## Undo assume-unchanged.


```sh
git update-index --no-assume-unchanged <file_name>
```

[:top: Back to TOC][toc]

## Clean the files from `.gitignore`.


```sh
git clean -X -f
```

[:top: Back to TOC][toc]

## Restore deleted file.


```sh
git checkout <deleting_commit>^ -- <file_path>
```

[:top: Back to TOC][toc]

## Restore file to a specific commit-hash


```sh
git checkout <commit-ish> -- <file_path>
```

[:top: Back to TOC][toc]

## Always rebase instead of merge on pull.


```sh
git config --global pull.rebase true
```


__Alternatives:__
```sh
#git < 1.7.9
git config --global branch.autosetuprebase always
```

[:top: Back to TOC][toc]

## List all the alias and configs.


```sh
git config --list
```

[:top: Back to TOC][toc]

## Make git case sensitive.


```sh
git config --global core.ignorecase false
```

[:top: Back to TOC][toc]

## Add custom editors.


```sh
git config --global core.editor '$EDITOR'
```

[:top: Back to TOC][toc]

## Auto correct typos.


```sh
git config --global help.autocorrect 1
```

[:top: Back to TOC][toc]

## Check if the change was a part of a release.


```sh
git name-rev --name-only <SHA-1>
```

[:top: Back to TOC][toc]

## Dry run. (any command that supports dry-run flag should do.)


```sh
git clean -fd --dry-run
```

[:top: Back to TOC][toc]

## Marks your commit as a fix of a previous commit.


```sh
git commit --fixup <SHA-1>
```

[:top: Back to TOC][toc]

## Squash fixup commits normal commits.


```sh
git rebase -i --autosquash
```

[:top: Back to TOC][toc]

## Skip staging area during commit.


```sh
git commit --only <file_path>
```

[:top: Back to TOC][toc]

## Interactive staging.


```sh
git add -i
```

[:top: Back to TOC][toc]

## List ignored files.


```sh
git check-ignore *
```

[:top: Back to TOC][toc]

## Status of ignored files.


```sh
git status --ignored
```

[:top: Back to TOC][toc]

## Commits in Branch1 that are not in Branch2


```sh
git log Branch1 ^Branch2
```

[:top: Back to TOC][toc]

## List n last commits


```sh
git log -<n>
```


__Alternatives:__
```sh
git log -n <n>
```

[:top: Back to TOC][toc]

## Reuse recorded resolution, record and reuse previous conflicts resolutions.


```sh
git config --global rerere.enabled 1
```

[:top: Back to TOC][toc]

## Open all conflicted files in an editor.


```sh
git diff --name-only | uniq | xargs $EDITOR
```

[:top: Back to TOC][toc]

## Count unpacked number of objects and their disk consumption.


```sh
git count-objects --human-readable
```

[:top: Back to TOC][toc]

## Prune all unreachable objects from the object database.


```sh
git gc --prune=now --aggressive
```

[:top: Back to TOC][toc]

## Instantly browse your working repository in gitweb.


```sh
git instaweb [--local] [--httpd=<httpd>] [--port=<port>] [--browser=<browser>]
```

[:top: Back to TOC][toc]

## View the GPG signatures in the commit log


```sh
git log --show-signature
```

[:top: Back to TOC][toc]

## Remove entry in the global config.


```sh
git config --global --unset <entry-name>
```

[:top: Back to TOC][toc]

## Checkout a new branch without any history


```sh
git checkout --orphan <branch_name>
```

[:top: Back to TOC][toc]

## Extract file from another branch.


```sh
git show <branch_name>:<file_name>
```

[:top: Back to TOC][toc]

## List only the root and merge commits.


```sh
git log --first-parent
```

[:top: Back to TOC][toc]

## Change previous two commits with an interactive rebase.


```sh
git rebase --interactive HEAD~2
```

[:top: Back to TOC][toc]

## List all branch is WIP


```sh
git checkout master && git branch --no-merged
```

[:top: Back to TOC][toc]

## Find guilty with binary search


```sh
git bisect start                    # Search start 
git bisect bad                      # Set point to bad commit 
git bisect good v2.6.13-rc2         # Set point to good commit|tag 
git bisect bad                      # Say current state is bad 
git bisect good                     # Say current state is good 
git bisect reset                    # Finish search 

```

[:top: Back to TOC][toc]

## Bypass pre-commit and commit-msg githooks


```sh
git commit --no-verify
```

[:top: Back to TOC][toc]

## List commits and changes to a specific file (even through renaming)


```sh
git log --follow -p -- <file_path>
```

[:top: Back to TOC][toc]

## Clone a single branch


```sh
git clone -b <branch-name> --single-branch https://github.com/user/repo.git
```

[:top: Back to TOC][toc]

## Create and switch new branch


```sh
git checkout -b <branch-name>
```


__Alternatives:__
```sh
git branch <branch-name> && git checkout <branch-name>
```

[:top: Back to TOC][toc]

## Ignore file mode changes on commits


```sh
git config core.fileMode false
```

[:top: Back to TOC][toc]

## Turn off git colored terminal output


```sh
git config --global color.ui false
```

[:top: Back to TOC][toc]

## Specific color settings


```sh
git config --global <specific command e.g branch, diff> <true, false or always>
```

[:top: Back to TOC][toc]

## Show all local branches ordered by recent commits


```sh
git for-each-ref --sort=-committerdate --format='%(refname:short)' refs/heads/
```

[:top: Back to TOC][toc]

## Find lines matching the pattern (regex or string) in tracked files


```sh
git grep --heading --line-number 'foo bar'
```

[:top: Back to TOC][toc]

## Clone a shallow copy of a repository


```sh
git clone https://github.com/user/repo.git --depth 1
```

[:top: Back to TOC][toc]

## Search Commit log across all branches for given text


```sh
git log --all --grep='<given-text>'
```

[:top: Back to TOC][toc]

## Get first commit in a branch (from master)


```sh
git log master..<branch-name> --oneline | tail -1
```

[:top: Back to TOC][toc]

## Unstaging Staged file


```sh
git reset HEAD <file-name>
```

[:top: Back to TOC][toc]

## Force push to Remote Repository


```sh
git push -f <remote-name> <branch-name>
```

[:top: Back to TOC][toc]

## Adding Remote name


```sh
git remote add <remote-nickname> <remote-url>
```

[:top: Back to TOC][toc]

## Show the author, time and last revision made to each line of a given file


```sh
git blame <file-name>
```

[:top: Back to TOC][toc]

## Group commits by authors and title


```sh
git shortlog
```

[:top: Back to TOC][toc]

## Forced push but still ensure you don't overwrite other's work


```sh
git push --force-with-lease <remote-name> <branch-name>
```

[:top: Back to TOC][toc]

## Show how many lines does an author contribute


```sh
git log --author='_Your_Name_Here_' --pretty=tformat: --numstat | gawk '{ add += <!-- @doxie.inject start -->; subs += <!-- @doxie.inject end -->; loc += <!-- @doxie.inject start --> - <!-- @doxie.inject end --> } END { printf "added lines: %s removed lines: %s total lines: %s
", add, subs, loc }' -
```


__Alternatives:__
```sh
git log --author='_Your_Name_Here_' --pretty=tformat: --numstat | awk '{ add += <!-- @doxie.inject start -->; subs += <!-- @doxie.inject end -->; loc += <!-- @doxie.inject start --> - <!-- @doxie.inject end --> } END { printf "added lines: %s, removed lines: %s, total lines: %s
", add, subs, loc }' - # on Mac OSX
```

[:top: Back to TOC][toc]

## Revert: Reverting an entire merge


```sh
git revert -m 1 <commit-ish>
```

[:top: Back to TOC][toc]

## Number of commits in a branch


```sh
git rev-list --count <branch-name>
```

[:top: Back to TOC][toc]

## Alias: git undo


```sh
git config --global alias.undo '!f() { git reset --hard $(git rev-parse --abbrev-ref HEAD)@{${1-1}}; }; f'
```

[:top: Back to TOC][toc]

## Add object notes


```sh
git notes add -m 'Note on the previous commit....'
```

[:top: Back to TOC][toc]

## Show all the git-notes


```sh
git log --show-notes='*'
```

[:top: Back to TOC][toc]

## Apply commit from another repository


```sh
git --git-dir=<source-dir>/.git format-patch -k -1 --stdout <SHA1> | git am -3 -k
```

[:top: Back to TOC][toc]

## Specific fetch reference


```sh
git fetch origin master:refs/remotes/origin/mymaster
```

[:top: Back to TOC][toc]

## Find common ancestor of two branches


```sh
diff -u <(git rev-list --first-parent BranchA) <(git rev-list --first-parent BranchB) | sed -ne 's/^ //p' | head -1
```

[:top: Back to TOC][toc]

## List unpushed git commits


```sh
git log --branches --not --remotes
```


__Alternatives:__
```sh
git log @{u}..
```


```sh
git cherry -v
```

[:top: Back to TOC][toc]

## Add everything, but whitespace changes


```sh
git diff --ignore-all-space | git apply --cached
```

[:top: Back to TOC][toc]

## Edit [local/global] git config


```sh
git config [--global] --edit
```

[:top: Back to TOC][toc]

## blame on certain range


```sh
git blame -L <start>,<end>
```

[:top: Back to TOC][toc]

## Show a Git logical variable.


```sh
git var -l | <variable>
```

[:top: Back to TOC][toc]

## Preformatted patch file.


```sh
git format-patch -M upstream..topic
```

[:top: Back to TOC][toc]

## Get the repo name.


```sh
git rev-parse --show-toplevel
```

[:top: Back to TOC][toc]

## logs between date range


```sh
git log --since='FEB 1 2017' --until='FEB 14 2017'
```

[:top: Back to TOC][toc]

## Exclude author from logs


```sh
git log --perl-regexp --author='^((?!excluded-author-regex).*)

```

[:top: Back to TOC][toc]

## Generates a summary of pending changes


```sh
git request-pull v1.0 https://git.ko.xz/project master:for-linus
```

[:top: Back to TOC][toc]

## List references in a remote repository


```sh
git ls-remote git://git.kernel.org/pub/scm/git/git.git
```

[:top: Back to TOC][toc]

## Backup untracked files.


```sh
git ls-files --others -i --exclude-standard | xargs zip untracked.zip
```

[:top: Back to TOC][toc]

## List all git aliases


```sh
git config -l | grep alias | sed 's/^alias\.//g'
```


__Alternatives:__
```sh
git config -l | grep alias | cut -d '.' -f 2
```

[:top: Back to TOC][toc]

## Show git status short


```sh
git status --short --branch
```

[:top: Back to TOC][toc]

## Checkout a commit prior to a day ago


```sh
git checkout master@{yesterday}
```

[:top: Back to TOC][toc]

## Push a new local branch to remote repository and track


```sh
git push -u origin <branch_name>
```

[:top: Back to TOC][toc]

## Change a branch base


```sh
git rebase --onto <new_base> <old_base>
```

<!-- Don’t remove or change the comment below – that can break automatic updates. More info at <http://npm.im/doxie.inject>. -->
<!-- @doxie.inject end -->

<!-- ⛔️ Link references ⛔️  -->

[git-logo]: https://github.com/democracy-ia/govinfo-link-js/blob/master/.github/assets/img/icons8/git-logo.png

<!-- ⛔️ Link references ⛔️  -->

[toc]: #table-of-contents

<!-- ⛔️ Octicon img references ⛔️  -->

[icon-octicon-alert]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/alert.svg
[icon-octicon-arrow-down]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-down.svg
[icon-octicon-arrow-left]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-left.svg
[icon-octicon-arrow-right]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-right.svg
[icon-octicon-arrow-small-down]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-small-down.svg
[icon-octicon-arrow-small-left]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-small-left.svg
[icon-octicon-arrow-small-right]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-small-right.svg
[icon-octicon-arrow-small-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-small-up.svg
[icon-octicon-arrow-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/arrow-up.svg
[icon-octicon-beaker]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/beaker.svg
[icon-octicon-bell]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/bell.svg
[icon-octicon-bold]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/bold.svg
[icon-octicon-book]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/book.svg
[icon-octicon-bookmark]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/bookmark.svg
[icon-octicon-briefcase]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/briefcase.svg
[icon-octicon-broadcast]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/broadcast.svg
[icon-octicon-browser]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/browser.svg
[icon-octicon-bug]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/bug.svg
[icon-octicon-calendar]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/calendar.svg
[icon-octicon-check]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/check.svg
[icon-octicon-checklist]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/checklist.svg
[icon-octicon-chevron-down]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/chevron-down.svg
[icon-octicon-chevron-left]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/chevron-left.svg
[icon-octicon-chevron-right]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/chevron-right.svg
[icon-octicon-chevron-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/chevron-up.svg
[icon-octicon-circle-slash]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/circle-slash.svg
[icon-octicon-circuit-board]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/circuit-board.svg
[icon-octicon-clippy]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/clippy.svg
[icon-octicon-clock]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/clock.svg
[icon-octicon-cloud-download]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/cloud-download.svg
[icon-octicon-cloud-upload]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/cloud-upload.svg
[icon-octicon-code]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/code.svg
[icon-octicon-comment-discussion]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/comment-discussion.svg
[icon-octicon-comment]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/comment.svg
[icon-octicon-credit-card]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/credit-card.svg
[icon-octicon-dash]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/dash.svg
[icon-octicon-dashboard]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/dashboard.svg
[icon-octicon-database]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/database.svg
[icon-octicon-desktop-download]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/desktop-download.svg
[icon-octicon-device-camera-video]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/device-camera-video.svg
[icon-octicon-device-camera]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/device-camera.svg
[icon-octicon-device-desktop]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/device-desktop.svg
[icon-octicon-device-mobile]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/device-mobile.svg
[icon-octicon-diff-added]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff-added.svg
[icon-octicon-diff-ignored]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff-ignored.svg
[icon-octicon-diff-modified]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff-modified.svg
[icon-octicon-diff-removed]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff-removed.svg
[icon-octicon-diff-renamed]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff-renamed.svg
[icon-octicon-diff]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/diff.svg
[icon-octicon-ellipses]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/ellipses.svg
[icon-octicon-ellipsis]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/ellipsis.svg
[icon-octicon-eye]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/eye.svg
[icon-octicon-file-binary]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-binary.svg
[icon-octicon-file-code]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-code.svg
[icon-octicon-file-directory]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-directory.svg
[icon-octicon-file-media]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-media.svg
[icon-octicon-file-pdf]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-pdf.svg
[icon-octicon-file-submodule]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-submodule.svg
[icon-octicon-file-symlink-directory]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-symlink-directory.svg
[icon-octicon-file-symlink-file]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-symlink-file.svg
[icon-octicon-file-text]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-text.svg
[icon-octicon-file-zip]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file-zip.svg
[icon-octicon-file]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/file.svg
[icon-octicon-flame]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/flame.svg
[icon-octicon-fold]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/fold.svg
[icon-octicon-gear]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/gear.svg
[icon-octicon-gift]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/gift.svg
[icon-octicon-gist-secret]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/gist-secret.svg
[icon-octicon-gist]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/gist.svg
[icon-octicon-git-branch]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/git-branch.svg
[icon-octicon-git-commit]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/git-commit.svg
[icon-octicon-git-compare]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/git-compare.svg
[icon-octicon-git-merge]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/git-merge.svg
[icon-octicon-git-pull-request]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/git-pull-request.svg
[icon-octicon-globe]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/globe.svg
[icon-octicon-grabber]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/grabber.svg
[icon-octicon-graph]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/graph.svg
[icon-octicon-heart]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/heart.svg
[icon-octicon-history]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/history.svg
[icon-octicon-home]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/home.svg
[icon-octicon-horizontal-rule]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/horizontal-rule.svg
[icon-octicon-hubot]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/hubot.svg
[icon-octicon-inbox]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/inbox.svg
[icon-octicon-info]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/info.svg
[icon-octicon-issue-closed]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/issue-closed.svg
[icon-octicon-issue-opened]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/issue-opened.svg
[icon-octicon-issue-reopened]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/issue-reopened.svg
[icon-octicon-italic]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/italic.svg
[icon-octicon-jersey]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/jersey.svg
[icon-octicon-key]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/key.svg
[icon-octicon-keyboard]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/keyboard.svg
[icon-octicon-law]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/law.svg
[icon-octicon-light-bulb]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/light-bulb.svg
[icon-octicon-link-external]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/link-external.svg
[icon-octicon-link]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/link.svg
[icon-octicon-list-ordered]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/list-ordered.svg
[icon-octicon-list-unordered]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/list-unordered.svg
[icon-octicon-location]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/location.svg
[icon-octicon-lock]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/lock.svg
[icon-octicon-logo-gist]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/logo-gist.svg
[icon-octicon-logo-github]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/logo-github.svg
[icon-octicon-mail-read]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mail-read.svg
[icon-octicon-mail-reply]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mail-reply.svg
[icon-octicon-mail]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mail.svg
[icon-octicon-mark-github]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mark-github.svg
[icon-octicon-markdown]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/markdown.svg
[icon-octicon-megaphone]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/megaphone.svg
[icon-octicon-mention]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mention.svg
[icon-octicon-milestone]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/milestone.svg
[icon-octicon-mirror]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mirror.svg
[icon-octicon-mortar-board]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mortar-board.svg
[icon-octicon-mute]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/mute.svg
[icon-octicon-no-newline]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/no-newline.svg
[icon-octicon-octoface]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/octoface.svg
[icon-octicon-organization]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/organization.svg
[icon-octicon-package]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/package.svg
[icon-octicon-paintcan]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/paintcan.svg
[icon-octicon-pencil]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/pencil.svg
[icon-octicon-person]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/person.svg
[icon-octicon-pin]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/pin.svg
[icon-octicon-plug]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/plug.svg
[icon-octicon-plus-small]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/plus-small.svg
[icon-octicon-plus]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/plus.svg
[icon-octicon-primitive-dot]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/primitive-dot.svg
[icon-octicon-primitive-square]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/primitive-square.svg
[icon-octicon-pulse]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/pulse.svg
[icon-octicon-question]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/question.svg
[icon-octicon-quote]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/quote.svg
[icon-octicon-radio-tower]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/radio-tower.svg
[icon-octicon-reply]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/reply.svg
[icon-octicon-repo-clone]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo-clone.svg
[icon-octicon-repo-force-push]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo-force-push.svg
[icon-octicon-repo-forked]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo-forked.svg
[icon-octicon-repo-pull]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo-pull.svg
[icon-octicon-repo-push]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo-push.svg
[icon-octicon-repo]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/repo.svg
[icon-octicon-rocket]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/rocket.svg
[icon-octicon-rss]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/rss.svg
[icon-octicon-ruby]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/ruby.svg
[icon-octicon-search]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/search.svg
[icon-octicon-server]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/server.svg
[icon-octicon-settings]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/settings.svg
[icon-octicon-shield]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/shield.svg
[icon-octicon-sign-in]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/sign-in.svg
[icon-octicon-sign-out]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/sign-out.svg
[icon-octicon-smiley]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/smiley.svg
[icon-octicon-squirrel]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/squirrel.svg
[icon-octicon-star]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/star.svg
[icon-octicon-stop]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/stop.svg
[icon-octicon-sync]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/sync.svg
[icon-octicon-tag]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/tag.svg
[icon-octicon-tasklist]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/tasklist.svg
[icon-octicon-telescope]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/telescope.svg
[icon-octicon-terminal]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/terminal.svg
[icon-octicon-text-size]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/text-size.svg
[icon-octicon-three-bars]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/three-bars.svg
[icon-octicon-thumbsdown]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/thumbsdown.svg
[icon-octicon-thumbsup]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/thumbsup.svg
[icon-octicon-tools]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/tools.svg
[icon-octicon-trashcan]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/trashcan.svg
[icon-octicon-triangle-down]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/triangle-down.svg
[icon-octicon-triangle-left]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/triangle-left.svg
[icon-octicon-triangle-right]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/triangle-right.svg
[icon-octicon-triangle-up]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/triangle-up.svg
[icon-octicon-unfold]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/unfold.svg
[icon-octicon-unmute]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/unmute.svg
[icon-octicon-unverified]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/unverified.svg
[icon-octicon-verified]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/verified.svg
[icon-octicon-versions]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/versions.svg
[icon-octicon-watch]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/watch.svg
[icon-octicon-x]: https://cdnjs.cloudflare.com/ajax/libs/octicons/4.4.0/svg/x.svg