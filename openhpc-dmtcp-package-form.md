<!---
Instructions: Please include the software name being requested in the Issue Title
above.  Then, please provide requested information for each of the sections below.
All sections are required unless marked as (Optional).

Notes:

(1) Each section begins with "#### SectionName" syntax.
(2) For sections that include pre-defined checkboxes, [ ], please indicate your
 choice via [x] syntax.
(3) Text enclosed in <!-- comment -> syntax provides additional information for
certain sections and will not be shown on the resulting issue after submission.

-->

---
#### Software Name

DMTCP

---
#### Public URL

http://dmtcp.sourceforge.net

---
#### Technical Overview
<!---
Please provide a brief summary of the component and indicate whether it
provides complimentary functionality to existing OpenHPC components or
introduces new functionality.
-->

DMTCP (Distributed MultiThreaded Checkpointing) transparently checkpoints a single-host or distributed computation in user-space -- with no modifications to user code or to the O/S. It works on most Linux applications.  This checkpointing functionality introduces new functionality.  Some MPI implementations (e.g., MVAPICH) include an MPI-specific checkpoint-restart service that disconnects the network, uses BLCR for single-host checkpointing, and then re-connects the network.  In contrast, DMTCP provides distributed checkpointing at the lower POSIX system call layer, and is independent of the particular MPI implementation being used.

---
#### Latest stable version number

DMTCP version 2.5.2

---
#### Open-source license type

LGPL-3.0

---
#### Relationship to component?
- [x] contributing developer
- [ ] user
- [ ] other

If other, please describe:


---
#### Build system
- [x] autotools-based
- [ ] CMake
- [ ] other

If other, please describe:

Does the current build system support staged path installations?
For example: ```make install DESTDIR=/tmp/foo``` (or equivalent)

- [x] yes
- [ ] no


---
#### Does component run in user space or are administrative credentials required?
- [x] user space
- [ ] admin


---
#### Does component require post-installation configuration.

- [ ] yes
- [x] no

If yes, please describe briefly:


---
#### If component is selected, are you willing and able to collaborate with OpenHPC maintainers during the integration process?
- [x] yes
- [ ] no


---
#### Does the component include test collateral (e.g. regression/verification tests) in the publicly shipped source?
- [x] yes
- [ ] no

If yes, please briefly describe the intent and location of the tests.

The tests are in TOP_LEVEL/test.  To run the full suite, do:  

        $ make -j check  
To run a particular test (e.g. the frisbee test), try 

        $ make -j check-frisbee
The test invokes:

        $ (cd test && ./autotest.py frisbee)

At a still lower level, one can do from top-level:

        $ make tidy
        $ dmtcp_launch -i5 test/frisbee # checkpoint at interval of 5 seconds
        $ ^C (kill it)
        $ dmtcp_restart ckpt_*.dmtcp

---
#### Does the component have additional software dependencies (beyond compilers/MPI) that are not part of standard Linux distributions?
- [ ] yes
- [x] no

If yes, please list the dependencies and associated licenses.


---
#### Does the component include online or installable documentation?
- [x] yes
- [ ] no

If available online, please provide URL.

  http://dmtcp.sourceforge.net/FAQ.html<br>
  Also, a DMTCP install will install various man pages for dmtcp_launch, dmtcp_restart, etc.<br>
  Most development occurs on:<br>
    https://github.com/dmtcp/dmtcp<br>
  DMTCP home page:<br>
    http://dmtcp.github.io/index.html<br>

---
#### [Optional]: Would you like to receive additional review feedback by email?

<!---
Results from the review process will be posted to corresponding GitHub issue
when available.  If you would like to optionally receive additional private
feedback, please check the yes box below and send an email to
openhpc-submissions@lists.openhpc.community with the corresponding 
Github Issue # created for your submission.
--> 

- [x] yes
- [ ] no
