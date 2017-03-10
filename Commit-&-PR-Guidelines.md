# Commit a change
- run `sbt test` and ensure all tests are succeeding
- run `sbt scalastyle` and ensure you don't violate any rules
- reference the issue you are working on in your commit message
  - e.g. `Refs #1234: adds implementation of algorithm abc`

# Create a Pull Request
- merge master into your branch and resolve any merge conflicts
- request reviews from at least two others
- assign yourself
- add labels and a milestone


# Merge a Pull Request
- merge only when at least two others have approved the Pull Request
- ensure the Jenkins build is successful
- ensure you don't have merge conflicts
- squash and merge into master