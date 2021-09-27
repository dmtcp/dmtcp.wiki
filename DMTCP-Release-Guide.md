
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


## Preparing a Fedora release
Last updated Aug. 17, 2020

Let's look at this initially in overview.  Note that Fedora packages can eventually
get inherited by Red Hat, and those packages can eventually get inherited
by CentOS.  You'll also see things like epel8 (distro for "CentOS 8").

First, note that DMTCP has a fedora subdirectory, with a dmtcp.spec file inside.
That dmtcp.spec file must be updated for the planned Fedora package.  Google for
Fedora spec files for documentation.

Second, you'll need a Fedora sponsor.  You'll do this by filing a "bug" at
https://bugzilla.redhat.com/.  An example is:
  https://bugzilla.redhat.com/show_bug.cgi?id=1856005
(Bug 1856005 - Review Request: dmtcp - Checkpoint/Restart functionality for Linux processes).
There will be a block:  FE-NEEDSPONSOR
In this "bug report", you'll put up a proposed Fedora package for DMTCP.

Third, you'll need a sponsor who can get you an account on a Fedora test machine,
such as f30-test.fedorainfracloud.org.

Fourth, you'll update the dmtcp.spec file and maybe DMTCP locally.  You'll copy that into
the fedora subdirectory of DMTCP and do 'make distclean' before creating the tarball.
You'll then copy everything to a Fedora test machine, and build a package (.rpm file) and a source
package (.src.rpm file).  Finally, from the Fedora test machine, you'll use 'koji'
with the source rpm package, in order to emulate a build of the package on a virtual
machine or container.  You can choose a koji machine architecture (e.g., x86-64, aarch64, etc).

Now, let's get started.                                                                      

