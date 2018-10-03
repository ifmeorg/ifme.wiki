Once you merge to master, your changes are not automatically deployed to production. This used to be the case but we changed this because it was costly and inefficient. Using tags also helps us maintain release notes!

Master is only deployed to production when a [git tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) is created.

We recommend creating a tag this way:
```
git tag -a v[X.X.X] -m [Message here]
```

We follow [Semver](https://semver.org/) conventions for verisoning.