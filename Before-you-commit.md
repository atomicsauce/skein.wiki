## Please note.

The Skein deployment pipeline as implemented in CircleCI performs many tests, triggered
by pushing a commit to any of the Skein repository's branches in Github. The pipeline
fails and stops as soon as an error is detected at any point during the deployment.

Some of these tests can and should be performed in your local development environment
before you push the branch, to make sure the commit is as clean as possible and to spare
lots of failed-early builds with your name on them.

## Tests you should run.

(Note that this list may be out of date; the canon list of pipeline tests will be in
the [.circleci/config.yml](../blob/master/.circleci/config.yml) file.)

Here are the CLI invocations that should run clean (return zero) before pushing:

### Pre-build static analysis.

    % lein with-profile prebuild ancient
    % lein with-profile prebuild bikeshed -x development,production
    % lein with-profile prebuild cljfmt check
    % lein with-profile prebuild eastwood '{:exclude-linters [:redefd-vars]}'
    % lein with-profile prebuild kibit

### Pre-build unit testing.

    % lein with-profile prebuild unit
    % lein with-profile prebuild cloverage --fail-threshold 85
