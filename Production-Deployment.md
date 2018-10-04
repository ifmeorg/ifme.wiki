Once you merge to master, your changes are **not** automatically deployed to production. Master is only deployed to production when a [git tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) is created. We follow [Semver](https://semver.org/) conventions for versioning. We rely on tags to create release notes.

We recommend creating a tag this way via the terminal from master:
```
git tag -a v[X.X.X] -m [Message here]
git push origin master --tags
```

You can also use [GitHub Releases](https://github.com/ifmeorg/ifme/releases).

Once created/pushed, the tag should create a new build called `build-test-deploy`. You can see its progress in our [CircleCI dashboard](https://circleci.com/gh/ifmeorg/workflows/ifme). After that, go into Releases and add official release notes.

## When to deploy?

- Major feature releases
- Major package updates
- Major copy changes
- Major code refactors (functionality is changed)
- Performance improvements
- UI improvements (includes accessibility enhancements)
- Bug fixes
- Database changes and migrations

## When to hold off deploying?

- Minor package updates
- Minor copy changes
- Minor code refactors (functionality is not changed)
- Adding/removing code comments
- React components/widgets that are not used in Rails
- Updates to documentation e.g. README.md