Git  cheat sheet for DMTCP developers. Please feel free to modify as needed.

##### Table of Contents

[One-time initialization] (#init)

[Basic workflow] (#basic-workflow)

[Managing local branches] (#local-branches)

[Playing with local commits] (#rebase-commits)

[Maintaining dmtcp fork] (#fork-repo)

[Moving from read-only to read-write repo] (#read-only-repo)


<a name="init"/>
### One-time initialization:

1. Create github account:

    1. Follow the steps listed at https://help.github.com/articles/set-up-git.

    1. If you plan to push changes directly to the github repository, have yourself added as a developer to the dmtcp project.

    1. Alternatively, create a private fork of the dmtcp repository in your github account and push changes to your private fork. You can then create a pull request to merge your changes into the dmtcp repository.  See https://help.github.com/articles/using-pull-requests for getting started with pull requests.

1. Clone the repository to get the source code:

        git clone git@github.com:dmtcp/dmtcp.git

  To clone your private repository, use the following command:

        git clone git@github.com:<GITHUB-USER-NAME>/dmtcp.git
    

<a name="basic-workflow"/>
### Basic workflow:

_NOTE:  'origin' is the DMTCP repo at github.  'origin/master' is the main branch (trunk) for the DMTCP repo. (Actually, 'origin/master' seems to be a local branch that can be updated using 'git fetch', but 'git pull'' usually does this automatically by pulling from the remote 'origin/master'.)  However, 'master' is usually the main branch of the local repo.  'HEAD' is usually the latest revision of a branch.  'HEAD~2' refers to two revisions prior to 'HEAD'._

1. Local commits:

        git branch # Check your current branch
        # Make some local changes
        hack; hack; hack;
        git status # Check status of your current work tree
        git add <file1> <dir1> ... # stage files or dirs for commit
        git commit # commit the changes locally.
        # repeat
        hack; hack; hack;
        git add .
        git commit

1. Push your changes to github repository:
 
        # make sure you do not have any uncommitted changes
        git status
        # Now get the latest changes from svn.
        git pull --rebase origin master
        # resolve conflicts, if any.
        # Now push changes to your "origin"
        git push origin master

    1. If you cloned the dmtcp repository and you have commit writes, "git push" will push your changes into the repository.

    1. If you clones your private fork of dmtcp repository, this will push the changes to your private fork.  At this poing you can create a pull request on github.com. See https://help.github.com/articles/using-pull-requests for more information about pull requests.
 
1. Resolving conflicts: 
    During `git pull --rebase`, there might be some conflicts. In such situations,
    git will give you an error message. To resolve the conflict, do the
    following:

        # List the conflicting files:
        git status # will list the conflicting files as "both modified"
        # Search for '<<<' in files, to see any conficts in the files with "both modified":
        grep -r '<<<' ./
        # manually edit the files:
        vi <filename>
        ...
        # git will still list the files as "both modified" until you use 'git add'
        # In git, 'git add' means both:  (1) to stage a file for a commit; and (2) to resolve a conflict
        git add <filename> ...
        git rebase --continue
        # You may need to type 'git rebase --continue' several times, if you have multiple commits
        git rebase --continue

_NOTE:  If git eventually tells you "Not currently on any branch.", try maybe 'git pull origin master'.  You might see "Not currently on any branch." if you are in the middle of a 'git rebase --continue'.  You can test this by typing 'git rebase --continue' and seeing if you get the error message 'No rebase in progress?'.  Sometimes, in the middle of a rebase, git will be ornery and repeatedly claim that your version has a conflict with the main repo.  A quick way to insist that your version is correct is 'git checkout --ours <FILE> ...'_

<a name="local-branches"/>
### Working with local branches:

1. List branches

        git branch # Lists local branches
        git branch -a # Also lists remote branches

1. Create a local branch and immediately switch to it:

        git checkout -b <newbranch>
        # repeat "hack; git add; git commit"
        git svn rebase # get svn updates
        git svn dcommit # commit changes to svn

1. To switch to a different branch:

        # If there are any unstaged changes, they will be moved to the new branch.
        git checkout <branchname>

1. Moving commits between branches

        # find the commit from the <otherbranch> that you want to move to your
        # current branch        
        git log <otherbranch>
        # Now cherry-pick the commit
        git cherry-pick <commit-sha-from-otherbranch>
        git log # You should now see the commit.

<a name="rebase-commits"/>
### Playing with commits:

1. Reorder commits in your local branch:

        git rebase -i HEAD~10

    This will open an editor with last 10 commits. Each commit is represented
    by its sha hash and the short commit message.

    1. To delete a commit, just delete the corresponding line.
    2. To reorder commits, reorder the corresponding lines.

    _**FIXME:**  In some cases, you will instead get the message 'Working tree is dirty', accompanied
    by a series of statements 'FILE: needs update'.  In this case, ask an expert what to do.  (It probably
    means that you have some local edits that have not been committed, along with commits that were pulled
    from the outside.  Commit your local edits, and you can then combine them with the external commit.
    Alternatively, revert your local edits if you no longer want them.)_

2. Merging several commits into a single commit:

    1. Execute `git rebase -i HEAD~10` to open the editor.
    
    1. Reorder the commits so that the commits to be merged are contiguous.

    1. From the second commit onwards, replace the "pick" keyword with "squash". 

    1. Save and exit the editor.

    1. A new editor window will open with squashed commit messages from the various commits.

    1. Update the commit message as needed. Save and exit the editor.

    1. Confirm with `git log`.
    
<a name="fork-repo"/>
### Maintaining your private dmtcp fork on github with your private branches:

Sometimes, it is useful to push your local branches to github to make it more accessible. Here is a list of steps, that I use:

1. Create a fork of dmtcp/dmtcp: go to https://github.com/dmtcp/dmtcp and click on "Fork" on top right. (See [https://help.github.com/articles/fork-a-repo](https://help.github.com/articles/fork-a-repo) for more info)

1. Add this forked repo as a remote in your local dmtcp-git:

        # Add a new remote
        git remote add <remotename> https://github.com/<ur-github-username>/<ur-dmtcp-fork>

1. Push changes to your private repo from your local branch:

        # Here <remotename> is the same as you chose in when adding a new remote.
        # If <branchname> does not exist on remote, it will be created. You can always use master for the default branch.
        git push <remotename> <branchname>

1. Update your github fork:

        # First update your local branch
        git checkout <local>
        git pull --rebase
        # Now push changes to github fork
        git push <remotename> <branchname>

<a name="read-only-repo"/>
### Moving from a read-only to read-write repository:

If you have checked out a read-only version from github and have some local commits that you need to push to github, you need to do the following:

        git remote set-url origin git@github.com:dmtcp/dmtcp.git
        git fetch origin
        # From this point onwards you can push to the new origin
        # (assuming you have rw permissions).