
## Supported browsers

Evergreen browsers. For desktop that's Edge, Firefox, Chrome, and Safari. For mobile it's Chrome and Safari.

## Supported screen sizes

We are building Hollowverse with a mobile-only approach and we don't support any breakpoints for larger screens. Please use the iPhone 6 Preset in Chrome Developer Tools as a reference for development and discussions regarding the layout/design of the application.

## Naming things

### Application UI and documentation

Use [Title Case](http://stickycontent.com/blog/are-you-team-title-case-or-team-sentence-case) for the topmost title, but use [Sentence case](http://stickycontent.com/blog/are-you-team-title-case-or-team-sentence-case) for everything else.

### Naming technical items

#### camelCase

Use camelCase for variables names within source code. camelCasing should [apply to acronyms](http://stackoverflow.com/a/27172000), too. 

For example, `validationApi` is good, `validationAPI` is bad.

Use camelCase for folder and file names, too. Exception can be made to files that are named by convention such as `README.md`, `Dockerfile`, `webpack.config.js`, etc.

#### UPPERCASE

Constants with immutable, primitive values should be written all uppercase, with underscores to separate words, for example: 

```typescript
const API_BASE_URL = 'https://example.com/api/';

const PUBLIC_PATH = path.resolve(
  process.cwd(),
  process.env.PUBLIC_PATH || './public',
);
```

#### kebab-case

Use kebab-case for everything else that can be kebab-cased, like URLs, repository names, and Discord channels, but not folder and file names.

### Naming micro-service functions

Use verbs as the names for micro-service functions, such as AWS Lambda. For example, `assign-env` and `crop-face` instead of `env-assign` and `face-crop`.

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

* For actual app code, don't use JavaScript anywhere, only TypeScript. JavaScript may be used to write configuration files for developement tools like Webpack if type definitions for these files are not available/correct or if that tool is designed to consume configuration files written in JavaScript.
* For files written in JavaScript, `checkJs` should be set in `tsconfig.json` or `@ts-check` should be added to the start of the file to allow TypeScript to do type checking on JavaScript (although checks are less strict than TS files).
* No default exports
* Use async/await instead of Promises
* `prettier` is used to automatically format TypeScript and JavaScript code. It is also configured to add trailing commas to object literals and function parameters so git can show better diffs.
* TSLint is used to detect issues that TS may not detect or to enforce rules related to web accessibility and performance. It is also used to enforce additional code style rules for parts of code that prettier does not rewrite.
* ESLint is used for JavaScript configuration files.

### React guidelines

* Only page-level components may have lifecycle hooks. Other components may not
* No stateless functional components, for consistency and simplicity's sake
* Do not use `setState`. All state, including UI state, must be contained in Redux

## More information

To familiarize yourself more with the project, check out the links on the sidebar at the [top of the page](#wiki-wrapper).

## Other questions

If you have other questions or need help with anything, please either open an issue or join our [chatroom on the Discord network](https://discord.gg/gJpv9A9) and feel free to send us private messages.