Something in [http://think-like-a-git.net/sections/graphs-and-git/garbage-collection.html](Think Like a Git) struck a chord with me. Using SVN as part of my daily workflow, occasionally I hastily commit a change without thorough testing. Other times I may accidentally omit a file. This may even happen several times, So, after the initial commit comes several new commits labelled something like: 'accidentally omitted file', 'additional bug fix', 'typo fix', 'forgot to add comment', etc.

The author goes on to address this exact scenario himself, and suggests that Git holds the solution:

_$ git commit --amend_

When we run _$ git commit --amend_, a brand new commit is created just like in SVN. However, the difference here, is that Git mimics the updating of the original commit and on the face of it this is how it appears to the user. 

**Git does this by re-routing to the new commit which includes the amends.** 

This means that under graph theory the original commit is no longer reachable. It is not yet lost, but there is no longer a path to it within our timeline. The path now points to our new updated commit. 

**Garbage Collection**

Eventually unreachable commits will be removed by a process called Garbage Collection. Or it can be invoked manually by issuing the command _$ git gc_. I believe it is triggered automatically by several git commands, meaning that your unreachable commits will be removed on a regular basis. If this behaviour is unwanted it can be disabled in the config _$ git config --global gc.auto 0_

It is possible to view all past commits, reachable and unreachable (unless they have been garbage collected) by using the reset command:

_$ git reset --hard [SHA-1]_

We can view unreachable commits by issuing a file system check command and passing the unreachable flags. Without any routing and a lack of references it will be very difficult to determine which commit we require, so this would normally be a last resort. 

_$ git fsck --unreachable_

Since the --amend option creates a new commit, we should never perform this on a public branch as it can easily lead to complex synchronisation issues and merge conflicts. It can however be a useful tool to make minor updates on your own branch and preserve a clean timeline. 

As a useful side note on the _--amend option_, we can preserve the original commit message by passing in _--no-edit_. This can save us from re-writing the original message. 


