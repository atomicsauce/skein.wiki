## Prerequisites

You will need:

*   A Github account with an SSH key registered.
*   A command-line installation of a recent version of Git.

## Clone

Clone origin repository to create local repository:

    % git clone git@github.com:atomicsauce/skein.git asc-skein
    [ ... ]
    
        % ls -1
        asc-skein

    % cd asc-skein
    
        % git status
        On branch master
        Your branch is up-to-date with 'origin/master'.
        nothing to commit, working tree clean

## Branch

Branch from master to create local feature branch:

    % git checkout -b feature_000
    Switched to a new branch 'feature_000'

        % git status
        On branch feature_000
        nothing to commit, working tree clean

## Code

Code and test against local feature branch:

    % vi README.md

Commit frequently to local feature branch:

    % git add README.md
    % git commit -m '... adjusted readme file content.'
    [feature_000 d0065b7] ... adjusted readme file content.
     1 file changed, 5 insertions(+), 2 deletions(-)

    % mkdir src test
    % touch src/.empty test/.empty
    % git add src tst
    % git commit -m '... stubbed out very basic Clojure project structure.'
    [feature_000 26f5805] ... stubbed out very basic Clojure project structure.
     2 files changed, 0 insertions(+), 0 deletions(-)
     create mode 100644 src/.empty
     create mode 100644 test/.empty

        % git log --oneline --no-decorate
        26f5805 ... stubbed out very basic Clojure project structure.
        d0065b7 ... adjusted readme file content.
        1687a32 Initial commit

## Publish

Push feature branch to origin repository:

    % git push -u origin feature_000
    [ ... ]
    To github.com:atomicsauce/skein.git
     * [new branch]      feature_000 -> feature_000
    Branch feature_000 set up to track remote branch feature_000 from origin.

        [ Verify new branch showing at https://github.com/atomicsauce/skein. ]

Create pull request on master for feature branch:

    [ On Github site, select feature branch, then click "New Pull Request".
      Verify that "base:" is set to "master", and "compare:" is set to the feature branch.
      Add a comment, then click "Create pull request". ]

## Review

Review pull request for commentary:

    [ Other developers may leave comments on commits or files using Github's
      pull request/review functions. Use these comments to adjust your code
      and push new branch commits until everyone is satisfied. ]

## Rebase

Rebase feature branch on master as single commit:

    % git pull origin
    % git rebase -i master

        [ Pick the first (oldest) commit and squash all the other commits
          into it. Then change the commit message to a one line summary,
          followed by a blank line, followed by a more complete summary
          of the changes made, e.g. a proper commit message describing
          the total activity on the feature branch. ]

## Merge

Merge pull request to master:

