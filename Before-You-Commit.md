## Please note.

The Skein deployment pipeline as implemented in CircleCI performs many tests, triggered
by pushing a commit to any of the Skein repository's branches in Github. The pipeline
fails and stops as soon as an error is detected at any point during the deployment.

Some of these tests can and should be performed in your local development environment
before you push the branch, to make sure the commit is as clean as possible and to spare
lots of failed-early builds with your name on them.

## Pre-commit testing.

Here are the CLI invocations that should run clean (return zero) before pushing:

## Pre-build static analysis.

    %       - run: lein with-profile testing ancient
      - run: lein with-profile testing bikeshed
      - run: lein with-profile testing cljfmt check
      - run: lein with-profile testing eastwood
      - run: lein with-profile testing kibit