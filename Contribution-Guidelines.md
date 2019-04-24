# Contributing

Thank you for considering contributing to SAP Fiori Fundamentals. It's people like you that make this such a great tool.

## Did you find a bug?

If you've noticed a bug or have a question, [search the issue tracker](https://github.com/SAP/fundamental/issues) to see if
someone else in the community has already created a ticket. If not, go ahead and
[open a new issue](https://github.com/SAP/fundamental/issues/new/choose)! Be sure to include a **title and clear
  description**, as much relevant information as possible, and a **code sample**
  or an **executable test case** demonstrating the expected behavior that is not
  occurring. See [Reporting an Issue](https://github.com/SAP/fundamental/wiki/Reporting-an-Issue).


## Fork & create a branch

If this is something you think you can fix, then fork Fundamentals and
create a branch with a descriptive name.

A good branch name would be (where issue #325 is the ticket you're working on):

```sh
git checkout -b feature/325-japanese-translation
```

## Implement your fix or feature

At this point, you're ready to make your changes! Feel free to ask for help, everyone is a beginner at first :smile_cat:
* Develop component template and SASS as a standalone component. For new components, see [Creating a New Component](https://github.com/SAP/fundamental/wiki/Creating-a-New-Component)
* Follow [development guidelines](https://github.com/SAP/fundamental/wiki/Development-Guidelines) around BEM structure and SASS
* Test in multiple browsers with no CSS dependencies and with common libs like Bootstrap


### Run the test framework/playground
Any markup or CSS changes should begin the test framework. The component test framework loads only `core.scss` and individual component `.scss` files. **The HTML created here will be used on the documentation site.**

- Follow [Download and Installation instructions](https://github.com/SAP/fundamental#download-and-installation) in the `README`
- Run `npm run playground:start`
- Go to [localhost:3030](http://localhost:3030)

> Read more about the `test` framework and [Visual Testing](https://github.com/SAP/fundamental/wiki/Visual-Testing)

### Run the documentation site
If your update requires changes to the documentation. The docs CSS is compiled from the source SASS.

- Run `npm start`
- Go to [localhost:4000](http://localhost:4000)


## Make a Pull Request

Go to GitHub and [make a Pull Request](https://github.com/SAP/fundamental/pulls) :D

In the subject of the pull request, use `feat:` to denote an enhancement, `fix:` to denote a bug fix, `chore:` for small configuration updates or `docs:` for documentation updates and briefly describe the bug fix or enhancement you are contributing.

Assign the Review as `SAP/fiori-fundamentals`.

## Merging a PR (maintainers only)

A PR can only be merged into master by a maintainer if has passed all required status checks.


## Helpful Resources

* [Make a new issue](https://github.com/SAP/fundamental/issues/new)
* [Search the issue tracker](https://github.com/SAP/fundamental/issues?utf8=✓&q=is%3Aissue)
* [How to Fork Fundamentals](https://help.github.com/articles/fork-a-repo)
* [Make a pull request](https://help.github.com/articles/creating-a-pull-request)
* [git rebasing](http://git-scm.com/book/en/Git-Branching-Rebasing)
* [interactive rebase](https://help.github.com/articles/interactive-rebase)
