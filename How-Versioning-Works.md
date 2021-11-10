## Importing

There is a few things you need to know before importing this library:

* Versioning
* What version to use?

So firstly, the API versioning will typically look like this:

 - 01-AA-00

The 01 means a major version rewrite, this typically 
gets upped when something major happens, eg a brand-new module implementation,
major minecraft version change, major refactorings, and even full rewrites. It
is highly recommended when using this API, that you update to the latest API version,
as major version updates likely will not have bugs.

The AA means this is still a major version update, but it will never be:
* Total Rewrite
* Total Refactor

This can still be bumped by Major Module Implementations, however it really just depends on what it is.
These version typically are stable releases that introduce something new, as in:
* Minor API refactoring
* Minor API Addition (New methods)
* Whole list of bug fixes (For individual fixes, skip to next section)
* Minor API rewriting (Typically one or 2 classes, maybe a module as well)

It is recommended you update when this version gets bumped.

And finally, the 00, means a minor version change.  Its is **NOT**!!
Recommended that you update to these version unless you are a developer added to this project, and
are able to add Releases. Or you can be testing something I add for you on here. Do not use any version
higher than 00 when using one of our versions, as you may experience bugs when using these versions!
