Please connect to GitHub via SSH and not HTTPS, check out the instructions [here](https://help.github.com/articles/connecting-to-github-with-ssh/).

# Forking and Pull Requests

1. Fork the [if me](https://github.com/julianguyen/ifme) repo (if you haven't already done so).
2. [Clone](https://help.github.com/articles/cloning-a-repository/) it to your computer.
3. When you're ready to work on an issue, be sure you're on the main branch. From there, [create a separate branch](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) (e.g. issue_32).
4. Make your changes. If you're unsure of some details while you're making edits, you can discuss them on the ticket or in Slack.
5. Commit your changes.
6. Push the working branch (e.g. issue_32) to your remote fork.
7. Make the pull request (on the [upstream main branch](https://github.com/ifmeorg/ifme/tree/main))
  - Do not merge it with the main branch on your fork. That would result in multiple, or unrelated patches being included in a single PR.
8. If any further changes need to be made, comments will be made on the pull request.

It's possible to work on two or more different patches (and therefore multiple branches) at one time, but it's recommended that beginners only work on one patch at a time.

# Syncing

Periodically, you'll need to sync your repo with mine (the upstream). GitHub has instructions for doing this.

1. [Configuring a remote for a fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
  - For step 3 on that page, use https://github.com/ifmeorg/ifme.git for the URL.
2. [Syncing a Fork](https://help.github.com/articles/syncing-a-fork/)
  - On that page, it shows how to merge the main branch (steps 4 & 5).
3. When your patch is completed, do not merge your patch into the main branch of your locally cloned fork. Your patch will be merged when you sync with the remote fork.

# Checking Out Someone Else's Fork

This is useful if you're doing a [code review](https://github.com/ifmeorg/ifme/wiki/Code-Review-Practices) and you want to demo someone's changes in your dev environment.

1. Add someone's remote fork: `git remote add [username] https://github.com/[username]/ifme.git`
2. Fetch their fork: `git fetch [username]`
3. Checkout a specific branch: `git checkout --track [username]/[branch name]`
