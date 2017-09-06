## Table of contents

<!-- toc -->

- [1. Clone (or fork) the Git repository](#1-clone-or-fork-the-git-repository)
- [2. Create a new `docs/community-standards` branch](#2-create-a-new-docsiss-oss-community-branch)
- [3. Add the boilerplate templates to the root directory](#3-add-the-boilerplate-templates-to-the-root-directory)
- [4. Add the documents to Git](#4-add-the-documents-to-git)
- [5. Commit and stage the documents](#5-commit-and-stage-the-documents)
- [7. Submit a pull request (PR)](#7-submit-a-pull-request-pr)

<!-- tocstop -->

<!-- tocend -->

### 1. Clone (or fork) the Git repository

```shell
git clone https://hostname.com/path/to/repo.git

cd repo/
```

### 2. Create a new `docs/community-standards` branch

```shell
git checkout -b docs/community-standards
```

### 3. Add the boilerplate templates to the root directory

```shell
mkdir -p docs/img/

cp /path/to/generator-community-repo.wiki/docs/img/ ./docs/img/

cp /path/to/generator-community-repo.wiki/*.md ./
```

### 4. Add the documents to Git

```shell
git add .
```

### 5. Commit and stage the documents

```shell
git commit -m "docs(community-repo): add inner/open source templates

Build a community that encourages people to use, contribute to, and evangelize
your product with these recommended community standards
(https://opensource.guide/):

1. `README.md`: The repo's home page with _consumption_ instructions
2. `CONTRIBUTING.md`: The instruction manual for _contributions_
3. `CODE_OF_CONDUCT.md`: Instructions for community _behavior_
4. `LICENSE`: Mitigate consumer/contributor legal risks (**not included**)

TODO: Replace README.md and CONTRIBUTING.md's placeholder text with your
      product delivery team's custom instructions.
TODO: Replace the following string in all documents with your product's name:
      product-name

"
```

### 6. Push the documents to `origin`

```shell
git push origin docs/community-standards
```

### 7. Submit a pull request (PR)
