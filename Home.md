[![Product logo][product-logo-image]][product-repo-readme-url]
> `generator-community` creates `README`, `CODE_OF_CONDUCT`, and `LICENSE` files based on guided questions and answers about your product. (It will so generate `CONTRIBUTING` documents, too.) This Wiki provides links to good examples of these files, and which `generator-community` has "mined" to help you create best-of-breed instructions for product consumption and collaboration.

## Table of contents

<!-- toc -->

- [1. Inner and open source **success factors**](#1-inner-and-open-source-**success-factors**)
  * [1.1. **Usage:** make it easy for someone to **consume** your product](#11-**usage**-make-it-easy-for-someone-to-**consume**-your-product)
  * [1.2. **Collaboration:** clearly explain how to **contribute**](#12-**collaboration**-clearly-explain-how-to-**contribute**)
  * [1.3. **Communication:** document your usage and contribution guidelines](#13-**communication**-document-your-usage-and-contribution-guidelines)
- [2. **Recommended community standards** for Git repositories](#2-**recommended-community-standards**-for-git-repositories)
  * [2.1. **`README`:** getting started for Consumers and Contributors](#21-**readme**-getting-started-for-consumers-and-contributors)
    + [2.1.1. Tools](#211-tools)
    + [2.1.2. Exemplary `READMEs`](#212-exemplary-readmes)
  * [2.2. **`CODE_OF_CONDUCT`:** create a positive social atmosphere for your community](#22-**code_of_conduct**-create-a-positive-social-atmosphere-for-your-community)
  * [2.3. **`CONTRIBUTING`:** collaboration guidelines](#23-**contributing**-collaboration-guidelines)
    + [2.3.1. Tools](#231-tools)
    + [2.3.2. Exemplary contributing guides](#232-exemplary-contributing-guides)
  * [2.4. **`LICENSE`:** define what people can and can’t do with with **open** source software](#24-**license**-define-what-people-can-and-cant-do-with-with-**open**-source-software)
  * [2.5. Other useful repository documents](#25-other-useful-repository-documents)
    + [2.5.1. Issue and Pull Request templates :octocat:](#251-issue-and-pull-request-templates-octocat)
    + [2.5.2. `CHANGELOGs`](#252-changelogs)
    + [2.5.3. Checklists](#253-checklists)
    + [2.5.4. Contributor license agreements](#254-contributor-license-agreements)
- [3. `generator-community's` product delivery roadmap](#3-generator-communitys-product-delivery-roadmap)
  * [3.1. **MVP1**: `README` sub-generator](#31-**mvp1**-readme-sub-generator)
  * [3.2. **MVP2**: Code Of Conduct sub-generator](#32-**mvp2**-code-of-conduct-sub-generator)
  * [3.3. **MVP3**: Contributing Guidelines sub-generator](#33-**mvp3**-contributing-guidelines-sub-generator)
  * [3.4. **MVP4**: License and CLA sub-generators](#34-**mvp4**-license-and-cla-sub-generators)
  * [3.5. **MVP5**: GitHub Issue and PR templates sub-generators](#35-**mvp5**-github-issue-and-pr-templates-sub-generators)

<!-- tocstop -->

<!-- tocend -->

## 1. Inner and open source **success factors**
> ![Quote][icon-quote-left] [GitHub’s 2017 Open Source Survey][offsite-building-community-url] showed incomplete or confusing documentation is the biggest problem for open source users. Good documentation invites people to interact with your project. Eventually, someone will open an issue or pull request. Use these interactions as opportunities to move them down the funnel.
>
> Building Welcoming Communities. (n.d.). Retrieved August 31, 2017, from https://opensource.guide/building-community/

### 1.1. **Usage:** make it easy for someone to **consume** your product

In order to _use_ your inner or open source product, people need to be able to _discover_ and _assess_ your product's value. Since search engines are optimized for natural human language, your product's repository should have an well-documented "home" page called the `README`.

### 1.2. **Collaboration:** clearly explain how to **contribute**

In order to _contribute_ to your inner or open source product, people need to understand

 * How you manage collaboration,
 * The standards you uphold,
 * The conduct you expect from participants, and
 * The legal protections that your open source product provides.

### 1.3. **Communication:** document your usage and contribution guidelines

In order to _build community_, people need to know how you manage usage and contributions. Community standards&mdash;in the form of four documents&mdash;have emerged to help you do just that.

## 2. **Recommended community standards** for Git repositories
> ![Add these docs][icon-markdown-add-image]
>
> Before you launch your own open source or inner source product, add these three markdown documents to your product repository and edit their contents to match your product delivery model: they're crucial for building and sustaining a community users, contributors, and product evangelists.

### 2.1. **`README`:** getting started for Consumers and Contributors
> ![Quote][icon-quote-left] The `README` is the instruction manual that welcomes new community members to the project. It explains why the project is useful and how to get started.
>
> Eghbal, et. al. (n.d.). How to Contribute to Open Source. Retrieved August 30, 2017, from https://opensource.guide/how-to-contribute/#anatomy-of-an-open-source-project

[![Boilerplate README raw markdown link][icon-markdown-image] `README` <small>(raw markdown)</small>][boilerplate-readme-url]<br>
[![Boilerplate "read me" page][icon-webpage-image] `README` <small>(browser-friendly)</small>](README)

#### 2.1.1. Tools

1. [:computer:  `generator-standard-readme`][cli-readme-standard-readme-url]
1. [:computer:  `generator-readme`][cli-readme-generator-readme-url]
1. [:computer:  `generator-github-create`][cli-readme-github-create-url]
1. [:computer:  `generator-make-readme`][cli-readme-make-readme-url]
1. [:computer:  `generator-badges`][cli-readme-badges-url]
1. [:computer:  `generator-docs`][cli-readme-docs-url]

#### 2.1.2. Exemplary `READMEs`

 * [![Awesome][offsite-awesome-repo-image] **Awesome README**][offsite-awesome-readme-repo-url]:
    > A curated list of awesome READMEs.

 * [Art of README][offiste-art-readme-url]
 * [`open-source-template`: A README template to encourage open-source contributions][offsite-open-source-template-url]
 * [`standard-readme`: Standard Readme Style][offsite-standard-readme-url]
 * [`standard-readme` Specification][offsite-standard-readme-spec-url]
 * [`quality-docs`][offsite-quality-docs-url] is not specifically related to READMEs, but purports to be "A CLI tool to evaluate the quality of writing in your project's markdown files."

### 2.2. **`CODE_OF_CONDUCT`:** create a positive social atmosphere for your community
> ![Quote][icon-quote-left] The code of conduct sets ground rules for participants’ behavior associated and helps to facilitate a friendly, welcoming environment. While not every project has a `CODE_OF_CONDUCT` file, its presence signals that this is a welcoming project to contribute to.
>
> Eghbal, et. al. (n.d.). How to Contribute to Open Source. Retrieved August 30, 2017, from https://opensource.guide/how-to-contribute/#anatomy-of-an-open-source-project

[![Boilerplate "code of conduct" raw markdown link][icon-markdown-image] `CODE_OF_CONDUCT` <small>(raw markdown)</small>][boilerplate-code-of-conduct-url]<br>
[![Boilerplate "code of conduct" page][icon-webpage-image] `CODE_OF_CONDUCT` <small>(browser-friendly)</small>](CODE_OF_CONDUCT)

[Contributor Covenant: A Code of Conduct for Open Source Projects][offsite-contributor-code-conduct-url]

### 2.3. **`CONTRIBUTING`:** collaboration guidelines
> ![Quote][icon-quote-left] Whereas `READMEs` help people _use_ the project, contributing docs help people _contribute_ to the project. It explains what types of contributions are needed and how the process works. While not every project has a `CONTRIBUTING` file, its presence signals that this is a welcoming project to contribute to.
>
> Eghbal, et. al. (n.d.). How to Contribute to Open Source. Retrieved August 30, 2017, from https://opensource.guide/how-to-contribute/#anatomy-of-an-open-source-project

[![Boilerplate "contributing guidelines" raw markdown link][icon-markdown-image] `CONTRIBUTING` <small>(raw markdown)</small>][boilerplate-contributing-url]<br>
[![Boilerplate code of conduct page][icon-webpage-image] `CONTRIBUTING` <small>(browser-friendly)</small>](CONTRIBUTING)

#### 2.3.1. Tools

1. [:computer:  `generator-contributing`][cli-generator-contributing-url]
1. [:computer:  `weallcontribute`][cli-weallcontribute-url]

#### 2.3.2. Exemplary contributing guides

1. [Atom IDE's contributing guide][offsite-contributing-atom-url]
1. [`awesome-conributing`][offsite-awesome-contributing-url]
1. [Ember.js][offsite-emberjs-contributing-url]
1. [Guide to Idiomatic Contributing][idiomatic-contributing-url]
1. [React's "How to contribute"][offsite-react-contribution-guide-url] :star2:

### 2.4. **`LICENSE`:** define what people can and can’t do with with **open** source software
> ![Quote][icon-quote-left] By definition, every open source project must have an open source license. If the project does not have a license, it is not open source.
>
> Eghbal, et. al. (n.d.). How to Contribute to Open Source. Retrieved August 30, 2017, from https://opensource.guide/how-to-contribute/#anatomy-of-an-open-source-project

[Visit "Choose an open source license"][choose-a-license-url] for guided license selection assistance.

### 2.5. Other useful repository documents

#### 2.5.1. Issue and Pull Request templates :octocat:
> [![Awesome][offsite-awesome-repo-image] **Awesome GitHub Issues & PRs Templates**][offsite-awesome-github-templates-url]
>
> This is a curated list of templates that can offer inspiration for your project. An awesome template is one that informs contributors how to proceed in a very detailed or unique way.

  GitHub repositories support `ISSUE_TEMPLATE` and `PULL_REQUEST_TEMPLATE` files, which allow you to customize the markdown that appears when contributors create a new Issue or Pull Request.

  [:octocat: Creating an issue template for your repository][offsite-creating-issue-template-url] (**`ISSUE_TEMPLATE`**).<br>
  [:octocat: Creating a pull request template for your repository][offsite-creating-pr-template-url] (**`PULL_REQUEST_TEMPLATE`**).

#### 2.5.2. `CHANGELOGs`

[`CHANGELOG`][boilerplate-changelog-url]: an empty change log to help you remember you need one :wink:.

#### 2.5.3. Checklists

[`PRE_RELEASE_CHECKLIST`][boilerplate-pre-release-checklist-url]: things to validate before your ship.

#### 2.5.4. Contributor license agreements

[Individual Contributor License Agreement (CLA)][boilerplate-cla-individual-url]: A legal tool intended to avoid disputes with contributors over origin of ownership or respective rights. Unfortunately, CLAs can become barriers to contribution.


## 3. `generator-community's` product delivery roadmap

[![Tasks icon][home-section-roadmap-image]][home-section-roadmap-anchor]

**Usage**

*Generate all recommended community docs:*

```shell
# Generate all recommended community docs
$ yo community
```

### 3.1. **MVP1**: `README` sub-generator
> [![MVP/Milestone][icon-road-milestone-image] **MVP1**: `README`][mvp1-url]

**Usage**

*Generate a `README` document:*

```shell
# Generate a READE document
$ yo community:readme
```

### 3.2. **MVP2**: Code Of Conduct sub-generator
> [![MVP/Milestone][icon-road-milestone-image] **MVP2**: Code Of Conduct][mvp2-url]

**Usage**

*Select a `CODE_OF_CONDUCT` document:*

```shell
# Select a CODE_OF_CONDUCT document
$ yo community:code-of-conduct
```

### 3.3. **MVP3**: Contributing Guidelines sub-generator
> [![MVP/Milestone][icon-road-milestone-image] **MVP3**: Contributing Guidelines][mvp3-url]

**Usage**

*Generate a `CONTRIBUTING` document:*

```shell
# Generate a CONTRIBUTING document
$ yo community:contributing
```

### 3.4. **MVP4**: License and CLA sub-generators
> [![MVP/Milestone][icon-road-milestone-image] **MVP4**: License and CLA][mvp4-url]

**Usage**

*Select an open source `LICENSE`:*

```shell
# Select an open source license
$ yo community:license
```

### 3.5. **MVP5**: GitHub Issue and PR templates sub-generators
> [![MVP/Milestone][icon-road-milestone-image] **MVP5**: GitHub Issue and PR templates][mvp5-url]

**Usage**

*Generate a GitHub `ISSUE_TEMPLATE` and GitHub `PULL_REQUEST_TEMPLATE`:*

```shell
# Generate a GitHub Issue and PR template
$ yo community:gh-templates
```

*Only generate a GitHub `ISSUE_TEMPLATE`:*

```shell
# Generate a GitHub Issue template
$ yo community:gh-templates --issue
```

*Only generate a GitHub `PULL_REQUEST_TEMPLATE`:*

```shell
# Generate a GitHub Pull Request template
$ yo community:gh-templates --pr
```



[boilerplate-changelog-url]: CHANGELOG
[boilerplate-cla-individual-url]: CLA_INDIVIDUAL
[boilerplate-code-of-conduct-url]: CODE_OF_CONDUCT
[boilerplate-contributing-url]: CONTRIBUTING
[boilerplate-pre-release-checklist-url]: PRE_RELEASE_CHECKLIST
[boilerplate-readme-url]: README
[choose-a-license-url]: https://choosealicense.com/
[cli-generator-contributing-url]: https://github.com/generate/generate-contributing
[cli-readme-badges-url]: https://github.com/greybax/generator-badges#readme
[cli-readme-docs-url]: https://github.com/jonschlinkert/generator-docs
[cli-readme-generator-readme-url]: https://github.com/tlvince/generator-readme#readme
[cli-readme-github-create-url]: https://github.com/trainerbill/generator-github-create#readme
[cli-readme-make-readme-url]: https://github.com/jeff-matthews/generator-make-readme
[cli-readme-standard-readme-url]: https://github.com/RichardLitt/generator-standard-readme
[cli-weallcontribute-url]: https://github.com/WeAllJS/weallcontribute
[home-section-boilerplates-anchor]: #1-git-repository-boilerplates-for-recommended-community-standards
[home-section-roadmap-anchor]: #2-generator-communitys-product-delivery-roadmap
[home-section-roadmap-image]: ./img-tasks-filled.png
[icon-external-link-image]: ./img-external-link-30.png
[icon-instruction-image]: ./img-training-filled.png
[icon-markdown-add-image]: ./img-markdown-add.png
[icon-markdown-image]: ./img-markdown-50.png
[icon-quote-left]: ./img-quote-left-25.png
[icon-road-milestone-image]: ./img-goal-filled-50.png
[icon-webpage-image]: ./img-google-form-50.png
[idiomatic-contributing-url]: https://github.com/jonschlinkert/idiomatic-contributing
[mvp1-url]: https://github.com/gregswindle/generator-community/milestone/1
[mvp2-url]: https://github.com/gregswindle/generator-community/milestone/2
[mvp3-url]: https://github.com/gregswindle/generator-community/milestone/3
[mvp4-url]: https://github.com/gregswindle/generator-community/milestone/4
[mvp5-url]: https://github.com/gregswindle/generator-community/milestone/5
[offiste-art-readme-url]: https://github.com/noffle/art-of-readme
[offsite-awesome-contributing-url]:  https://github.com/jonschlinkert/awesome-contributing
[offsite-awesome-github-templates-url]: https://github.com/devspace/awesome-github-templates
[offsite-awesome-readme-repo-url]: https://github.com/matiassingers/awesome-readme
[offsite-awesome-repo-image]: https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg
[offsite-building-community-url]: http://opensourcesurvey.org/2017/
[offsite-contributing-atom-url]: https://github.com/atom/atom/blob/master/CONTRIBUTING
[offsite-contributor-code-conduct-url]: https://www.contributor-covenant.org
[offsite-creating-issue-template-url]: https://help.github.com/articles/creating-an-issue-template-for-your-repository/
[offsite-creating-pr-template-url]: https://help.github.com/articles/creating-a-pull-request-template-for-your-repository/
[offsite-emberjs-contributing-url]: https://github.com/emberjs/ember.js/blob/master/CONTRIBUTING
[offsite-open-source-template-url]: https://github.com/davidbgk/open-source-template/
[offsite-quality-docs-url]: https://github.com/sparkartgroup/quality-docs
[offsite-react-contribution-guide-url]: https://facebook.github.io/react/contributing/how-to-contribute.html
[offsite-standard-readme-spec-url]: https://github.com/RichardLitt/standard-readme/blob/master/spec
[offsite-standard-readme-url]: https://github.com/RichardLitt/standard-readme
[product-logo-image]: ./logo-commonalaxy.png
[product-repo-readme-url]: README
