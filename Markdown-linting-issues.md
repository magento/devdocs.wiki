We are using [markdownlint](https://github.com/markdownlint/markdownlint) to improve the quality of devdocs. When we run tests to validate pull requests, validation fails if the markdown does not comply with the rules that we have configured in [`_checks/styles/style-rules-prod`](https://github.com/magento/devdocs/blob/master/_checks/styles/style-rules-prod).

## Rules

Our goal is to implement all rules by the end of 2019.

Rules must be implemented in numerical order:

> We have implemented a few rules out of order (MD040) and discovered that the tests do not catch all errors when there are multiple unresolved errors that surround it.

The following issues in the `magento/devdocs` repo track rules that require manual error resolution before we can enable the rules in production:

> Do NOT start working on issues that do not have the `groomed` label. Issues that do not have the `groomed` label are not ready for development.

- ~[5240](https://github.com/magento/devdocs/issues/5240): MD001~
- ~[5241](https://github.com/magento/devdocs/issues/5241): MD004~
- ~[5242](https://github.com/magento/devdocs/issues/5242): MD005~
- ~[5243](https://github.com/magento/devdocs/issues/5243): MD006~
- ~[5244](https://github.com/magento/devdocs/issues/5244): MD007~
- ~[5245](https://github.com/magento/devdocs/issues/5245): MD010~
- ~[5246](https://github.com/magento/devdocs/issues/5246): MD018~
- ~[5247](https://github.com/magento/devdocs/issues/5247): MD023~
- ~[5248](https://github.com/magento/devdocs/issues/5248): MD029~
- ~[5249](https://github.com/magento/devdocs/issues/5249): MD030~
- [5250](https://github.com/magento/devdocs/issues/5250): MD032
- [5251](https://github.com/magento/devdocs/issues/5251): MD036
- ~[5252](https://github.com/magento/devdocs/issues/5252): MD040~
- [5253](https://github.com/magento/devdocs/issues/5253): MD046

## Guidelines

Follow these guidelines when working on an issue:

- Review [groomed markdown linting issues](https://github.com/magento/devdocs/projects/15?card_filter_query=markdown+linting+label%3A%22groomed%22). 
- Add a comment to the issue asking us to assign it to you. Multiple contributors may be assigned to the same issue.
- Check out the designated integration branch (included in issue description), enable the rule in [`_checks/styles/style-rules-prod`](https://github.com/magento/devdocs/blob/master/_checks/styles/style-rules-prod), and run tests locally (`rake test:md`) to see what errors still need to be resolved.
- Add a comment to the issue stating which directories you are currently working on (based on errors reported in a local test). Limit your claims to one directory at a time. It is ok to claim both 2.2 and 2.3 versions of a directory at the same time.
- Create your working branch from the designated integration branch.
- Limit PRs to approximately 15 files at a time. This makes it easier to review and approve.
- Resolve all errors in the directories that you have claimed, even if it takes multiple PRs to do so.
- Limit the scope of your changes to errors related to a single rule. Sometimes, it might make sense to fix other errors related to other rules, but the issue description will specify these scenarios.
- When creating PRs, use the designated integration branch as the base branch.