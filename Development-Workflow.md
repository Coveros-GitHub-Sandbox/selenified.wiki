### Branch/Merge Strategy

### Release
After feature branch has been merged into develop branch, deploy needs to be done to the snapshot repository.
 - Ensure the correct version is set to the pom, and that it is a snapshot
 - Run the maven deploy goal

When ready for a full release, follow the below flow:
 - Develop needs to be merged into master
 - Ensure the correct version is set in the pom, and that it is a _not_ a snapshot
 - Run the maven deploy goal
 - Log in to [Sonatype](https://oss.sonatype.org/#stagingRepositories)
 - Search for _selenified_, and select release

### Hotfixes