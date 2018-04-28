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

    % git checkout -b feature_[id]
    Switched to a new branch 'feature_[id]'

        % git status
        On branch feature_[id]
        nothing to commit, working tree clean

## Code

Code and test against local feature branch:

Commit frequently to local feature branch:

## Publish

Push feature branch to origin repository:

Create pull request on master for feature branch:

## Review

Review pull request for commentary:

## Rebase

Rebase feature branch on master as single commit:

## Merge

Merge pull request to master:

