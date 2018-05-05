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

    % git checkout -b feature/req_000
    Switched to a new branch 'feature/req_000'

        % git status
        On branch feature/req_000
        nothing to commit, working tree clean

## Code

Code and test against local feature branch:

    % vi README.md

Commit frequently to local feature branch:

    % git add README.md
    % git commit -m '... adjusted readme file content.'
    [feature/req_000 d0065b7] ... adjusted readme file content.
     1 file changed, 5 insertions(+), 2 deletions(-)

    % touch project.clj
    % mkdir src test
    % touch src/.empty test/.empty
    % git add project.clj src tst
    % git commit -m '... stubbed out very basic Clojure project structure.'
    [feature/req_000 26f5805] ... stubbed out very basic Clojure project structure.
     2 files changed, 0 insertions(+), 0 deletions(-)
     create mode 100644 src/.empty
     create mode 100644 test/.empty

        % git log --oneline --no-decorate
        26f5805 ... stubbed out very basic Clojure project structure.
        d0065b7 ... adjusted readme file content.
        1687a32 Initial commit

## Publish

Push feature branch to origin repository:

    % git push -u origin feature/req_000
    [ ... ]
    To github.com:atomicsauce/skein.git
     * [new branch]      feature/req_000 -> feature/req_000
    Branch feature/req_000 set up to track remote branch feature/req_000 from origin.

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

    % git pull origin master
    % git rebase -i master

        [ Pick the first (oldest) commit and squash all the other commits
          into it. Then change the commit message to a one line summary,
          followed by a blank line, followed by a more complete summary
          of the changes made, e.g. a proper commit message describing
          the total activity on the feature branch. ]

    % git commit --amend --no-edit --date=now
    [ ... ]

        % git log --oneline --no-decorate
        e688eb2 Adjust readme and instantiate basic project structure.
        1687a32 Initial commit

        % git log -1
        commit e688eb2045e6f9ae7f57267f54fb1e2953ec788c (HEAD -> feature/req_000)
        Author: Mike Simpson <mgsimpson@ice-nine.net>
        Date:   Sat Apr 28 11:44:45 2018 -0700

            Adjust readme and instantiate basic project structure.

            This commit replaces the Github-generated README.md file with
            a more accurate, but still mostly empty, version; it also
            adds an empty project.clj file and stubs out the src/ and
            test/ subdirectories. 

    % git push origin feature/req_000 --force-with-lease
    [ ... ]

    [ Verify in Github that the rebased feature branch is now
      showing up in the pull request. ]

## Merge

Merge pull request to master:

    [ In Github, at the bottom of the pull request, you should see
      "This branch has no conflicts with the base branch"; select
      the dropdown arrow and pick "Squash and merge". Review the
      comment headline and descriptive text one last time, and then
      select "Confirm squash and merge". Verify that the new commit 
      is now showing in the master branch. ]

    % git push -d origin feature/req_000
    % git checkout master
    % git branch -D feature/req_000
    % git pull
