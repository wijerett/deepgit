 commit, working tree clean
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout master
error: pathspec 'master' did not match any file(s) known to git
jeremy-w@jeremy-w:~/repos/deepgit$ git log
commit 9f21a213c187c15df80100122a1e3b5dc176ff39 (HEAD -> iss53, main)
Author: wijerett <winnettjeremy@gmail.com>
Date:   Tue Jul 21 09:30:10 2026 -0400

    Create fourth file

commit bccc832c17f783a8c2847e8eb9edaa8f22cfc6ed
Author: wijerett <winnettjeremy@gmail.com>
Date:   Tue Jul 21 09:29:48 2026 -0400

    Create third file
    Switched to branch 'iss53'
jeremy-w@jeremy-w:~/repos/deepgit$ code test1.md
jeremy-w@jeremy-w:~/repos/deepgit$ git commit -a -m 'finish new footer'
[iss53 1d17ca3] finish new footer
 1 file changed, 15 insertions(+)
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout master
error: pathspec 'master' did not match any file(s) known to git
jeremy-w@jeremy-w:~/repos/deepgit$ git merge iss53
Already up to date.
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout iss53
Already on 'iss53'
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout main
Switched to branch 'main'
Your branch is based on 'origin/main', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)
jeremy-w@jeremy-w:~/repos/deepgit$ git merge iss53
Merge made by the 'ort' strategy.
jeremy-w@jeremy-w:~/repos/deepgit$ git branch -d iss53
Deleted branch iss53 (was 1d17ca3).
jeremy-w@jeremy-w:~/repos/deepgit$ git status
On branch main
Your branch is based on 'origin/main', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)

nothing to commit, working tree clean
jeremy-w@jeremy-w:~/repos/deepgit$ git mergetool

Switched to branch 'iss53'
jeremy-w@jeremy-w:~/repos/deepgit$ code test1.md
jeremy-w@jeremy-w:~/repos/deepgit$ git commit -a -m 'finish new footer'
[iss53 1d17ca3] finish new footer
 1 file changed, 15 insertions(+)
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout master
error: pathspec 'master' did not match any file(s) known to git
jeremy-w@jeremy-w:~/repos/deepgit$ git merge iss53
Already up to date.
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout iss53
Already on 'iss53'
jeremy-w@jeremy-w:~/repos/deepgit$ git checkout main
Switched to branch 'main'
Your branch is based on 'origin/main', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)
jeremy-w@jeremy-w:~/repos/deepgit$ git merge iss53
Merge made by the 'ort' strategy.
jeremy-w@jeremy-w:~/repos/deepgit$ git branch -d iss53
Deleted branch iss53 (was 1d17ca3).
jeremy-w@jeremy-w:~/repos/deepgit$ git status
On branch main
Your branch is based on 'origin/main', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)

nothing to commit, working tree clean
jeremy-w@jeremy-w:~/repos/deepgit$ git mergetool

testtesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttest


testtesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttesttestv


client rebase to main


clientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclientclient

rebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebaserebase