This document describes what each folder in the project contains.

##### `client/`

Files relevant to the client-side application. It contains a `src` folder and other files in its root.

##### `client/src/`

The client-side source code, which includes React components, Redux code, and other vendor-specific code for things like Facebook and Firebase.

Many of its sub-folders contain `tsx` (equivalent of `jsx`) components. Any CSS styles that a `tsx` file needs should be located in the same folder, in a file with the same name but with `.styles.ts` extension.

##### `client/src/app/index.tsx`

This is the entry point of the application. It also includes React Router routes.

##### `client/src/app/`

The `app.tsx` component, which is the top-level wrapper component for all pages in the application.

##### `client/src/components/`

Common React components that can be used across several pages.

##### `client/src/constants/`

Values such as static JavaScript objects, enums, etc.

##### `client/src/hocs/`

React [higher order components](https://facebook.github.io/react/docs/higher-order-components.html).

##### `client/src/pages/`

Hollowverse pages. These are top-level components that are responsible for rendering a Hollowverse page.

##### `client/src/redux/`

Redux code, such as action types and creators, reducers, selectors, etc...

##### `client/src/utils/`

If it doesn't belong in any other folder, you may put it here.

##### `client/src/vendor/`

Code for the vendors that we use on Hollowverse, such as Firebase and Facebook.

##### `designDocs/`

Files related to the visual UI/UX of Hollowverse. Its README file contains more information about its own directory structure.

##### `functions/`

Firebase Cloud Functions. They are micro server-side services.

##### `public/`

The build destination for Webpack. It contains `index.html` and other build artifacts, such as `js` and `css` files that can then be served by the web server.

##### `scripts/`

Script files for deployment and the CI. It may also contain a script of any task that needs to be scripted.

##### `server/`

The source code of and files related to web server.