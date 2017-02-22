1. Update the version numbers:
    1. `build.xml` has a `<property name="version" value="MAJOR.MINOR.PATCH"/>`
    1. modify the version in `src/org/ringojs/engine/RhinoEngine.java` to `Collections.unmodifiableList(Arrays.asList(MAJOR, MINOR, PATCH));`
    1. Add a new entry to the `debian/changelog`
1. Create a new release tag on Github.
1. Check the version number with `ringo -v`
1. Create a clean build without any packages in `packages`. You can use [`botic/ringodev-docker`](https://github.com/botic/ringodev-docker) for this task.
1. Test the build on your local machine
1. Sign the checksums. Yo can use [`botic/ringodev-tools`](https://github.com/botic/ringodev-tools) for this task.
1. Upload everything on ringojs.org under `https://github.com/ringo/ringojs.org/tree/master/releases`
1. Update the brew formula: `https://github.com/Homebrew/homebrew-core/blob/master/Formula/ringojs.rb`
1. Update the change log: `http://ringojs.org/documentation/release_MAJOR_MINOR_PATCH/`
1. Change the footer and documentation frontpage to the newest release on ringojs.org
1. Announce the release on the mailing list, Twitter, …