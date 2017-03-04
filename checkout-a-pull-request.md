Source
http://stackoverflow.com/questions/6743514/how-can-i-fetch-an-unmerged-pull-request-for-a-branch-i-dont-own


`git fetch https://github.com/cs383team2/cs383stack.git regs/pull/<pull req #>/head`

`git checkout -b new-branch FETCH_HEAD`

This checks out a new branch as the pull request.
Worked for pull request no#5