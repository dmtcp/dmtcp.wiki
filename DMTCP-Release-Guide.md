
This guide describes the process of doing an official release of DMTCP.

-----------------------------------------------------------------------

## Prerequisites

1. Go to [DMTCP github milestones](https://github.com/dmtcp/dmtcp/milestones) and create a milestone for the intended release.

1. Add this milestone to open issues that should be resolved for the release.

1. Create a new issue `Release notes for <VERSION>` with the above milestone.  This is where we'll record the changelog/news. (TODO: Create a separate Changelog file to keep track of all changes that went in.)

## Preparation
1. Go to [DMTCP github milestones](https://github.com/dmtcp/dmtcp/milestones) and tag all "unresolved" issues with the next release milestone (create the next milestone if not already created).

1. Edit the "release notes" issue to reflect the new release.

1. Update VERSION file to include the release version.  _Verify that the VERSION file has the correct version!!_

1. Update the DMTCP manpages:  (cd manpages; make)

1. Run autogen.sh to generated updated configure.ac and Makefile.in.

1. Update NEWS file.

1. Commit all files.


## Tagging the release

1. Ensure that you can build and pass all the tests.

        $ make check

2. First tag the required SHA and then push it to github:

        $ git tag <X.Y.Z>[-rcR]>
        $ git push origin <TAG>

    > NOTE: `X.Y.Z` is based on [semantic versioning](http://semver.org/) scheme. `R` is release
            candidate version that starts with 1.

    > Alternatively, you can tag the commit directly on github.com.

## Creating the Release:

1. The github Releases page will automatically show the release, because of the
   previously created tag.<br>
   Now you can download a tarball from the Releases page, and then re-upload it
   (both `dmtcp-*.tar.gz` and `dmtcp-*.tar.gz.asc`) back up to the Releases page.
   (Click the "Edit" link on the Releases page,
   and github will allow you to upload the two files.)<br><br>
   _It's important to have our own tar ball uploaded, so that we can later
   measure the number of downloads.  Github does not measure the downloads from
   the tag, itself.  Later, if someone wants to count the downloads, they can do:_

        curl -s https://api.github.com/repos/dmtcp/dmtcp/releases -o dmtcp-stats.json
        jq '.[] | .tag_name + " " + "\(.assets[]| .name + " " + "\(.download_count)")"' \
          dmtcp-stats.json

1. Share the tarball on SourceForge website (see [SourceForge release guide](http://sourceforge.net/p/forge/documentation/Release%20Files%20for%20Download/) for more information).  _Verify that the tarball on Sourceforge has the right name and that it unpacks with the right top-level directory._

1. Create a news item on SourceForge.

1. Update dmtcp.sourceforge.net to add a news item about the new release.

1. Update dmtcp.sourceforge.net/downloads.html to reflect the new release.

## Preparing a Debian release
Warning: This is work in progress, it might get rewritten... Last updated Aug 14 2019
### Part 1.  Create the package by modifying the debian subdirectory according to the Debian package guidelines.
### Part 2.  Test the Debian package as follows:
1. Create a container for Debian sid:

docker pull yarikoptic/dmtcp-sid-dev

that image was prepared using the following Dockerfile:

% cat tmp/Dockerfile
FROM debian:sid

Enable deb-src, fetch sources, install build dependencies and some extra tools
RUN sed -e 's,^deb ,deb-src ,g' /etc/apt/sources.list > /etc/apt/sources.list.d/sources.list \
   && apt-get update \
   && apt-get build-dep -y dmtcp \
   && apt-get install -y vim strace less bash gdb


2. Start the Debian container

% cd dmtcp-2.6.0  # or wherever your source are
% docker run -it --rm -v $PWD:/tmp/build yarikoptic/dmtcp-sid-dev
#### You have now mounted dmtcp-2.6.0 at /tmp/build inside the Docker container.

3. Test the Debian package:

% debian/rules build
#### Other options in debian/rules exist to build the binary package, source package, etc.

4. Send the tarball downstream, so that the Debian sponsor can submit the Debian package.


## TODO: Preparing a Fedora release
Warning: This is work in progress, it might get rewritten... Last updated Oct 12 2017

Part 1: Creating the package
1. The easiest way is to have all of this done on a Fedora machine
2. Download the required dmtcp tarball and unpack it somewhere. For example:

        $ wget https://sourceforge.net/projects/dmtcp/files/2.5.1/dmtcp-2.5.1.tar.gz
        $ tar xzf mtcp-2.5.1.tar.gz


3. make sure rpmbuild package is installed on the machine.
4. Copy (create directories if necessary) the dmtcp tarball to ~/rpmbuild/SOURCES
5. Enter the dmtcp/fedora directory (of the extracted tarball) and run:

        $ rpmbuild -ba dmtcp.spec



After the build is finished, it should result in the following fedora packages at ~/rpmbuild/RPMS/x86_64 <br>
         dmtcp-2.5.1-0.fc26.x86_64.rpm <br>
         dmtcp-debuginfo-2.5.1-0.fc26.x86_64.rpm <br>
         dtcp-devel-2.5.1-0.fc26.x86_64.rpm <br>

6. If you need/want to change the package version, e.g. from 2.5.1 to 2.5.2, edit the dmtcp/fedora/dmtcp.spec and update the Version field to the new value (and create a PR on github for the commit). Make sure a tarball with the same version exists at ~/rpmbuild/SOURCES and repeat the above steps.

Part 2: Releasing the package to Fedora
1. Create An account in the FAS (Fedora Account system)
## TODO: Preparing an OpenSUSE release
1. Install the rpm-build package on the suse machine: 

        $ sudo zypper install rpm-build

