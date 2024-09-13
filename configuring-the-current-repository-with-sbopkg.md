Thanks to slakmagik, since march 2011, this git repository is included in the default [sbopkg](http://www.sbopkg.org) set `\o/`

you can use it on -current setting these two variables in /etc/sbopkg/sbopkg.conf

`REPO_BRANCH=${REPO_BRANCH:-current}`

`REPO_NAME=${REPO_NAME:-SBo-git}`

then run sbopkg with the '-r' (remote sync) flag.

If you want to use it temporarly while having another default repository

`sbopkg -V SBo-git/current -r`

`sbopkg -V SBo-git/current -i my_package_or_queue`

would do.

# READ BELOW!
the "current" branch gets deleted and re-created on every global merge, rebasing the modifications on the newer master, and this can confuse git a little so, for every new sync don't just launch "sbopkg -r" but

`rm -fR /var/lib/sbopkg/SBo-git`

`sbopkg -r`

the "rm -fR" step might not be necessary anymore with recent versions of sbopkg.

(tnx to [idlemoor](https://github.com/idlemoor) for the [setup instructions](http://www.linuxquestions.org/questions/slackware-14/sbo-git-slackbuilds-org-on-git-with-patches-for-current-794521/#post3910079) and to [slakmagik](https://github.com/slakmagik) for the cli hints )