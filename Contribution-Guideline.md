**Feature/Bugfix**
* Create a fork of this repo
* Create a branch in your fork and make the changes.
* Commit the changes in your branch and push to your fork
* Create a pull request and wait for any of the maintainers to review your code

**Code Review**:

Code review is the highest priority item. If you see any open pull request, please consider reviewing and merging before picking up new work.

**Commit Message**:

Commit messages follow the following format

`<type>(<scope>): <message>`

example: 
`fix(response): check data type before performing arithmatic`

`Merge pull request from #234`

Allowed types:
- feat: A new feature
- fix: A bug fix
- doc: Documentation only changes
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- refactor: A code change that neither fixes a bug or adds a feature
- perf: A code change that improves performance
- test: Adding missing tests
- chore: Changes to the build process or auxiliary tools and libraries such as documentation generation

Commits starting with 'Merged' are passed through

To enforce this format, create a file called `commit-msg` in your .git/hooks folder with [this](https://gist.github.com/afm-sayem/2cb8343d92f1415e64b90e1ba7cea35e) content.