This document compliments the content of our README file.

## Project management

For now we try to leverage GitHub milestones and issues as much as possible. We don't use a Kanban board or any other project management tools.

### Branching and merging strategy

We follow [GitHub Flow](https://guides.github.com/introduction/flow/). Members of the Hollowverse organization can create and push branches up and open PRs. Others can fork and send PRs.

`master` is a protected branch. Before any PR is merged to it, the PR has to be reviewed by one other person and it has to pass the CI tests. Once a PR is merged to `master`, it is automatically deployed to production.

### Working on an issue

When a developer starts working on an issue, they assign the issue to themselves. As soon as they have any changes the developer will open a PR to announce that they've started working on the issue. The PR message usually contains a link such as "Closes #323", which creates a cross-reference between the PR and the issue. The PR message may also include a description of the planned solution.

PRs that are work-in-progress will have a the `work-in-progress` label on them. When the PR is ready to merge, the `work-in-progress` label is removed.

The PR may contain commit messages that can be helpful for seeing progress and for reviewing the changes on the PR.

## Supported browsers

Evergreen browsers. For desktop that's Edge, Firefox, Chrome, and Safari. For mobile it's Chrome and Safari.

## Supported screen sizes

We are building Hollowverse with a mobile-only approach and we don't support any breakpoints for larger screens. Please use the iPhone 6 Preset in Chrome Developer Tools as a reference for development and discussions regarding the layout/design of the application.

## Naming things

### Application UI and documentation

Use [Title Case](http://stickycontent.com/blog/are-you-team-title-case-or-team-sentence-case) for the topmost title, but use [Sentence case](http://stickycontent.com/blog/are-you-team-title-case-or-team-sentence-case) for everything else.

### Naming technical items

Use camelCase for all technical items within source code such as variable names, constants, etc. And use camelCase for folder names. camelCasing should [apply to acronyms](http://stackoverflow.com/a/27172000), too. 

For example, `validationApi` is ✅, `validationAPI` is ❌. 

Use snake-case for everything that can be snake-cased, like URLs, repository names, and Discord channels, but not folder names.

## Guidelines

### UX guidelines

* Layout should redraw as little as possible as data comes in
* Follow the advice in [this article](https://goo.gl/1V7aJw)
* Use optimistic updates wherever possible

### Engineering guidelines

* Use strong static types to mitigate some of the need of unit testing
* When a runtime bug is discovered, think about how to prevent it with stronger typing
* Anything that can be executed server-side (such as business logic) should be executed server-side,
the client-side should be as lightweight as possible

### JavaScript guidelines

* For actual app code, doon't use JavaScript anywhere, only TypeScript. JavaScript may be used to write configuration files for developement tools like Webpack if type definitions for these files are not available/correct or if that tool or another tool is designed to consume configuration files written in JavaScript files.
* No default exports
* Use async/await instead of Promises
* `prettier` is used to automatically format TypeScript and JavaScript code. It is also configure to add trailing commas to object literals and function parameters so git can show better diffs.
* TSLint is used to detect issues that TS may not detect or to enforce rules related to web accessibility and performance. It is also used to enforce additional code style rules for code that prettier does not rewrite.
* ESLint is used for JavaScript configuration files.

### React guidelines

* Only page-level components may have lifecycle hooks. Other components may not
* No stateless functional components, for consistency and simplicity's sake
* Do not use `setState`. All state, including UI state, must be contained in Redux

## More information

To familiarize yourself more with the project, check out the links on the sidebar at the [top of the page](#wiki-wrapper).

## Other questions

If you have other questions or need help with anything, please either open an issue or join our [chatroom on the Discord network](https://discord.gg/gJpv9A9) and feel free to send us private messages.