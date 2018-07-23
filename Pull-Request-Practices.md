If you've been added as a collaborator to the repository, please do not push unless the commit you are making is _trivial_ i.e. doesn't require a code review. If you're unsure about this, please ask! 

* Keep pull requests as small as possible. A pull request should cover one feature or bug fix or type of refactoring. If you find yourself committing more than 500 lines of code, that's a tell-tale sign that you need to split up your branches and pull requests.
* Please run static code analysis tools locally before you make a pull request, don't rely on Codeclimate to do that for you.
  - [Frontend Practices for Code Quality](https://github.com/ifmeorg/ifme/wiki/Frontend-Practices#code-quality)
  - [Backend Practices for Code Quality](https://github.com/ifmeorg/ifme/wiki/Backend-Practices#code-quality)
* Make sure you run the test suite locally before you make a pull request, don't rely on
CircleCI to do that for you.
  - [Automated Testing](https://github.com/ifmeorg/ifme/wiki/Automated-Testing)
* If your PR is proposing adoption of a new gem, framework, library, or npm package. Please call that out in the PR description and justify your reasons why.
* Make sure commit messages are clear and concise are tagged with the issue
number e.g. "[#99] Fixes some sample issue".
* The following [pull request template](https://raw.githubusercontent.com/ifmeorg/ifme/master/.github/PULL_REQUEST_TEMPLATE.md) will appear when you create your PR. Please follow the instructions there!
* Make sure your branch is rebased off the latest version of master.
* As a pull request (PR) reviewer, if you think the PR is good to go
(including passing tests) make sure to comment with LGTM (looks good to me).
* You can either merge it yourself or tell the PR creator to do it themselves once approved.

**Everyone is encouraged to participate in code reviews, so please do so! Check out our [Code Review Practices](https://github.com/ifmeorg/ifme/wiki/Code-Review-Practices)!**