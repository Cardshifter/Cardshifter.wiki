We assume you are familiar with the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

In order to create a release you have to at least do the following steps:

1. Ensure that the *develop* branch is in a stable state, the Travis build needs to pass and check if you integrated all available feature branches.

2. Create a branch *release-${major}-${minor}* based on the *develop* branch.

3. Update all versions from every pom.xml file from *${oldmajor}-${oldminor}-SNAPSHOT* to *${major}-${minor}*.

4. If you are planning to remove or add new released files, then update the .travis.yml configuration on key *deploy.file* and update the pom.xml of each of those projects to either remove or add the maven-dependency-plugin.

5. Build the project locally, ensure that all files that should be released are present in Cardshifter/target and that they work.

6. Run inside Git Bash the command ```grep -ir '${oldmajor}-${oldminor}-SNAPSHOT' *``` and verify that it returns no matches.

7. Push the *release-${major}-${minor}* branch.

8. Pull changes from the *master* branch if present.

9. Pull the *release-${major}-${minor}* branch into the *master* branch.

10. Test locally to confirm that the *master* branch still builds and works.

11. Push the *master* branch.

12. Tag the latest commit on the master branch, for example with ```git tag -a ${major}-${minor} -m 'version ${major}-${minor}'```.

13. Push the tag, with ```git push --tags```.

14. Verify that the tag shows up under the releases section, then wait for Travis to build the tag and confirm that the releases are added to the tag.

15. Switch to the *develop* branch and pull changes, if any.

16. Pull the *release-${major}-${minor}* branch into the *develop* branch.

17. Delete the *release-${major}-${minor}* branch.

18. Update the version numbers to *${major}-${minor++}-SNAPSHOT*, verify the change and push it.