### Part 1: Creating the package
1. Download the required dmtcp tarball and unpack it somewhere. (Or locally create a tarball
   with the correct dmtcp.spec, and after doing `make distclean`.  An example of downloading is:

        $ wget https://sourceforge.net/projects/dmtcp/files/2.6.0/dmtcp-2.6.0.tar.gz
        $ tar xzf mtcp-2.6.0.tar.gz

2. Make sure the rpmbuild package is installed on the machine.  (If it's not there,
   consider using a Fedora test machine with an account from your sponsor.
3. You'll need to create an rpmbuild directory with various empty directories.  An easy
    way is:

        $ rm -rf rpmbuild && rpmdev-setuptree

    You will now see ~/rpmbuild (in your home directory).
4. Edit the dmtcp.spec file on your home machine by updating the "Version:" field at the top to 2.6.1\~rc1 -- later we will add comments to the changelog section at the bottom of the file after all the tests pass.  Below is an example:
                                                                                    
        # Assuming $VERSION has the value 2.6.1~rc1, we set:
        Version:        2.6.1~rc1

And you will eventually have to validate the 'Source0:' field, where the
"upstream" tarball is stored.  We currently save it at sourceforge.
Verify that the Source0 URL is valid, so that you can place the final
tarball at that location.

5. Copy dmtcp.spec to ~/rpmbuild/SPECS, and copy the dmtcp tarball to ~/rpmbuild/SOURCES.
6. Copy the dmtcp/fedora/dmtcp.spec file (of the extracted tarball) to your local directory and run:

        $ rpmbuild -ba dmtcp.spec

    After the build is finished, it should result in the following fedora packages at ~/rpmbuild/RPMS/x86_64 :<br>
         dmtcp-2.5.1-0.fc26.x86_64.rpm <br>
         dmtcp-debuginfo-2.5.1-0.fc26.x86_64.rpm <br>
         dmtcp-devel-2.5.1-0.fc26.x86_64.rpm <br>

    You should also have a source package:  ~/rpmbuild/SRPMS/dmtcp-devel-2.5.1-0.fc26.x86_64.src.rpm

    If you already know that the tests pass and the rpm is correct, then simply build the source rpm (needed for the next steps):<br>
        rpmbuild -ba dmtcp.spec

7. Edit the dmtcp.spec file as needed (e.g., package version, etc.), and copy back into dmtcp/fedora/dmtcp.spec, and re-tar the DMTCP tarball and copy back into ~/rpmbuild/SOURCES and repeat the above steps.  Note that it's a good idea to try `rpmlint dmtcp.spec` to check for errors.  If you want to add a comment using '#', then double the '%' character (e.g, `# Still need to change %%install.`).

### Part 2: Releasing the package to Fedora
1. Create An account in the FAS (Fedora Account system)
2. Connect to a test server.<br>
    \# Choose virtual machine from among the available test servers, and 'ssh':<br>
    \# https://fedoraproject.org/wiki/Test_Machine_Resources_For_Package_Maintainers<br>
    ssh -i fedora_test_server_id_rsa_private_key USERNAME@f31-test.fedorainfracloud.org

3. Once logged in run the following commands to ensure the build environment is complete:<br>
    sudo dnf -y install fedora-packager<br>
    sudo dnf -y install wget<br>
    sudo dnf -y install python3<br>
    sudo dnf -y groupinstall 'Development Tools'<br>
    sudo dnf -y install gcc-c++
    [ On older Fedora/CentOS, you may have to use 'yum' instead of 'dnf'. ]

4. Type the following commands for the Fedora Account System:

    echo "pgrosu" > ~/.fedora.upn<br>
    cat ~/.fedora.upn<br>
    cd ~

5. Copy your dmtcp.spec and dmtcp-*.tar.gz file to the Fedora test machine.

    scp -i fedora_test_server_id_rsa_private_key dmtcp.spec dmtcp-VERSION.tar.gz USERNAME@f31-test.fedorainfracloud.org:<br>
    Use 'rpmbuild' as before, to create a source rpm file.
    (As a shortcut, you could do 'rpmbuild -bs' to build only the source RPM.)

6.  You can optionally test natively on the Fedora test machine:<br>
    mock rpmbuild/SRPMS/dmtcp-2.6.1~rc1-0.1.fc30.src.rpm

7. Or else, you can do cross-builds on other architectures, using koji.<br>
  a.  Get a ticket for koji: use the following kinit command in a Terminal.
      The domain is case-sensitive, so keep FEDORAPROJECT.ORG upper case.
      Use same password as to ssh to the test machine.<br>
      &nbsp;&nbsp;&nbsp;&nbsp; kinit USERNAME@FEDORAPROJECT.ORG<br>
  b.  List available distributions to mock build on.<br>
      &nbsp;&nbsp;&nbsp;&nbsp; koji list-targets  

8.  Now that you have a koji token, the lines below show the use of 'koji build'.
    The filename is the output of rpmbuild (from above), containing the SRPMS directory.
    f30 was chosen from output of 'koji list-targets'; can cross-build
    to different release.  The 'rpmbuild -bs' will populate the SRPMS dir.
    [Note that f30 and fc30 both occur below, and must correspond.]
    [Save yourself some time here, and verify that dmtcp.spec includes
    all dependencies, such as gcc-c++.  The package name is discoverable
    with commands like:  sudo yum install /usr/bin/g++
    Even though your test machine has the package, the koji build machine
    might not have the package.]    

    rpmbuild -bs rpmbuild/SPECS/dmtcp.spec<br>
    koji build --scratch f30 /home/fedora/USER/rpmbuild/SRPMS/dmtcp-2.6.1~rc1-0.1.fc30.src.rpm<br>
[ For cross-builds, see below. ]
[For cross-platform, note that we can replace the target 'f30' by something
else like 'epel7'.  I'm not sure if we first need to use rpmbuild to build
a different .src.rpm for epel7 instead of 'fc30'.  We can try using
rpmbuild -bs --target x86_64_epel7-linux SPECS/dmtcp.spec
But when I try that, the .src.rpm is not different from no target. ]

9. The previous command will display "Task Info:" or a "Created task:"
    and a URL.  Go to the URL (which looks like the example, below).
      https://koji.fedoraproject.org/koji/taskinfo?taskID=39544356

10.  Wait until the URL tab completes.  Look for each red-colored architecture under "Descendants: build".
     For each architecture, click on it, and click on _every_ phase, and check
     each reported error locally.
     Update the dmtcp tarball, and begin again from the top.   

11.  Apply 'rpmlint -i' to dmtcp.spec and to the source rpm in SRPMS
      https://jfearn.fedorapeople.org/fdocs/en-US/Fedora_Draft_Documentation/0.1/html/Packagers_Guide/sect-Packagers_Guide-Testing_a_Package.html<br>
     Also see: https://fedoraproject.org/wiki/Common_Rpmlint_issues
     Pay special attention to the "Source0" field in dmtcp.spec.
    It must now point to an actual tarball  for the dmtcp release,
    with an up-to-date dmtcp.spec
    [ Use one tarball, and extract dmtcp.spec and create source rpm from common tarball.
    Otherwise, you get false errors from rpmlint (probably due to timestamps). ]  

### Part 3:  More on getting a sponsor.  (But updating a new package should be easier after that.)<br>
0. If you have already been sponsored, go to https://docs.fedoraproject.org/en-US/package-maintainers/Package_Maintenance_Guide/#typical_fedpkg_session
   and follow those instructions.  (Note that 'fedpkg' is built on top of 'git'.  You are creating a git repo with each branch for a different Fedora release.)  Optionally (not needed for us), see package update:  https://docs.fedoraproject.org/en-US/package-maintainers/Package_Update_Guide/<br>
Roughly (starting with typical_fedpkg_session):<br>

        fedpkg clone dmtcp && cd dmtcp
        fedpkg sources
        fedpkg new-sources  TARBALL
        fedpkg commit -p -c
        fedpkg build
        fedpkg update
        fedpkg switch-branch (f35, rawhide, etc.)
        [ fedpkg merge-branch ... ]

1. Place dmtcp.spec and source rpm in any public place (e.g., on university web).
This will be the input to the Fedora review.

2. Run fedora-review
   [ For details, see file in this directory:  "Fedora Review Instructions.txt"
   But the essence is to prepare and run the fedora-review command, below. ]
   /usr/bin/fedora-review --rpm-spec -n rpmbuild/SRPMS/dmtcp-2.6.1~rc1-0.1.fc31.src.rpm
   See: https://www.systutorials.com/docs/linux/man/1-fedora-review/
   You will be creating a bugzilla report at https://bugzilla.redhat.com, and you will
   label it as "Review Request: DMTCP".
   [ Usage: man fedora-review]
   Go back to Step 13 with a new tarball with the fixes.

3. Review process (FILL IN) (if no sponsor available; to be assigned a sponsor)
    [ A single review will recognize your package for all Fedora distro:
    (e.g., Fedora 30, Fedora 31, EPEL7 (CentOS 7), EPEL8 (CentOS 8)) ]

4. fedpkg (FILL IN) (once sponsored:  see also step 0, above) (using Fedora git site)
    [ For a cross-build, could go to f31 or epel7, and do:
     fedpkg --release epel8 build --scratch --srpm   ]  

## TODO: Preparing an OpenSUSE release
1. Install the rpm-build package on the suse machine:<br>

        $ sudo zypper install rpm-build

