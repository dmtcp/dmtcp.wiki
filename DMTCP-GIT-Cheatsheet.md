Git  cheat sheet for DMTCP developers. Please feel free to modify as needed.

*WARNING*:

1. **MOST IMPORTANT:**  If you get into a state where you don't want to be, then copy your entire directory tree somewhere else for safety.  Then try `git reset --soft HEAD~1` to undo one local commit at a time.  Then try applying the advice below.

2. If you have any doubts about the commit history in your local repository, do not push the changes to the Github repository and ask for help instead.

3. Never do a force push, i.e., never use `git push --force`. A force push can potentially destroy the commit history. 

4. Do not use a plain 'git pull' (without the --rebase option) unless you know what you are doing.  If you do a 'git pull' by accident and see conflicts, do 'git reset --hard HEAD' to discard the current in-progress pull and continue with 'git pull --rebase'.
*(There is a crucial difference between svn and git here.  In svn, if two people edit two independent files, it is safe to commit them in any order.  There is no conflict.  But in git, if you fail to use the '--rebase' flag, then git will create two branches from the two independent commits, and then do the trivial 'git merge' of the two independent files.  'git merge' can create problems.)*

5. Do no use 'git merge' unless you know what you are doing and are aware of what the end result will look like.  See https://www.atlassian.com/git/tutorials/merging-vs-rebasing for a explanation of merging and rebasing.

