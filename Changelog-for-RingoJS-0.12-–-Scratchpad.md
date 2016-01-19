# Changelog for RingoJS 0.12

Release date: Q1/2016

## Core and Modules

* Updated from Rhino 1.7R5 to 1.7.7
* Dropped `changeWorkingDirectory()`
* Dropped `unwrap()` and `stripTags()` in `ringo/utils/strings`
* Moved `ringo/jsdoc`, `ringo/parser`, `ringo/markdown`, and `ringo/mustache` into the external legacy package
* Added new tests to the `fs` module
* Added new wrapper for POSIX permissions in `ringo/utils/files`
* Native POSIX no longer needed, `fs` is consistently Java-based
* Removed JANSI support
* Removed continuation support, introduced AsyncResponse over the Servlet 3.1 API
* Fixed the following bugs:
 * `ringo/utils/dates` returns `NaN` instead of `new Date("invalid")` for invalid input
 * `strings.titelize()` works as described now
 * `strings.escapeHtml()` also escapes &#96; now
 * Array generics have been replaced with prototype functions
 * Switched to `System.console` in the `ringo/term` module
 * Fixed bug which prevented Ringo from running in old containers not supporting the Servlet 3 API
 * Improved `package.json` handling
 * Module dependencies are now stored in a CopyOnWriteArraySet instead of a HashSet to avoid ConcurrentModificationExceptions
 * Cleaned up `ivy.xml`
* `fs` module uses java.nio instead of java.io and JNA native POSIX methods

### fs module details

| Detail / Method | 0.12 / java.nio | ≤ 0.11 / java.io | Description |
--- | --- | --- | --- |
POSIX | - | `org.ringojs.wrappers.POSIX` | no longer available
file system | `FileSystems.getDefault();` | - | the fs module now uses the default file system for all operations
file permissions | `ringo/utils/files.PosixPermissions` | `fs.Permissions` | `PosixPermissions` translate between Java NIO and JavaScript
`fs.open()` options | enforced by Java NIO | only checked in module | given options will be translated into `StandardOpenOption`
`fs.join("a", "b/")` | `a/b` | `a/b/` | Switched to `Paths.get("a","b/")` for paths joins
`fs.canonical("non/./existing/path")` | Exception | `/non/existing/path` | java.nio requires an existing path for `canonical()`

# General

* Ringo requires at least Java 7
* Updated to JLine 2.12.1
* Updated to Jetty 9
* Startup scripts add `./packages` by default to the module search path, so `-m ./packages` is no longer needed

# Contributors