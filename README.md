## Accidental commit ammend reverse

i accidentally did a git commit --amend on my changes and git push -f to remote branch. However, those changes i committed needed to go as a new commit:

fix: `git reset --soft HEAD@{1}`
```sh
# Move the current head so that it's pointing at the old commit
# Leave the index intact for redoing the commit.
# HEAD@{1} gives you "the commit that HEAD pointed at before 
# it was moved to where it currently points at". Note that this is
# different from HEAD~1, which gives you "the commit that is the
# parent node of the commit that HEAD is currently pointing to."
git reset --soft HEAD@{1}
```

This will locally show your accidentally committed with --amend changes:

```sh
android-genesis-app/chat-java   GEN-53354-chat-layout  git reset --soft HEAD@{1}
android-genesis-app/chat-java   GEN-53354-chat-layout ✚  git status
On branch GEN-53354-chat-layout
Your branch and 'origin/GEN-53354-chat-layout' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
#accidentally commited and force pushed not show again:
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   src/main/res/drawable/iq_conversation_choice_solid.xml
        new file:   src/main/res/drawable/iq_conversation_header.xml
        new file:   src/main/res/drawable/iq_conversation_header_divider.xml
#I deleeted remote branch manually in gitlab
#now add changes as a new commit
android-genesis-app/chat-java   GEN-53354-chat-layout ✚  git add .
android-genesis-app/chat-java   GEN-53354-chat-layout ✚  git commit -m "[GEN-53354]: added chat drawable components"

[GEN-53354-chat-layout 9169d72] [GEN-53354]: added chat drawable components
 3 files changed, 19 insertions(+)
 create mode 100644 src/main/res/drawable/iq_conversation_choice_solid.xml
 create mode 100644 src/main/res/drawable/iq_conversation_header.xml
 create mode 100644 src/main/res/drawable/iq_conversation_header_divider.xml
#push to remote
(base)  rdissanayakam@RBH12855  ~/vp/bitbucket/android-genesis-app/chat-java   GEN-53354-chat-layout  git push origin HEAD


## Uncommit committed files and add back to Unstaged area(preserve changes)

`git reset HEAD^`


## remove last commit from local + remote

`git reset HEAD^ --hard`

`git push -f`

## Move your not-added tracked+untracked files to a different branch

```sh
[wrong branch]$ git stash --include-untracked

$ git checkout correcnt_branch

[correnct_branch]$ git stash pop
```

## Unstage staged files

`git reset -q HEAD --`

## Unstaged only a stage single file

    git reset -q HEAD -- /Users/rdissanayakam/home/bitbucket/aws_certified_solutions_architect_associate_exam/README.MD

## Reset single file locally to remote branch version

    git checkout HEAD -- my-file.txt

## Reset file locally to remote origin/master version

    git checkout origin/master my-file.txt

## Get commit number of a branch (assuming only one commit in branch)

    git rev-parse bugs/BUG-16789

```sh
    (base)genesis-projects/vieques   bugs/BUG-16789  git rev-parse bugs/BUG-16789
    5e10297e280f41a81b440425181014c717087be3
```

if you just cannot seem to get your commit hash correct (i.e. your local pr shows a merge commit and its cmmit hash is different from commit hash in your PR for main branch, just use commit hash of PR for main branch)


## Delete local branches not in remote 

`git remote prune origin`

if references existed to old branches remove them:

```sh
git checkout release

fatal: cannot lock ref 'refs/heads/release': 'refs/heads/release/ned' exists; cannot create 'refs/heads/release'

git update-ref -d refs/heads/release/ned
```

## git error solved: The remote end hung up unexpectedly

When pushing a large amount of data (initial push of a big repository, change with very big file(s)) may require a higher http.postBuffer setting on your git client (not the server). From https://www.kernel.org/pub/software/scm/git/docs/git-config.html


Configuration on your reverse proxy. Usually ngnix the parameter client_max_body_size is a blocker. The reverse proxy may also have a connection timeout that's closing the connection (e.g. TimeOut or ProxyTimeout in apache, proxy_read_timeout in ngnix). Try bypassing the proxy by pushing directly to Bitbucket Server IP:port. If this works, it's highly likely that the proxy server is causing the early disconnect and needs to be tuned.
User is using an outbound proxy on his machine that is causing the issue.
Resolution
Increase the Git buffer size to the largest individual file size of your repo:

`git config --global http.postBuffer 157286400`




## Cherry pick a commit  to release branch

### get commithash of PR

**do not rebase with main as this will introduce a new merge commit. just get commit for your change in branch**
`git rev-parse bugs/BUG-16789 `

### get relase branch
`git fetch`

`git checkout release`

### create branch  from relase and cherry pick bugfix commit

```sh
#from latest release
git checkout -b rc/BUG-16789

git cherry-pick commithash-from-PR-above

