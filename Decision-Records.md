Here you can find several reasonings to decisions made in the project.

## Gradle integration

To build the MPS solution automatically using a built tool, usually Gradle is used.
There are plugins from itemis and specificlanguages (both named mps-gradle-plugin) to do this.

But: I used a manual approach to download MPS and its dependencies directly from JetBrains.

Main motivation for this:

* try out this alternative to learn (this repo is a prototype, so I want to experiment)
* avoid dependencies to further, non-JetBrains servers (might be problematic if in Intranets the certification chain for HTTPS is not valid)
* have full control over how MPS and dependencies are downloaded, I especially want to avoid that MPS's 400 MB is hidden in the cache of the user ($UserHome/.gradle/caches)
  * this way, the whole download is in the local `build` directory, so users can simply clean up this repo and have the free space back