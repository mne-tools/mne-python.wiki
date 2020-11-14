1. Squash and merge the PR on GitHub
2. Update local `master`: `git fetch upstream` followed by `git rebase upstream/master`
3. Locally check out `maint/0.21` up to date and tracking upstream branch: `git checkout -t upstream/maint/0.21`
4. Cherry pick the squashed commit; if it is the latest commit on `master` this would be `git cherry-pick master`
5. `git mergetool` to deal with the deleted file and any conflicts (usually just means hit "d" to delete `latest.inc` that doesn't exist on `maint/0.21`)
6. Manually copy-paste the change log line to `0.21.inc`
7. `git add doc/changes/0.21.inc`
8. `git cherry pick --continue`
9. Accept the log message
10. `git push`
11. Done &ndash the message box on GitHub regarding changes to the `maint/0.21` branch will disappear after a while