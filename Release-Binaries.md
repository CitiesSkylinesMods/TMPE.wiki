When making a new release, the binaries should be uploaded to the GitHub [Releases](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/releases) page.

On the [Draft a new release](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/releases/new) screen:

* **Tag** = Version number (eg. `10.20`; don't prefix with `v`)
* **Release title** = Same as **Tag**
* **Description** = Changelog
    * You can usually find the changelog in the description of the [Milestone](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/milestones) associated with the release
* **Attach binaries** = zipped binaries
    * LABS, STABLE, or both, depending on which workshop pages are getting updated
    * Remember: LABS and STABLE are _two separate builds_, one using `RELEASE LABS` and the other `RELEASE`
* If it's a LABS-only release, tick the **This is a pre-release**