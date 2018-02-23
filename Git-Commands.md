git clone https://github.com/<github-user>/<repo>.git
(then don’t forget to navigate INTO the git folder itself using cd <repo>)

Branch/Repo Info
git branch	Shows local branches
git branch -r	Shows remote branches
git branch -a   	Shows both local and remote branches
git remote -v	Shows where your fetch/push go (origin)
git log -v	Commit log for local repo (q to quit out of the log)
Updating branches
git fetch 	Gets the remote branch’s new content from origin that the local doesn’t have currently
git fetch -p	Gets new info, but prunes out branches that no longer exist
git merge	Merges that new info into the local repo
git pull
git pull --all	Like “git fetch” + “git merge” together; pulls new content from the origin branch and merges it into your local (--for all remote branches)
git commit	Saves your local edits as an official “commit”
git push	The opposite of pull, this goes back to the origin with your local commits
Switch branches
git checkout <branch>	Make a local branch to track a remote branch
Deleting branches or work
git branch –d <branch>	Delete a local branch
git push origin --delete <branch>	Delete a remote branch
git stash	Deletes edits that haven’t been committed yet
git revert <sha>	Delete specific commits by its <sha> 
Grabbing other people’s work
git fetch https://github.com/their-git-name/repo.git their-branch-name:your-branch-name

Bringing someone else’s remote branch over to your local repo as new branch.  For example:
git fetch https://github.com/kdisimone/loop.git alpha:my-alpha
git push --set-upstream origin my-alpha

to push that new local branch back up into your origin
