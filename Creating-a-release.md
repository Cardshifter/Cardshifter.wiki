We assume you are familiar with the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

We use [Travis CI](https://travis-ci.org/) to make builds and releases, and we are using [Gradle](https://gradle.org/) which simplifies things a lot.

Here is what we do to create a release:

1. Ensure that the `develop` branch is in a stable state, the Travis build needs to pass and check if you integrated all available feature branches.

2. Make sure that the working directory is clean and there are no untracked files.

3. Checkout `master` branch and merge with `develop`

4. Build the project locally, with `./gradlew dist` ensure that the `cardshifter-*.zip` archive contains the files it should. Try unzipping all the content and test it.

5. Run `./gradlew clean release`

Now the gradle release plugin does the rest for you!
