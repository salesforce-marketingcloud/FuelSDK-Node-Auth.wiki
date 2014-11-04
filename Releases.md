If you are a collaborator, when you want to do a release follow these steps.

1. Make sure all the changes are merged into master
2. Make sure all changes have passed [Travis CI build][1]
3. Test npm package by running `npm pack` command and inspecting tarball created
4. Determine type of release. We use [semantic versioning][2]
5. Update [README.md][3] with release notes (don't commit)
6. Run grunt bump command to increment `package.json` version, commit changes (to readme and package.json), tag changes, and push to upstream (main ET repo).
    * Revision -> grunt bump
    * Minor -> grunt bump:minor
    * Major -> grunt bump:major
7. Once Travis CI build (from tag) has completed, make sure you're working directory is clean and run `npm publish` while in root of project

[1]: https://travis-ci.org/ExactTarget/Fuel-Node-Auth
[2]: http://semver.org/
[3]: https://github.com/ExactTarget/Fuel-Node-Auth/blob/master/README.md