### Table of Contents

 * [The Github Model](#the-github-model)
 * [One-time initialization](#one-time-initialization)
 * [Basic workflow](#basic-workflow)
 * [Working with local branches](#working-with-local-branches)
 * [Playing with local commits](#playing-with-local-commits)
 * [Maintaining your private DMTCP fork on Github with your private branches](#maintaining-your-private-dmtcp-fork-on-github-with-your-private-branches)
   * [Extended example of above (maintaining your own fork)](#extended-example-of-above-maintaining-your-own-fork)
 * [Creating a pull request](#creating-a-pull-request)
 * [Moving from a read-only to read-write repository](#moving-from-a-read-only-to-read-write-repository)
 * [Caveats](#caveats)

### The Github Model:

A "fork" is a copy of the main project under your Github account. While the main project could be owned by an organization or a group of developers/maintainers, you are free to fork a copy of the project under your account, and modify it to your liking. A corollary of this is that your fork will get outdated from time-to-time, as other developers continue to contribute to the main project. So you'll need to occasionally update your fork with the latest commits from the main project.

If you intend to contribute or submit your patches/changes to the main project, the basic idea is that first, you commit your changes to your fork, and then create a request to merge your proposed changes to the main project (a.k.a., a pull request).

The maintainers of the project can then review your proposal, and if they approve it, merge it with the main branch.

Sometimes they might ask you to rework your patch. In this case, you go back and change the code, commit your changes, and push the changes to your fork (to the same branch that was used to create the previous merge (a.k.a., pull) request). Github automatically updates the merge (a.k.a., pull) request when you push to the fork. The maintainers can then look at the updated proposal, approve, and merge it with the main branch.

Of course, you can keep your changes to yourself, if the changes are very specific to your use case, and continue to work off of your fork.

### One-time initialization:

1. Create github account:

    1. Follow the steps listed at https://help.github.com/articles/set-up-git.

    1. If you plan to push changes directly to the github repository, have yourself added as a developer to the dmtcp project.

1. Create a fork of the DMTCP repository in your Github account: 
    1. Go to https://github.com/dmtcp/dmtcp and click on the "fork" button near the top right corner.

1. Clone the main repository to get the source code:

        git clone git@github.com:dmtcp/dmtcp.git

1. To clone the repository from your fork, under your Github account, use the following command:

        git clone git@github.com:<GITHUB-USER-NAME>/dmtcp.git
    

### Basic workflow:

_NOTE:  'origin' is the DMTCP repo at github.  "remote" refers to a remote repository (thus 'origin' is also a remote). 'master' is the main branch (trunk) in a git repo (local or remote).  The term '<remote>/<branch>' is used to refer to a specific branch on a particular remote. Hence, 'master' is the main branch of your local repo, while 'origin/master' is the main branch of the DMTCP repo at github.  'HEAD' is usually the latest revision of a branch.  'HEAD~2' refers to two revisions prior to 'HEAD'._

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

1. If the changeset is non-trivial, you should create a pull-request and ask other to do a code-review. See [creating pull request](#creating-pull-request) for more information.


1. Push your changes to github repository:

  At some point your history looks something like this:

        ...A->B->C->D->E->F (master on github repository)
                  \
                   P->Q->R (master in your local repository)

  As we can see, the two repositories diverged after commit 'C'.  At this point, we need to update our local repository/branch, essentially to _rewrite_ our local history of commits, so that it changes

       FROM: ...A->B->C->P->Q->R

         TO: ...A->B->C->D->E->F->P->Q->R

  After we update our local repository/branch in this way, we can now push our local changes to the github repository in a compatible way, without worrying about a conflict with the github repo.  It will look as if our commits P->Q->R are on top of the master HEAD.

  Here are the steps to achieve the above results:

        # make sure you do not have any uncommitted changes
        # git will refuse to rewrite your local history of commits if there are uncommitted changes
        git status
        # Now get the latest changes from the github repo
        git pull --rebase origin master  # 'origin' and 'master' are optional
        # resolve conflicts, if any (See below on resolving conflicts)
        # Now push changes to the "origin" from your "master"
        git push origin master # 'origin' and 'master' are optional

1. _Notes on the above use of 'git pull' and 'git push':_

    1. Note that 'git pull --rebase' will create the local history `...A->B->C->D->E->F->P->Q->R`.  If you forget and instead type 'git pull', then you will have created the local history `...A->B->C->P->Q->R->D->E->F`.  If this happens, _do not attempt to re-order commits in your local history_.  That is unlikely to succeed.  Instead, do:  `git log`, and look for the last commit of the log that was valid before the bad pull.  Then do: `git reset --hard <HASH>` where &lt;HASH&gt; is the hash code associated with that last valid commit.  You have now reverted the bad pull.  You can then do `git pull --rebase` and continue as above.

    1. If you cloned the dmtcp repository and you have commit rights, "git push" will push your changes into the repository.

    1. If you cloned your own private fork of the dmtcp repository, this will push the changes to your private fork.  At this point you can create a pull request on github.com. See https://help.github.com/articles/using-pull-requests for more information about pull requests.
 
1. Resolving conflicts: 
    During `git pull --rebase`, there might be some conflicts. In such situations,
    git will give you an error message. To resolve the conflict, do the
    following:

        # List the conflicting files:
        git status # will list the conflicting files as "both modified"
        # manually edit the files (search for '<<<' in conflicting files):
        vi <filename>
        ...
        # Once you have edited the file(s), mark them as resolved by doing a 'git add'.
        # (git will still list the files as "both modified" until you use 'git add'.)
        #  In git, 'git add' is used both:  (1) to stage a file for a commit; and
        #  (2) to resolve a conflict
        git add <filename> ...
        git rebase --continue
        # You may need to type 'git rebase --continue' several times,
        #   in the case that you have multiple conflicting commits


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

### Playing with local commits:

1. Reorder commits in your local branch:

        # make sure you do not have any uncommitted changes.
        git rebase -i HEAD~10

    This will open an editor with last 10 commits. Each commit is represented
    by its sha hash and the short commit message.

    1. To delete a commit, just delete the corresponding line.
    2. To reorder commits, reorder the corresponding lines.


2. Merging several commits into a single commit:

    1. Execute `git rebase -i HEAD~10` to open the editor.
    
    1. Reorder the commits so that the commits to be merged are contiguous.

    1. From the second commit onwards, replace the "pick" keyword with "squash". 

    1. Save and exit the editor.

    1. A new editor window will open with squashed commit messages from the various commits.

    1. Update the commit message as needed. Save and exit the editor.

    1. Confirm with `git log`.
    
### Maintaining your private DMTCP fork on Github with your private branches:

_*TERMINOLOGY NEEDED TO UNDERSTAND THIS SECTION:*_  "forked repo" (a repo at USER/dmtcp, instead of the repo dmtcp/dmtcp), "a remote in your local dmtcp-git", "private repo", "local branch", "git checkout < local >" (where < local > should be replaced by ???)

_*MISSING CONTEXT:*_  How do you list all of your forked repos?  How do you list all of your local branchnames?  How do you list all of your remote branchnames on your forked repos?  What is a remotename (maybe the name of a forked repo?)??  What is a < local >, and how would you list the name of your < local >?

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

#### Extended example of above (maintaining your own fork):

Here are the simple steps (after you have created a fork in your account):

One time setup:

1. git clone git@github.com:dmtcp/dmtcp.git

2. cd dmtcp

3. git remote add gc00 git@github.com:gc00/dmtcp.git
   
   Here gc00 is an alias for the remote repository hosted at:
   git@github.com:gc00/dmtcp.git.

4. git fetch gc00

At this point you have configured two remotes:

a. "origin" -- the default remote pointing to the original clone source
(i.e., git@github.com:dmtcp/dmtcp.git)

b. "gc00" -- the one we added in step 3 above (git@github.com:
gc00/dmtcp.git)

You can add more remotes as needed.  To view the remotes, type `git remote -v`.

Now let's assume you made some local commits in a local branch. To push
them to your forked repo, do:

    git push gc00 some-useful-branch-name

This command will push commits from the local branch to the "gc00" remote. It
first creates a new branch called: "some-useful-name" on the "gc00" remote and
then pushes the changes from the local branch to the remote branch.


### Creating a pull request:

1. Make sure you have a private fork of the DMTCP repo under your account.

1. Push changes to your private fork as shown above.

1. At this point, we can create a pull request to allow others to do a code-review before the changes are pushed into the master branch of the main repository.

1. To create a pull request, go to your private fork (github.com/<USER>/dmtcp.git) and select the branch that you want to create pull request for.

1. Click the "Pull Request" button, edit description, and publish the request.

1. You can update your pull request automatically by pushing changes to the corresponding branch.

1. Once satisfied with the changes, it's now time to push the changes into dmtcp/dmtcp master.  _IS THIS DONE BY: git checkout -b master ??_

Notice that this will not create separate pull requests for each commit. Instead, all your commits are part of a single pull request. See https://help.github.com/articles/using-pull-requests for more information about pull requests.

_these are some gotchas to be aware of in the above instructions._

1. First of all, master is a branch.  But you will have to use -f if you are pushing to myremote/master, where myremote is the name of the forked repo that you created.  So, it is better to use a different branch from master.  At least this will allow you to do separate pull-requests in parallel, with each pull-request corresponding to a different BRANCHNAME,

2. Second, to switch to a different branch, do not use the "git branch" command.  Instead use the "git checkout" command.  Assuming that this is a pre-existing branch (assuming you created the branch at the github site), do not use the -b flag.  The "-b" flag stands for "branch", and hence it should be avoided when checking out a branch.<br>
***IMPORTANT:  Note that 'git checkout' is used to mean 'switch to another branch', and 'git checkout' is also used to mean 'get the files from the remote repo and over-write any local work that I've done'.  If you're using 'git checkout' in the meaning of 'switch to another branch', then copy your entire working directory tree to a backup directory tree first.  This will save you lots of heartache.***

3. Third, a disadvantage of having used a branch that is not "master" is that you will probably want to adjust your commits with the "git rebase --interactive" command.  This will not work.  You will be tempted to type "git rebase --interactive".  That will produce a git message:  "There is no tracking information for the current branch.  Please specify which branch you want to rebase against."  You will then be tempted to type "git rebase --interactive BRANCHNAME".  That will produce a trivial interactive session with the "noop" commit.  If you want to rebase your commits on BRANCHNAME, then you should type "git rebase --interactive master", where "master" is the name of the branch that you should avoid in these operations.

4.  You still need to push your changes to your remoted forked repo.  For example, 'git push gc00'.  'git remote -v' will show you your choices for a remote repo.  Git is likely here to ask for a branchname, and then give an obscure error message about why you can't use a branch name.  A solution is to switch to the 'master' branch (see previous item).  In this case, you will have to do:  'git push -f gc00'.  Note that git will probably not allow you to push to gc00 on the main branch unless you type '-f'.<br>
***NOTE:  This is a dangerous operation.  If you forget to type 'gc00' above, you will be pushing into the main trunk, even though there has been no pull request yet.***

5.  If all went well, "git status" shows that you are still on the BRANCHNAME branch.  You should now be able to go to the github site, and generate a pull request for myremote/BRANCHNAME, where myremote is the name of your forked repo.

### Moving from a read-only to read-write repository:

If you have checked out a read-only version from github and have some local commits that you need to push to github, you need to do the following:

        git remote set-url origin git@github.com:dmtcp/dmtcp.git
        git fetch origin
        # From this point onwards you can push to the new origin
        # (assuming you have rw permissions).

### Caveats:

1. You might see "Not currently on any branch." if you are in the middle of a rebase. Do 'git rebase --continue' to finish the rebase.  Eventually, you will see a 'No rebase in progress?' message. This tells us that the rebase is complete and we should be on the correct branch now.

1. Sometimes, in the middle of a rebase, git will be ornery and repeatedly claim that your version has a conflict with the main repo.  This happens when more than one of your local commits conflicts with the origin/master commits.  The solution is to keep resolving these commits and continue with 'git rebase --continue'.