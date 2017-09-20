## Table of contents

<!-- toc -->

- [1. Tasks](#1-tasks)
- [2. Resources](#2-resources)

<!-- tocstop -->

<!-- tocend -->

## Pre-release checklist for `generator-community`
> Before you release `generator-community`, ensure the following conditions are
> met.


### 1. Tasks
> :memo: Source:  [npm-module-checklist](https://github.com/bahmutov/npm-module-checklist)

- [ ] 1. Watch the [egghead.io][egghead] series [How to Write an Open Source JavaScript Library][egghead series];
it is extremely useful for any NPM project (OSS or closed-sourced).

- [ ] 2. All specs (unit tests) pass within the currently accepted coverage thresholds.

- [ ] 3. ESLint passes.

- [ ] 4. Code quality gates pass

- [ ] 5. `npm run release -- --dry-run` produces the complete list of `BREAKING CHANGES`, `features`, or `fixes` to be released.

- [ ] 6. Logging library to show more information during debugging or verbose mode.
[debug][debug], [logdown][logdown]

- [ ] 7. CI buids pass for all target hosts.

- [ ] 8. Neither NSP or ESLint report potential vulnerabilities [snyk][snyk], [NodeSecurity][NodeSecurity]

- [ ] 9. Check module published size and white list only necessary files, tree-shaking, deduping, and pruning where possible [tutorial][module size]

- [ ] 10. Lock the exact versions of the top level dependencies.
Use [save-exact][save-exact] NPM setting and [exact-semver][exact-semver] to enforce it.

- [ ] 11. Greenkeeper is set up for automatic pull requests when newer versions of dependencies appear [greenkeeper.io][greenkeeper]

- [ ] 12. If writing a CLI tool, add a way to check if it is out of date and should be upgraded;
[update-notifier][update-notifier]

- [ ] 13. Validate `package.json` values using [grunt-nice-package][grunt-nice-package]
or [fixpack][fixpack]

- [ ] 14. Installation commands and documentation are available and ready.

- [ ] 15. Documentation have been updated. [xplain][xplain] is my own tool for JS to HTML/Markdown
generation

- [ ] 16. Place most of the public API documentation in README file for simple retrieval.
This allows other developers to find relevant sections right from the command line [manpm][manpm]
or by looking up `npm home package-name`

- [ ] 17. Use a library to output the correct plural forms of words in the user messages [pluralize][pluralize]

## 2. Release

Follow [`standard-version's` instructions for releasing to npm][standard-version-url].

## 3. Resources

 * [Publishing NPM  Packages](https://docs.npmjs.com/getting-started/publishing-npm-packages)
 * [Npm Production Checklist](http://jbavari.github.io/blog/2015/10/17/npm-production-checklist/)
 * [Node.js Production Checklist](https://blog.risingstack.com/node-js-production-checklist/)
 * [`npm-module-checklist`](https://github.com/bahmutov/npm-module-checklist): Steps to check when starting, working and publishing a module to NPM


---

2017 © Greg Swindle

[BitHound]: https://www.bithound.io/
[Codacy]: https://codacy.com/
[CodeClimate]: https://codeclimate.com/
[NodeSecurity]: https://nodesecurity.io/
[atom]: https://github.com/atom/atom/blob/master/CONTRIBUTING.md
[badges]: http://glebbahmutov.com/blog/tightening-node-project/
[broken semver]: https://www.youtube.com/watch?v=tc2UgG5L7WM
[circle]: https://circleci.com/
[commitizen]: https://www.npmjs.com/package/commitizen
[contributing]: https://github.com/blog/1184-contributing-guidelines
[david-dm]: https://david-dm.org/
[debug]: https://github.com/visionmedia/debug
[egghead series]: https://egghead.io/series/how-to-write-an-open-source-javascript-library
[egghead]: https://egghead.io
[eslint]: http://eslint.org/
[exact-semver]: https://github.com/bahmutov/exact-semver
[fixpack]: https://github.com/henrikjoreteg/fixpack
[ghooks]: https://www.npmjs.com/package/ghooks
[git-issues]: https://www.npmjs.com/package/git-issues
[greenkeeper]: http://greenkeeper.io/
[grunt-nice-package]: https://github.com/bahmutov/grunt-nice-package
[gulp-lint-everything]: https://github.com/bahmutov/gulp-lint-everything
[jscs]: http://jscs.info/
[jshint]: http://jshint.com/docs/
[lodash]: https://github.com/lodash/lodash/blob/master/CONTRIBUTING.md
[logdown]: https://github.com/caiogondim/logdown
[manpm]: https://github.com/bahmutov/manpm
[module size]: http://glebbahmutov.com/blog/smaller-published-NPM-modules/
[next-update install]: https://github.com/bahmutov/next-update#install
[nodeico]: https://nodei.co/
[pick testing framework]: http://glebbahmutov.com/blog/picking-javascript-testing-framework/
[pluralize]: https://github.com/blakeembrey/pluralize
[pre-git]: https://github.com/bahmutov/pre-git
[save-exact]: https://docs.npmjs.com/misc/config#save-exact
[semantic-release]: https://github.com/semantic-release/semantic-release
[semver important]: https://medium.com/javascript-scene/software-versions-are-broken-3d2dc0da0783#.h96ppopx3
[semver]: http://semver.org/
[snyk]: https://www.npmjs.com/package/snyk
[standard-version-url]: https://github.com/conventional-changelog/standard-version/blob/master/README.md
[travis]: https://travis-ci.org/
[update-notifier]: https://github.com/yeoman/update-notifier
[validate-commit-msg]: https://www.npmjs.com/package/validate-commit-msg
[xplain]: https://github.com/bahmutov/xplain
