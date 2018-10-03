Once you merge to master, your changes are not automatically deployed to production. This used to be the case but we changed this because it was costly and inefficient. Using tags also helps us maintain release notes!

Master is only deployed to production when a [git tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) is created. We follow [Semver](https://semver.org/) conventions for verisoning.

We recommend creating a tag this way via the terminal from master:
```
git tag -a v[X.X.X] -m [Message here]
git push origin master --tags
```

You can also use [GitHub Releases](https://github.com/ifmeorg/ifme/releases).

Once created/pushed, the tag should create a new build called `build-test-deploy`. You can see it's progress [here](https://circleci.com/gh/ifmeorg/workflows/ifme).