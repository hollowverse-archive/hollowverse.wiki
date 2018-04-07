## Setting up development environment
1. Fork [hollowverse/hollowverse](https://github.com/hollowverse/hollowverse), and clone the fork to your machine:
    ```
     mkdir -p ./hollowverse
     git clone <url to your fork> ./hollowverse/hollowverse
    ```
2. _(Optional)_ You can also set up a local instance of our API, which can be set up by following [the API development guide](https://github.com/hollowverse/hollowverse/wiki/API-Development).
3. Switch to the cloned repository:
    
    ```
    cd ./hollowverse/hollowverse
    ```
4. Install dependencies:
    ```
    yarn
    ```
5. Start the development server:
   ```
   yarn dev
   ```

   By default, the development server uses [the public API](https://api.hollowverse.com/graphql). If want to run the development server against a local API instance, you can do so by setting the `API_ENDPOINT` variable before running the server:
   ```
   API_ENDPOINT=http://localhost:8080/graphql yarn dev
   ```

An instance of [Webpack development server](https://webpack.js.org/configuration/dev-server/) will start. The server is exposed on port 3001, so you can access it from your browser on http://localhost:3001.
You can also customize the web app port by setting the `PORT` environment variable when starting the server.

Webpack is configured to reload any changes you make to the code automatically so you don't have to reload the page in your browser to see the changes.

### Building a production version
A production version of the project can be produced by running the following command:

```
yarn build
```

This outputs all production assets to the `dist` directory in the project's root. Note that building for a production environment may take some time as this configuration performs linting, type checking, code splitting, minification and other optimizations.

### Analyzing the production bundle
If you need to analyze the dependency graph of the codebase or visualize the content and size of production bundles, you can use the following command:

```
yarn app/analyze
```
