# Developing SystemImager

## Design Goals

The design goal for SystemImager was to create a tool that was both easy
and fast to use, allowing system administrators to perform incremental
upgrades that minimized system disruptions and provided software
independent of any packaging system.  The specific requirements follow:

* Images should be pulled from a working system.
* Unattended installs are a must.
* The unattended install system has to be able to repartition the
  destination drive(s).
* System administrators who don't completely understand the tool should
  be able to use it.
* The install should be easy and quick so that it can be useful
  immediately without a lot of site-specific customization.
* Images should be stored as normal files to allow for incremental
  upgrades, as opposed to "dd" style block level images of physical
  disks.
* The SystemImager software should be independent of any and all
  packaging systems (such as RPM) in order to easily accommodate
  different distributions.
* SystemImager should be able to store multiple images for different
  types of systems and for revision control.
* A mechanism should be available to let unattended install clients
  know which image to install.
* SystemImager should have a command line interface that can easily be
  wrapped with a GUI.

## Development of SystemImager Architecture

Minimal system requirements were a top priority for SystemImager, which
began as a series of utilities written as shell scripts.  However, shell
scripts were inadequate as SystemImager matured and its utilities became
more complex.  Perl, part of most Linux installs and possessing minimal system
requirements, then replaced shell scripts.  Using Perl, developers have
been able to generate cleaner, more advanced code.

SystemImager architecture was designed to be open to modification at
every level.  The protocol for transferring files during installs
and updates is currently `rsync(1)`, but the modular
code easily allows drop-in replacements as is appropriate.  All unicast
file transfer mechanisms, including `rsync(1)` are
implemented in a "pull" fashion, which is generally considered to be
superior to a "push," because it is much easier to monitor the state of
the receiving system prior to and during the file transfers.

## Versioning

SystemImager releases use an "A.B.C.D" numbering scheme similar to that
used by the Linux kernel.

### Synopsis

`VERSION.MAJOR.MINOR[.EXTRAVERSION]`

### Official release

* SystemImager official releases are denoted using a standard
  triplet of integers: `VERSION.MAJOR.MINOR`.
* The basic intent is that a <emphasis>VERSION</emphasis> increment
  indicates a major architectural change, a
  `MAJOR` increment indicates major improvements
  and a `MINOR` increment indicates a bug fix
  release or a release with minor improvements.
* An odd `MAJOR` number indicates an unstable
  release, an even number indicates a stable release.
* An odd <emphasis>MINOR</emphasis> number indicates a pre-release
  or a release candidate (see  below) of the
  `VERSION.MAJOR.(MINOR + 1)`, an even number
  always indicates an official release (stable or unstable,
  depening on the `MAJOR` number).
* A pre-release is always considered unstable, even if
  `MAJOR` is a even number.
* Official releases are always distributed uploading the files
  and packages via the
  [http://sourceforge.net/project/showfiles.php?group_id=259](SourceForge file release system).

### Development pre-release

* Development pre-release or release candidate versions use an
  additional integer at the end of the version string:
  `VERSION.MAJOR.MINOR.EXTRAVERSION`. By definition the
  `EXTRAVERSION` number can be appended only if the `MINOR`
  number is odd (pre-release or releaes candidate).
* The first 3 numbers (`VERSION`, `MAJOR` and `MINOR`) define
  the version of the next official release, that will be
  called: `VERSION.MAJOR.(MINOR + 1)`.
* `EXTRAVERSION` should always contain the string `gitNUMBER`, where
  `NUMBER` is a reference to the date (format `YYYMMDD`) of the last
  commit (checked into http://svn.systemimager.org). By default a
  pre-release is always based on the exact content of the SVN branch
  `MAJOR.MINOR.x`. Otherwise an additional comment, string, abbreviation,
  etc. must be appended, that can identify for example:
  * the name of the developer (i.e. `.git20170625arighi`),
  * an explicative name of a new feature present only in the
    local repository of a developer (i.e. `git20200328bittorrent`),
  * a name that identify the origin of the source repository
    (i.e. `.git20180123master`, `.git20180921udevbranch`, etc.).

### Examples

* Stable mainline:
  * 3.8.0
  * 3.8.2
  * 3.8.4
  * ...
* Unstable:
  * 3.9.0
  * 3.9.2
  * 3.9.4
  * ...
* Pre-release:
  * `3.9.1.git20150612` = pre-release of 3.9.2
    (based on GIT last commit 12th June 2015)
  * `3.9.5.git20180317veryexperimentalfeature` =
    pre-release of 3.9.6 (based on GIT last commit 12th June 2015 + adds the
    new cool "veryexperimentalfeature" that is not yet checked in
    the git repository)
  * `3.8.5.git20140930arighi` = pre-release of
    3.8.6 (based on GIT last commit 30 Sept 2014 + customizations added by
    the developer arighi, not yet checked in the svn repository)

## Using GIT

SystemImager is maintained in GIT at [https://github.com/finley/SystemImager](https://github.com/finley/SystemImager).
To easily submit patches for future releases, it's strongly suggested
to generate them against the code in GIT (see also the submitting patches
section below). There are typically three active branches at any given
time: the current stable branch, the current unstable branch and the
development branch (called `master`). If you are fixing a bug that exists
in the current stable release, generate a patch against the stable branch.
If you are adding a new feature or fixing a bug that is only in the unstable
or development branch, use the trunk.

Instructions for accessing the SVN repository can be found at
[SystemImager Wiki](https://github.com/finley/SystemImager/wiki)

## Submitting Patches

Following are suggested guidelines for submitting packages for a future
release that make it easier to incorporate the changes.

### Select e-mail destination

Always send your patches to:
[sisuite-devel@lists.sourceforge.net](mailto:sisuite-devel@lists.sourceforge.net).

### Separate logical changes

If your changes include multiple bug fixes and performance enhancements,
separate those changes into two or more patches. On the other hand, if
you make a single change to numerous files, group those changes into a
single patch. Thus a single logical change is contained within a 
patch. If one patch depends on another patch in order for a change to be
complete, that is OK. Simply note "this patch depends on patch X" in your
patch description. If you cannot condense your patch set into a smaller
set of patches, then only post say 15 or so at a time and wait for review
and integration.

### Email subject format
