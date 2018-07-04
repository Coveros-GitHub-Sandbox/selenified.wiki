### Branch/Merge Strategy
All work will be done on feature branches. Try to name your feature branch something specific. These should all be branched from develop (set as the default branch in Github). Once the work is completed, push updates to the remote. If an open issue exists on Github, be sure to tie the commit or branch to this issue.

#### Pull Requests
Submit a pull request from your branch into develop, and assign it to either _mgrasberger_ or _msaperst_. CI will automatically kick off to run all unit and integration tests, along with scanning the code for known issues. Once enough issues have been fixed, a release will be made.

#### Snapshots
After feature branch has been merged into develop branch, deploy needs to be done to the snapshot repository.
 - Ensure the correct version is set to the pom, and that it is a snapshot
 - Run the maven deploy goal `mvn clean deploy`

#### Javadocs
Javadocs are hosted for the master branch on github.io. Ensure the /docs folder is checked in with changes to the develop folder. When a release is performed, merge these into master, and github will automatically update the javadocs

### Release
When ready for a full release, follow the below flow:
 - Develop needs to be merged into master
 - Ensure the correct version is set in the pom, and that it is a _not_ a snapshot
 - Run the maven deploy goal
 - Log in to [Sonatype](https://oss.sonatype.org/#stagingRepositories)
 - Search for _selenified_, and select release
 - Add Release to GitHub releases page
 - Update release information on Coveros site [Selenified Information](https://www.coveros.com/products/selenified/)
 - Update download information on Coveros Selenified Contact page

### Hotfixes