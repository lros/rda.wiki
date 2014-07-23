This is a build system based on Gnu Make,
with the following goals, features, etc.:
* Fill-in-the-blanks makefiles for the typical cases.
* Uses Gnu Make's built-in rules and variables as much as possible
(except LOADLIBES which was obsoleted by LDLIBS about 30 years ago).
* Multiple build hosts and multiple targets.
** A target could be the "same" application compiled for a different platform,
or it could be a variant of the application for the same platform.
** Assumes each build host type can build for a subset of the targets.
* Multiple build configurations, typically debug and release.
* Each directory produces one library or executable.
* Include files are not copied anywhere.
* Python 3 is available.

I would expect other people to scavenge ideas from here
or copy the Makefiles and modify them.
There is no provision for independent projects to share the Makefiles.

### Conventions
Make variables that are internal to RDA Build begin with an underscore.
Don't use or set them.  Pretend they don't exist.

Make variables that bring information out of RDA Build start with RDA_.
Environment variables that are used by RDA Build start with RDA_.

The commonly used variables that you set in your Makefile
have no prefix or suffix, e.g. SOURCES.

### An RDA Build Makefile

Your Makefile defines
* SOURCES - the list of source files; extensions are .c .cpp, .cc, .m, .mm
* MODULE - name used for the resulting library or executable.
Defaults to the name of the directory.
* SUBDIRS - list of subdirectories to recur into first.
* One of the following dependencies (without a rule):
** all: $(RDA_LIB_STATIC)
** all: $(RDA_LIB_DYNAMIC)
** all: $(RDA_EXEC)

### Invoking RDA Build

You have to define the target and configuration.
They are the variables TARGET and CONFIG.

You can do this by setting them in your environment
using whatever method you prefer.
For example, in bash
 export TARGET=ios
 export CONFIG=debug
 make all

Alternatively you can set them on the Make command line:
 make TARGET=ios CONFIG=debug all

There is an optional third method that is enabled by setting
RDA_whatever_it_is to a nonempty value.
With this method, the RDA Build system peels off
the first two Make goals and uses them for the target and configuration.
For example,
 make ios debug all
If there is only one target or configuration available,
you are expected to know this and supply only the missing item.
If there is only one target and one configuration,
you supply neither.

This feature works by figuring out the values of TARGET and CONFIG,
and then reinvoking Make.
I could make a strong argument that it would be more appropriately
implemented as a wrapper script around Make.