git push origin rc/BUG-16789
```

**NOTE: If your local branches screwed up and show too many changes to be merged to release:**

Copy the (there is a copy commit button)  from branch to master merge commit (https://git.virginpulse.com/engineering/core/genesis/-/merge_requests/8933/commits : commit: 1984749fd27905a01c620e5301385c01162e5b27)

and simply do following:
```sh
git checkout release

git checkout -b rc/BUG-16789

git cherry-pick <commithash copied from gitlab> 

git push origin rc/BUG-16789
```

Now create merge request to merge to release as target branch

## Cherry Pick range of commits to release branch

In my branch that got merged to master I had two git commits instead of one:

`git log` :

commit **f6b5be165b9b96c88ad2dd9f85b775dc629cad2d** (HEAD -> features/GEN-47520, origin/features/GEN-47520)
Author: Rasanjalee Dissanayaka <rasanjalee.dissanayaka@virginpulse.com>
Date:   Tue Sep 29 13:48:11 2020 -0500

    refactored query generation to a separate AudienceQueryBuilder class

commit **88d71c9b563a92a53dc4573cc97a112b71332630**
Author: Rasanjalee Dissanayaka <rasanjalee.dissanayaka@virginpulse.com>
Date:   Fri Sep 11 08:49:51 2020 -0500

    updated ElasticAudienceService to have support filter fields

To cherry pick both commits to releease:

### get commithash of two commits in my feature branch
`f6b5be165b9b96c88ad2dd9f85b775dc629cad2d`
`88d71c9b563a92a53dc4573cc97a112b71332630`

### get relase branch
`git fetch`

`git checkout release/ned`

### create branch  from relase and cherry pick bugfix commit
`git checkout -b rc/BUG-16789`

pick range of commits to be cherry picked:
`git cherry-pick <commithash1 from feature branch above>^..<last commit hash of feature >`
**git cherry-pick 88d71c9b563a92a53dc4573cc97a112b71332630^..f6b5be165b9b96c88ad2dd9f85b775dc629cad2d**

`git push origin rc/BUG-16789`

Now make a PR from rc/BUG-16789 to release/ned

## cherry pick multiple commits (not a range) to my release branch

```sh
$ git checkout release

$ git pull

# find two commit hash values in your gitlab merged-to-main pr: 3e5e790f01b5da96fbdc5e46666a2cc4435ee23f (first), 0ddf205e3019f884b4cdecf2ac6619eaa8cbfaa8 (second)
# i cannot take range because commits are in two different dates and bring unwanted commits. so ill individually pick them

$ git checkout -b rc/bug22622

