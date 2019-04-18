Welcome to the DPak wiki!

(This is just a stub to get things started. Please feel free to move things around, edit/delete stuff.)

# General principles #

These are some general design principles that DPak will follow.  Basically a summary of the forum discussions.

## Separation of concerns ##

Package management and building, although related, are best treated as two separate tasks.  Hence, they are best implemented as two independent, decoupled programs.

The package manager is responsible for:

* Creating a dependency graph of a particular package, based on the package's declared dependencies.
    * This may be done by querying one or more package repositories (can be either local or remote) to obtain information about recursive dependencies, and available package versions that might satisfy dependencies.
* Resolving dependencies to a set of explicit package versions. This is probably the most important and complex task of the package manager. (It is apparently NP-complete if dependencies may have version constraints. [More info...](https://research.swtch.com/version-sat))
* Downloading dependencies to a local cache.
* Invoking the build tool needed to build each cached dependency. (N.B.: the package manager does not implement any build code; it only needs to know how to invoke one, in the manner declared by the target package.)

A build tool is responsible for:

* Transforming a set of input files into the target output files.  How it does this is not relevant to the package manager. For our purposes, it may be regarded as a black box that takes a set of input files and produces a set of output files.
* Exporting information about where to find the target output files once they have been built, including any metadata such as configuration parameters the user may want to set, compile flags that will be necessary to link with library objects (if the package is a library), or command-line templates for how to invoke the program under various standard actions (if the package is a build tool).

## Package format ##

* Packages are essentially arbitrary collections of files.  Excepting one or two standard manifest files that the package manager will require (containing the declaration of dependencies, how to invoke the build tool, and any other information needed by the package manager), the package manager should not care for how these files are structured.
* Packages can be either pure data (the files in the package can be used as-is without further processing), or some form of input files that need to be built in order to produce the target files.
* Packages that need to be built need to do two things:
   * Declare a dependency on the build tool(s) needed to build it.
   * Declare how to carry out a standard set of build actions.  Each declaration can be a direct shell command (not recommended -- it breaks platform-independence, but may be desirable for one-time-use custom builds where it doesn't make sense to create an entire build tool package), or the name of a build tool package (may be omitted if there is only a single build tool dependency).
* Packages export metadata in standard format (to be defined) describing where to find various contents (e.g., import paths for library packages, executable paths for program packages, build invocation commands for build tools).

# Compatibility #

We don't want to start from scratch, and would like to leverage the existing codebase at `code.dlang.org`.  So we have to maintain backwards compatibility with dub.

* A default build tool (tentatively `dub-build`) will be provided, that invokes `dub build` or otherwise replicates the functionality of `dub build`. Most existing packages will default to this manner of building, so that they will work without any additional effort.
