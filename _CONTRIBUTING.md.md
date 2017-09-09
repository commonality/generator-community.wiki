[![product-name-logo][product-logo-image]][product-repo-readme-url]

## Contributing to <%= productName %>

## Git
![Git](./img-git-logo.png)

### Some Git rules
### Git workflow
### Writing good commit messages

## GitHub

### Rules


### Settings


## Documentation
![Markdown documentation][markdown-image]

## Environments

### Consistent dev environments

### Consistent dependencies


## Dependency management
![NPM Packages][modules-image]

### Rules

* Keep track of your currently available packages: e.g., `npm ls --depth=0`. [read more...](https://docs.npmjs.com/cli/ls)
* See if any of your packages have become unused or irrelevant: `depcheck`. [read more...](https://www.npmjs.com/package/depcheck)

    _Why:_
    > You may include an unused library in your code and increase the production bundle size. Find unused dependencies and get rid of them.

* Before using a dependency, check its download statistics to see if it is heavily used by the community: `npm-stat`. [read more...](https://npm-stat.com/)

    _Why:_
    > More usage mostly means more contributors, which usually means better maintenance, and all of these result in quickly discovered bugs and quickly developed fixes.

* Before using a dependency, check to see if it has a good, mature version release frequency with a large number of maintainers: e.g., `npm view async`. [read more...](https://docs.npmjs.com/cli/view)

    _Why:_
    > Having loads of contributors won't be as effective if maintainers don't merge fixes and patches quickly enough.

* If a less known dependency is needed, discuss it with the team before using it.
* Always make sure your app works with the latest version of its dependencies without breaking: `npm outdated`. [read more...](https://docs.npmjs.com/cli/outdated)

    _Why:_
    > Dependency updates sometimes contain breaking changes. Always check their release notes when updates show up. Update your dependencies one by one, that makes troubleshooting easier if anything goes wrong. Use a cool tool such as [npm-check-updates](https://github.com/tjunnone/npm-check-updates).

* Check to see if the package has known security vulnerabilities with, e.g., [Snyk](https://snyk.io/test?utm_source=risingstack_blog).


### Tech stack
[![StackShare commonality/javascript][stack-share-commonality-javascript-badge-image]][stack-share-commonality-javascript-url] [![Dependency Status][david-dm-badge-image]][daviddm-url] [![devDependencies Status][david-dm-dev-badge-image]][daviddm-dev-url] [![Greenkeeper badge][greenkeeper-badge-image]][greenkeeper-url]

[News about `commonality/javascript's` tech-stack][stack-share-commonality-javascript-news-url]

`archetypes` requires the following [tech-stack][stack-share-news-feed-url] to either run, build, test, or deploy:

<!-- AUTO-GENERATED-CONTENT:START (DEPENDENCYTABLE:dev=true) -->
| **Dependency**                                                                                               | **Description**                                                                    | **Version**  | **Type**   |
| ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ------------ | ---------- |
| [lodash@^4.17.4](https://lodash.com/)                                                                        | Lodash modular utilities.                                                          | 4.17.4       | production |
| [standard-readme-spec@1.1.3](https://github.com/RichardLitt/standard-readme)                                 | Readme Standard Style                                                              | 1.1.3        | production |
| [babel-jest@21.0.0](https://github.com/facebook/jest#readme)                                                 | Jest plugin to use babel for transformation.                                       | 21.0.0       | dev        |
| [babel-preset-env@1.6.0](https://babeljs.io/)                                                                | A Babel preset for each environment.                                               | 1.6.0        | dev        |
| [babelify@7.3.0](https://github.com/babel/babelify)                                                          | Babel browserify transform                                                         | 7.3.0        | dev        |
| [commitplease@2.7.10](https://github.com/jzaefferer/commitplease#readme)                                     | Validates strings as commit messages                                               | 2.7.10       | dev        |
| [coveralls@^2.13.1](https://github.com/nickmerwin/node-coveralls#readme)                                     | takes json-cov output into stdin and POSTs to coveralls.io                         | 2.13.1       | dev        |
| [eslint@4.6.1](http://eslint.org)                                                                            | An AST-based pattern checker for JavaScript.                                       | 4.6.1        | dev        |
| [eslint-config-xo-space@0.16.0](https://github.com/sindresorhus/eslint-config-xo-space#readme)               | ESLint shareable config for XO with 2-space indent                                 | 0.16.0       | dev        |
| [eslint-plugin-import@2.7.0](https://github.com/benmosher/eslint-plugin-import)                              | Import with sanity.                                                                | 2.7.0        | dev        |
| [eslint-plugin-jest@21.0.0](https://github.com/facebook/jest#readme)                                         | Eslint rules for Jest                                                              | 21.0.0       | dev        |
| [eslint-plugin-jsdoc@3.1.2](https://github.com/gajus/eslint-plugin-jsdoc#readme)                             | JSDoc linting rules for ESLint.                                                    | 3.1.2        | dev        |
| [eslint-plugin-no-unsafe-innerhtml@1.0.16](https://github.com/mozfreddyb/eslint-plugin-no-unsafe-innerhtml/) | custom ESLint rule to disallows unsafe innerHTML, outerHTML and insertAdjacentHTML | 1.0.16       | dev        |
| [eslint-plugin-no-unsanitized@2.0.1](https://github.com/mozilla/eslint-plugin-no-unsanitized/)               | ESLint rule to disallow unsanitized code                                           | 2.0.1        | dev        |
| [eslint-plugin-node@5.1.1](https://github.com/mysticatea/eslint-plugin-node#readme)                          | Additional ESLint's rules for Node.js                                              | 5.1.1        | dev        |
| [eslint-plugin-promise@3.5.0](https://github.com/xjamundx/eslint-plugin-promise#readme)                      | Enforce best practices for JavaScript promises                                     | 3.5.0        | dev        |
| [eslint-plugin-scanjs-rules@0.2.1](https://github.com/mozfreddyb/eslint-plugin-scanjs-rules/)                | ESLint plugin that contains ScanJS rules                                           | 0.2.1        | dev        |
| [eslint-plugin-security@1.4.0](https://github.com/nodesecurity/eslint-plugin-security#readme)                | Security rules for eslint                                                          | 1.4.0        | dev        |
| [eslint-plugin-standard@3.0.1](https://github.com/xjamundx/eslint-plugin-standard#readme)                    | ESlint Plugin for the Standard Linter                                              | 3.0.1        | dev        |
| [eslint-plugin-xss@0.1.8](https://npmjs.org/package/eslint-plugin-xss)                                       | Validates XSS related issues of mixing HTML and non-HTML content in variables.     | 0.1.8        | dev        |
| [jest@21.0.1](http://facebook.github.io/jest/)                                                               | Delightful JavaScript Testing.                                                     | 21.0.1       | dev        |
| [jest-cli@21.0.1](http://facebook.github.io/jest/)                                                           | Delightful JavaScript Testing.                                                     | 21.0.1       | dev        |
| [markdown-magic@0.1.18](https://npmjs.org/package/markdown-magic)                                            | Automatically update markdown files with content from external sources             | 0.1.18       | dev        |
| [markdown-magic-dependency-table@1.2.2](https://github.com/camacho/markdown-magic-dependency-table#readme)   | Generate table of information about dependencies automatically in markdown         | 1.2.2        | dev        |
| [markdown-magic-package-scripts@1.2.0](https://github.com/camacho/markdown-magic-package-scripts#readme)     | Print list of scripts in package.json with descriptions                            | 1.2.0        | dev        |
| [markdown-magic-subpackage-list@1.1.1](https://github.com/camacho/markdown-magic-subpackage-list#readme)     | Print a list of subpackages for markdown file                                      | 1.1.1        | dev        |
| [nsp@2.7.0](https://github.com/nodesecurity/nsp#readme)                                                      | The Node Security (nodesecurity.io) command line interface                         | 2.7.0        | dev        |
| [snyk@1.40.2](https://github.com/snyk/snyk#readme)                                                           | snyk library and cli utility                                                       | 1.40.2       | dev        |
| [sonar-scanner@3.0.3](https://github.com/bcaudan/node-sonar-scanner)                                         | Wrap sonar-scanner as a node module                                                | 3.0.3        | dev        |
| [standard-version@4.2.0](https://github.com/conventional-changelog/standard-version#readme)                  | replacement for `npm version` with automatic CHANGELOG generation                  | 4.2.0        | dev        |
| [swagger-cli@1.0.0-beta.2](https://github.com/BigstickCarpet/swagger-cli)                                    | Swagger 2.0 command-line tool                                                      | 1.0.0-beta.2 | dev        |
<!-- AUTO-GENERATED-CONTENT:END -->

### `npm-scripts`

Software modules often have funky, irrelative names, which is why we __prefix *custom* tasks__ by their responsibility and purpose.

| Prefix      | Definition                                                                            |
| ----------- | ------------------------------------------------------------------------------------- |
| `build*`    | Source code distribution tasks.                                                       |
| `docs*`     | API documentation and automation tasks.                                               |
| `lint*`     | Code style, standards, and vulnerabilty assessments (as well as fixes, if available). |
| `release`   | Bump the product's semver, update docs, commit, and publish to the `npm` registry.    |
| `security*` | Security vulnerabilty checks.                                                         |

The following CLI [`npm-scripts`][npm-scripts-docs-url] are available to you (assuming you're human, gentle reader) and CI-services.

<!-- AUTO-GENERATED-CONTENT:START (SCRIPTS) -->
| Script | Description |
|--------|-------------|
| `build:bundle:all` | `npm run build:bundle:money && npm run build:bundle:parties && npm run build:bundle:quantities` |
| `build:bundle:money` | `swagger bundle --dereference --outfile ./schemas/v1/money/money.bundle.json ./schemas/v1/money/money.spec.yaml` |
| `build:bundle:parties` | `swagger bundle --dereference --outfile ./schemas/v1/parties/parties.bundle.json ./schemas/v1/parties/parties.yaml` |
| `build:bundle:quantities` | `swagger bundle --dereference --outfile ./schemas/v1/quantities/quantities.bundle.json ./schemas/v1/quantities/quantities.yaml` |
| `docs` | `node generate-docs.js && npm run docs:toc` |
| `docs:toc` | `./node_modules/.bin/markdown-toc -i README.md` |
| `lint` | `npm run lint:js && npm run lint:swagger:all` |
| `lint:js` | `eslint . --fix ` |
| `lint:sonar` | `node_modules/sonar-scanner/bin/sonar-scanner` |
| `lint:swagger:all` | `npm run lint:swagger:parties` |
| `lint:swagger:money` | `swagger validate schemas/v1/money/money.spec.yaml --debug` |
| `lint:swagger:parties` | `swagger validate schemas/v1/parties/parties.yaml --debug` |
| `lint:swagger:quantities` | `swagger validate schemas/v1/quantities/quantities.yaml --debug` |
| `prepublishOnly` | `npm run docs` |
| `preversion` | `npm run docs` |
| `release` | `standard-version` |
| `security` | `npm run security:nsp:scan && npm run security:snyk:all` |
| `security:nsp` | `nsp` |
| `security:nsp:scan` | `nsp check` |
| `security:snyk` | `snyk` |
| `security:snyk:all` | `npm run security:snyk:auth && npm run security:snyk:monitor && npm run security:snyk:scan` |
| `security:snyk:auth` | `snyk auth $SNYK_TOKEN` |
| `security:snyk:monitor` | `snyk monitor --org=commonality` |
| `security:snyk:scan` | `snyk test` |
| `pretest` | `npm run lint` |
| `test` | `jest --config=jest.config.json` |
| `posttest` | `npm run security && npm run docs` |
<!-- AUTO-GENERATED-CONTENT:START (SCRIPTS) -->
<!-- AUTO-GENERATED-CONTENT:END -->



## DevSecOps

`commonality/archetypes` triggers Travis CI builds to execute the `ESLint`, the `Jest` test runner, and `Node Security Platform (NSP)` analysis. Code coverage reports are then sent to Coveralls and SonarCloud.

### Builds

> ![Travis CI][icon-travis-image]
>
> `commonality/archetypes` uses [Travis CI][travis-url] for continuous integration.

For details, please review the [`.travis.yml` build file](./.travis.yml).

### Tests and quality gates

This repository enforces Swagger quality; Javascript quality; and Javascript unit tests and code coverage.

#### Swagger validation
> ![Swagger][icon-swagger-image]
>
> `commonality/archetypes` validates Swagger docs with [`swagger-cli`][swagger-cli-url].

[`swagger-cli`][swagger-cli-url] validation runs before every test execution:

```bash
# These two npm-scripts run lint automatically:
$ npm run pretest

$ npm test

# Only lint the Party OpenAPI specification:
$ npm run lint:swagger:party

# You can also validate your Swagger docs independently with:
$ npm run lint:swagger:all

```

[`swagger-api/validator-badge`](https://github.com/swagger-api/validator-badge)s display whether there are syntactic issues with you Swagger/OpenAPI 2.0 document.

#### Linting
> ![ESLint][icon-eslint-image]
>
>  `commonality/archetypes` lints with `ESLint` and displays real-time results with README badges.

```bash
# Code quality analysis runs before every test execution:
$ npm test

# Only validate JavaScript and OpenAPI specs
$ npm run lint

# Only run ESLint:
$ npm run lint:js
```

#### Spec (unit test) execution and code coverage
> ![Jest][icon-jest-image]
>
> `commonality/archetypes` uses `jest` for BDD spec execution and code coverage analysis. The results are displayed real-time with README badges.

Generate detailed code coverage reports at `coverage/lcov-report/index.html` and `lcov.info` and `clover.xml` files  (which you can send to CI test coverage services like  Coveralls and  [OneSonarQube][one-sonar-url] or [SonarCloud][sonarcloud-url]):

```bash
$ npm test
```

### Pre-release checklist

> Source:  [npm-module-checklist](https://github.com/bahmutov/npm-module-checklist)

- [ ] 1. watch the [egghead.io][egghead] series [How to Write an Open Source JavaScript Library][egghead series];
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
- [ ] 18. Provide REPL/RunKit links if your Usage examples can be executed; otherwise, link to a Gist.

### Deploy/Publish
> __[![Conventional Commits][conventional-commits-badge-image]][conventional-commits-url] with [Angular commit conventions][angularjs-commit-message-guidelines-url]__
>
> Contributors must follow the [Angular commit conventions][angularjs-commit-message-guidelines-url] in order to support automated `CHANGELOG`, `package.json`, Git release `tags`, and semantic version updates.

#### 14.3.4.1. Prerequisites

Once a PR has been approved (and passes all checks), topic branches are are merged into `master` on GitHub.

1. On the GitHub PR page, select _Squash and Merge_.
2. Add a `<title>`, `<body>`, and `<footer>` that comply with the [Conventional Commits Specfication][conventional-commits-url].

#### 14.3.4.2. Publish on `npm`

When you're ready to release (i.e., publish to `npm` or a local Node package registry), open a Terminal and follow these steps:

1. Checkout and pull the latest from `master`:
```shell
$ git checkout master; git pull origin master
```
2. Create and document a new semantic version:
```shell
# The npm-script "release" executes standard-version
$ npm release
```
`npm release` executes an npm-script that will:
  1. Bump the version in `package.json`
  2. Update `CHANGELOG.md` (with [`conventional-changelog`][conventional-changelog-url])
  3. Commit `package.json` and `CHANGELOG.md`
  4. Tag a new release

3. Push all changes, the new version `tag` to `master`, and publish on `npm`:
```shell
$ git push --follow-tags origin master; npm publish
```
> ![Read more...][icon-user-manual-image] For `standard-version` configuration details, [read "Cut a Release" on the `conventional-changelog/standard-version's README` page][standard-version-cut-a-release-url].




## Structure and Naming

## Code style

### Some code style guidelines
[![Code Style Guide for JavaScript][standardjs-badge-image]][standardjs-url]

### Enforcing code style standards

## Logging


## __APIs__

![APIs][icon-rest-api-image]

* ### __API design__

  _Why:_
  > ⌦ Because we try to enforce development of sanely constructed RESTful interfaces, which team members and clients can consume simply and consistently.

  _Why:_
  > ⌦ Lack of consistency and simplicity can massively increase integration and maintenance costs. Which is why `API design` is included in this document.


  * We mostly follow resource-oriented design. It has three main factors: resources, collection, and URLs.
      * A resource has data, gets nested, and there are methods that operate against it.
      * A group of resources is called a collection.
      * URL identifies the online location of resource or collection.

      _Why:_
      > ⌦ This is a very well-known design to developers (your main API consumers). Apart from readability and ease of use, it allows us to write generic libraries and connectors without even knowing what the API is about.

  * Use kebab-case for URLs.
  * Use camelCase for parameters in the query string or resource fields.
  * Use plural kebab-case for resource names in URLs.

  * Always use a plural nouns for naming a url pointing to a collection: `/users`.

      _Why:_
      > ⌦ Basically, it reads better and keeps URLs consistent. [read more...](https://apigee.com/about/blog/technology/restful-api-design-plural-nouns-and-concrete-names)

  * In the source code convert plurals to variables and properties with a List suffix.

      _Why_:
      > ⌦ Plural is nice in the URL but in the source code, it’s just too subtle and error-prone.

  * Always use a singular concept that starts with a collection and ends to an identifier:

      ```
      /students/245743
      /airports/kjfk
      ```
  * Avoid URLs like this:
      ```
      GET /blogs/:blogId/posts/:postId/summary
      ```

      _Why:_
      > ⌦ This is not pointing to a resource but to a property instead. You can pass the property as a parameter to trim your response.

  * Keep verbs out of your resource URLs.

      _Why:_
      > ⌦ Because if you use a verb for each resource operation you soon will have a huge list of URLs and no consistent pattern which makes it difficult for developers to learn. Plus we use verbs for something else.

  * Use verbs for non-resources. In this case, your API doesn't return any resources. Instead, you execute an operation and return the result. These **are not** CRUD (create, retrieve, update, and delete) operations:

      ```
      /translate?text=Hallo
      ```

      _Why:_
      > ⌦ Because for CRUD we use HTTP methods on `resource` or `collection` URLs. The verbs we were talking about are actually `Controllers`. You usually don't develop many of these. [read more...](https://byrondover.github.io/post/restful-api-guidelines/#controller)

  * The request body or response type is JSON then please follow `camelCase` for `JSON` property names to maintain the consistency.

      _Why:_
      > ⌦ This is a JavaScript project guideline, Where Programming language for generating JSON as well as Programming language for parsing JSON are assumed to be JavaScript.

  * Even though a resource is a singular concept that is similar to an object instance or database record, you should not use your `table_name` for a resource name and `column_name` resource property.

      _Why:_
      > ⌦ Because your intention is to expose Resources, not your database schema details.

  * Again, only use nouns in your URL when naming your resources and don’t try to explain their functionality.

      _Why:_
      > ⌦ Only use nouns in your resource URLs, avoid endpoints like `/addNewUser` or `/updateUser` .  Also avoid sending resource operations as a parameter.

  * Explain the CRUD functionalities using HTTP methods:

      _How:_
      > `GET`: Retrieve a representation of a resource.

      > `POST`: Create new resources and sub-resources.

      > `PUT`: Replace existing resources.

      > `PATCH`: Update existing resources. It only updates the fields that were supplied, leaving the others alone.

      > `DELETE`:	Delete existing resources.


  * For nested resources, use the relation between them in the URL. For instance, using `id` to relate an employee to a company.

      _Why:_
      > ⌦ This is a natural way to make resources explorable.

      _How:_

      > `GET      /schools/2/students	` , should get the list of all students from school 2.

      > `GET      /schools/2/students/31`	, should get the details of student 31, which belongs to school 2.

      > `DELETE   /schools/2/students/31`	, should delete student 31, which belongs to school 2.

      > `PUT      /schools/2/students/31`	, should update info of student 31, Use PUT on resource-URL only, not collection.

      > `POST     /schools` , should create a new school and return the details of the new school created. Use POST on collection-URLs.

  * Use a simple ordinal number for a version with a `v` prefix (v1, v2). Move it all the way to the left in the URL so that it has the highest scope:
      ```
      http://api.domain.com/v1/schools/3/students
      ```

      _Why:_
      > ⌦ When your APIs are public for other third parties, upgrading the APIs with some breaking change would also lead to breaking the existing products or services using your APIs. Using versions in your URL can prevent that from happening. [read more...](https://apigee.com/about/blog/technology/restful-api-design-tips-versioning)

  * Response messages must be self-descriptive. A good error message response might look something like this:
      ```json
      {
        "code"     : 404,
        "level"    : "ERROR",
        "logger"   : "[http-logger]",
        "message"  : "No resource found at URL /archetypes/v1/locales/iso-country-codes/BS",
        "timestamp": 1504878062000
      }
      ```
      or for validation errors:
      ```json
      {
        "code"     : 400,
        "logger"   : "[registration-form-logger]",
        "level"    : "ERROR",
        "timestamp": 1504878062000,
        "message"  :  "Validation Failed",
        "stack"    :[
          {
            "code"   : 1233,
            "field"  : "email",
            "message": "Invalid email"
          },
          {
            "code"   : 1234,
            "field"  : "password",
            "message": "No password provided"
          }
        ]
      }
      ```

      _Why:_
      > ⌦ Developers depend on well-designed errors at the critical times when they are troubleshooting and resolving issues after the applications they've built using your APIs are in the hands of their users.

      _Note: Keep security exception messages as generic as possible. For instance, Instead of saying ‘incorrect password’, you can reply back saying ‘invalid username or password’ so that we don’t unknowingly inform user that username was indeed correct and only the password was incorrect._

  * Use only these 8 status codes to send with you response to describe whether **everything worked**,
  The **client app did something wrong** or The **API did something wrong**.

      _Which ones:_
      > `200 OK` response represents success for `GET`, `PUT` or `POST` requests.

      > `201 Created` for when new instance is created. Creating a new instance, using `POST` method returns `201` status code.

      > `304 Not Modified` response is to minimize information transfer when the recipient already has cached representations.

      > `400 Bad Request` for when the request was not processed, as the server could not understand what the client is asking for.

      > `401 Unauthorized` for when the request lacks valid credentials and it should re-request with the required credentials.

      > `403 Forbidden` means the server understood the request but refuses to authorize it.

      > `404 Not Found` indicates that the requested resource was not found.

      > `500 Internal Server Error` indicates that the request is valid, but the server could not fulfill it due to some unexpected condition.

      _Why:_
      > ⌦ Most API providers use a small subset HTTP status codes. For example, the Google GData API uses only 10 status codes, Netflix uses 9, and Digg, only 8. Of course, these responses contain a body with additional information.There are over 70 HTTP status codes. However, most developers don't have all 70 memorized. So if you choose status codes that are not very common you will force application developers away from building their apps and over to wikipedia to figure out what you're trying to tell them. [read more...](https://apigee.com/about/blog/technology/restful-api-design-what-about-errors)


  * Provide total numbers of resources in your response.
  * Accept `limit` and `offset` parameters.

  * The amount of data the resource exposes should also be taken into account. The API consumer doesn't always need the full representation of a resource.Use a fields query parameter that takes a comma separated list of fields to include:
      ```
      GET /student?fields=id,name,age,class
      ```
  * Pagination, filtering, and sorting don’t need to be supported from start for all resources. Document those resources that offer filtering and sorting.

* ### 7.2 __API security__

  These are some basic security best practices:

  * Don't use basic authentication unless over a secure connection (HTTPS). Authentication tokens must not be transmitted in the URL: `GET /users/123?token=asdf....`

      _Why:_
      > ⌦ Because Token, or user ID and password are passed over the network as clear text (it is base64 encoded, but base64 is a reversible encoding), the basic authentication scheme is not secure. [read more...](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication)

  * Tokens must be transmitted using the Authorization header on every request: `Authorization: Bearer xxxxxx, Extra yyyyy`.

  * Authorization Code should be short-lived.

  * Reject any non-TLS requests by not responding to any HTTP request to avoid any insecure data exchange. Respond to HTTP requests by `403 Forbidden`.

  * Consider using Rate Limiting.

      _Why:_
      > ⌦ To protect your APIs from bot threats that call your API thousands of times per hour. You should consider implementing rate limit early on.

  * Setting HTTP headers appropriately can help to lock down and secure your web application. [read more...](https://github.com/helmetjs/helmet)

  * Your API should convert the received data to their canonical form or reject them. Return 400 Bad Request with details about any errors from bad or missing data.

  * All the data exchanged with the ReST API must be validated by the API.

  * Serialize your JSON.

      _Why:_
      > ⌦ A key concern with JSON encoders is preventing arbitrary JavaScript remote code execution within the browser... or, if you're using node.js, on the server. It's vital that you use a proper JSON serializer to encode user-supplied data properly to prevent the execution of user-supplied input on the browser.

  * Validate the content-type and mostly use `application/*json` (Content-Type header).

      _Why:_
      > ⌦ For instance, accepting the `application/x-www-form-urlencoded` mime type allows the attacker to create a form and trigger a simple POST request. The server should never assume the Content-Type. A lack of Content-Type header or an unexpected Content-Type header should result in the server rejecting the content with a `4XX` response.

* ### __API documentation__

  * Fill the `API Reference` section in [README.md template](./README.sample.md) for API.
  * Describe API authentication methods with a code sample.
  * Explaining The URL Structure (path only, no root URL) including The request type (Method).

  For each endpoint explain:
  * URL Params If URL Params exist, specify them in accordance with name mentioned in URL section:

      ```
      Required: id=[integer]
      Optional: photo_id=[alphanumeric]
      ```

  * If the request type is POST, provide working examples. URL Params rules apply here too. Separate the section into Optional and Required.

  * __Success Responses.__ What should be the status code and is there any return data? This is useful when people need to know what their callbacks should expect:

      ```
      Code: 200
      Content: { id : 12 }
      ```

  * __Error Responses.__ Most endpoints have many ways to fail. From unauthorized access to wrongful parameters etc. All of those should be listed here. It might seem repetitive, but it helps prevent assumptions from being made. For example:

    * __HTTP status code__
      ```
      404 Not Found
      ```

    * __Response body__
      ```json
      {
        "code"     : 404,
        "level"    : "ERROR",
        "logger"   : "[http-logger]",
        "message"  : "No resource found at URL /archetypes/v1/locales/iso-country-codes/BS",
        "timestamp": 1504878062000
      }
      ```

    * __Response headers__
      ```
      accept-ranges: bytes
      access-control-allow-headers: Authorization
      access-control-allow-methods: GET, HEAD, OPTIONS
      access-control-allow-origin: *
      cache-control: public, no-transform, must-revalidate
      connection: keep-alive
      content-encoding: gzip
      content-language: en-US
      content-length: 149
      content-type: application/json
      date: Fri, 08 Sep 2017 06:41:02 GMT
      last-modified: Tue, 1 Oct 2014 10:10:10 GMT
      server: nginx/1.12.1
      vary: Accept-Encoding
      ```

  * Use API design tools, There are lots of open source tools for good documentation such as [API Blueprint](https://apiblueprint.org/) and [Swagger](https://swagger.io/).

## __Licensing__

![Licensing][osi-logo-image]

  Make sure you use resources that you have the rights to use. If you use libraries, remember to look for MIT, Apache or BSD but if you modify them, then take a look into license details. Copyrighted images and videos may cause legal problems.




Graphic art by [icons8][icons8-license-url].

<!-- ⛔️ 📝 NOTE: PLEASE ALPHABETIZE LINK REFERENCES. 📝 ⛔️ -->

[coveralls-badge-image]: https://img.shields.io/coveralls/repos/commonality/archetypes/badge.svg?style=flat-square
[coveralls-url]: https://coveralls.io/r/commonality/archetypes
[david-dm-badge-image]: https://img.shields.io/david/dev/commonality/generator-community.svg?style=flat-square
[david-dm-dev-badge-image]: https://img.shields.io/david/commonality/generator-community.svg?style=flat-square
[daviddm-dev-url]: https://david-dm.org/commonality/generator-community?type=dev
[daviddm-url]: https://david-dm.org/commonality/generator-community
[greenkeeper-badge-image]: https://badges.greenkeeper.io/commonality/archetypes.svg?style=flat-square
[greenkeeper-url]: https://greenkeeper.io/
[markdown-image]: ./img-markdown.png
[modules-image]: ./icon-module.png
[npm-scripts-docs-url]: https://docs.npmjs.com/misc/scripts
[product-logo-image]: ./logo-commonalaxy.png
[product-repo-readme-url]: ./README.md
[stack-share-commonality-javascript-badge-image]: https://img.shields.io/badge/tech-stack-0690fa.svg?style=flat-square
[stack-share-commonality-javascript-news-url]: https://stackshare.io/news/filter/75847/1766/save
[stack-share-commonality-javascript-url]: https://stackshare.io/commonality/javascript
[standard-version-cut-a-release-url]: https://github.com/conventional-changelog/standard-version#cut-a-release
[standardjs-badge-image]: https://img.shields.io/badge/code_style-standard-brightgreen.svg?style=flat-square
[standardjs-url]: https://standardjs.com/