$ git cherry-pick 3e5e790f01b5da96fbdc5e46666a2cc4435ee23f #first
$ git push
$ git cherry-pick 0ddf205e3019f884b4cdecf2ac6619eaa8cbfaa8 #second
$ git push
```
## git diff a file

git diff origin/master vieques-composition/pom.xml

## Git pull rebase instead of merge

Ref: https://clubmate.fi/git-rebasing-workflow-and-resolving-merge-conflicts/

`$ git checkout main`

#### Pull in the new stuff
`$ git pull origin main`

#### Checkout your feature and rebase master to it
`$ git checkout some-feature-branch`

`$ git rebase main`

Next, Git will try to move the new commits in master to the tip of your some-feature-branch. Here’s what might happen:

1. Hopefully not, but most likely yes, Git will whine about merge conflicts.
   
2. Solve the conflicts by opening the files that have conflict, remove the inserted markers, and make it look like you want it to be.
   
3. $ `git add <file-name>` or in one clump $ `git add -A`
   
4. $ `git rebase --continue`
   
5. Rinse and repeat until Git stops whining.
   
6. $ `git push --force`

## How to undo a mistaken git rebase

if youhad just rebased testBranch, do:
$ `git reflog testBranch`

shows commit history:
```sh
73d836b testBranch@{0}: rebase finished: refs/heads/testBranch onto e806e41f1fe22624e6546abd65c332c934214891 #onto: rebase
129e6d3 testBranch@{1}: commit: some sort of commit message # before rebase commit
```

If you then do,
$ `git checkout testBranch` # if needed
$ `git reset — hard 129e6d3 `# or testBranch@{1}
and you should have the original back

## Git recover changes from uncommited/unstaged(not added) files after hard reset

I made changes locally, never added them using git add and then did a git --hard reset origin master which resulted in me loosing all changed i did

There is lot of help out there on how to recover committed or added changed but not for unstaged/non-commited ones.

I recovered them through intellij

Intellij 

-> Project structure window right click on folder where changes used to live 

->  Local history 

-> show history.

![out](./img/out1.png)

In addition to external changes, it shows files you used to have. Many versions of them. Click on the latest version of file and double click on file name (in blue below)on right hand side big window to see changes:

![out](./img/out2.png)

See changes and close following window (mine does not show a difference because i restored already so it is same as current version):

![out](./img/out3.png)

To restore to your version shown in above, right click on change and click revert:

![out](./img/out4.png)

Do this for all files you need to restore after hard reset.


## Reinitialize git remote origin

If you want to download a git project and upload to your local git repo under yours:

### clone project you need in your server
`git clone git@git.redbrickhealth.net:dev/rbh-cloud-nginx.git`

### create a git repo in your server with same name and copy its clone url
my server clone url: git@bitbucket.org:dmrhimali/rbh-cloud-nginx.git

### reinitialize git
$ `git remote set-url origin git@bitbucket.org:dmrhimali/rbh-cloud-nginx.git`

### verify new origin and push to my server repo    
$ `git remote -v `

$ `git push -u origin master`

## Amend most recent commit

Do your changes and save.

$ `git commit --amend -m "an updated commit message"`

$ `git push -f origin my_branch `

## Check if branch is up-to-date

`git remote show origin`

## Squash commits

Add your changes, commit and push to remote.
Now assume you have 4 commits in your git log.

video: https://www.youtube.com/watch?v=gXCkYkLQ3To

To squash 4 commits (say you have only 4 commits in your branch) to one

$ `git rebase  -i HEAD~4`

In appearing window **keep very first commit as pick** (the very first commit you made) and **change later commits from pick to s**

pick my first commit (earliest commit I made to repo - moved secret_key_base to defaults)
s second commit i want to squash
s third commit i want to squash

Save (wq!)

![out](img/out5.png)

Now rebasing starts and a edit commit message window shows up.
When prompted for commit message delete unwanted messages and add commit message you need to appear in output squashed single commit
 
Save Wq!

![out](img/out6.png)


(if upstream not set : `git branch  -u origin/features/GEN-29732`)

`git push -f`


### My Example

I have a feature branch with following 5 commits:

![out](./img/out7.png)

I would like to rebase all commits proceeding the initial commit. so i checkout my feature bracnch and enter:

**git rebase -i HEAD~5**

I would now get a edit window that looks like this:

![out](img/out8.png)

OPTIONS:

```sh
p, `pick` = use commit
r, reword = use commit, but edit the commit message
e, edit = use commit, but stop for amending
s, `squash` = use commit, but meld into previous commit
f, fixup = like “squash”, but discard this commit’s log message
x, exec = run command (the rest of the line) using shell
d, drop = remove commit
```
 
 Now pick initial commit and squash later commits:
![out](img/out9.png)

Save : wq!


Now you will get commit message edit window like this:
![out](img/out10.png)

Edit like so you have only one commit message (I just kept initial message):
![out](img/out11.png)

save: wq!


Now force push

**git push -f** 

Now you should see one commit only:

![out](img/out12.png)

## Move a tracked file to untracked file:

`git rm --cached common/src/main/resources/config/application-dockerqa.yml`

## Delete a file 

`git rm -f common/src/main/resources/config/application-dockerqa.yml`

## Stage deleted file
add the deleted files to the staging area:

`git add -u`

then commit them;

`git commit -m "Deleted files manually"`

Please note: It adds the modified tracked files to the staging area as well.

## Delete branch

Delete local branch : `$ git branch -d feature`

Delete remote branch: `git push origin --delete feature`


## RESET to remote branch:
`git fetch`

`git reset --hard origin/branchname`                                                                   

## Git stash

$ git stash

$ git stash list

$ git stash apply

$ git stash pop
    
## References

- https://github.com/k88hudson/git-flight-rules

- Video:https://www.youtube.com/watch?v=f1wnYdLEpgI

- https://clubmate.fi/git-rebasing-workflow-and-resolving-merge-conflicts/


#  Error in push to remote

```sh
(base)  rdissanayakam@RBH12855  ~/home/bitbucket/fhir   master  git push origin HEAD
Warning: Permanently added the RSA host key for IP address '18.205.93.1' to the list of known hosts.
Enumerating objects: 186, done.
Counting objects: 100% (186/186), done.
Delta compression using up to 12 threads
Compressing objects: 100% (160/160), done.

packet_write_wait: Connection to 18.205.93.1 port 22: Broken pipe
fatal: the remote end hung up unexpectedly
fatal: the remote end hung up unexpectedly
```

To fix: 

`vi ~/.ssh/config`

```sh
Host *
 StrictHostKeyChecking no
 ServerAliveInterval 300 #add this
 ServerAliveCountMax 5 #add this (this fixed it for me)
 IPQoS=throughput #add this (others suggest this, had it already)

Host playground.ras-instance
 HostName 3.219.101.171
 User ec2-user
 IdentityFile /Users/rdissanayakam/vp/aws_access_keys/logstash_keypair.pem
```
