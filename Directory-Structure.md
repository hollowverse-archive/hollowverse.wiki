This document contains a description of the folder structure of the project.

##### `client/`

Contains files relevant to the client-side application. It contains a `src` folder and other files in its root.

##### `client/src/`

Contains the client-side source code, which includes React components, Redux code, and other vendor-specific code for things like Facebook and Firebase.

Many of its sub-folders contain `tsx` (equivalent of `jsx`) components. Any CSS styles that a `tsx` file needs should be located in the same folder, in a file with the same name but with `scss` extension.

##### `client/src/app/index.tsx`

This is the entry point of the application. It also includes React Router routes.

##### `client/src/app/`

Contains the `app.tsx` component, which is the top-level wrapper component for all pages in the application.

##### `client/src/component/`

Contains common React components that can be used across several pages.

##### `client/src/constant/`

Contains values such as static JavaScript objects, enums, etc.

##### `client/src/hoc/`

Contains React [higher order components](https://facebook.github.io/react/docs/higher-order-components.html).

##### `client/src/page/`

Contains Hollowverse pages. These are top-level components that are responsible for rendering a Hollowverse page.

##### `client/src/redux/`

Contains Redux code, such as action types and creators, reducers, selectors, etc...

##### `client/src/utils/`

If it doesn't belong in any other folder, you may put it here.

##### `client/src/vendor/`

Contains code for the vendors that we use on Hollowverse, such as Firebase and Facebook.

##### `designDocs/`

Contains files related to the visual UI/UX of Hollowverse. Its README file contains more information about its own directory structure.

##### `functions/`

Contains Firebase Cloud Functions. They are micro server-side services.

##### `public/`

Contains `index.html` and other build artifacts, such as `js` and `css` files that can then be served by the web server.

##### `scripts/`

Contains script files for deployment and the CI. It may also contain a script of any task that needs to be scripted.

##### `server/`

Contains the source code of and files related to web server.