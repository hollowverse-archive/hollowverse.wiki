## Setting up development environment

We recommend using [Docker Compose](https://docs.docker.com/compose/) for most contributors. Docker Compose creates an isolated development environment with all the required dependencies. This repository is already configured to be used with Docker Compose.

To get started with the development:

1. [Install Docker Compose](https://docs.docker.com/compose/install/).
2. Fork [hollowverse/hollowverse](https://github.com/hollowverse/hollowverse), and clone the fork to your machine:
    ```
     mkdir -p ./hollowverse
     git clone <url to your fork> ./hollowverse/hollowverse
    ```
3. _(Optional)_ You can also set up a local instance of our API, which can be set up by following [the API development guide](https://github.com/hollowverse/hollowverse/wiki/API-Development).
4. Switch to the cloned repository:
    
    ```
    cd ./hollowverse/hollowverse
    ```
5. Bring up the Docker Compose service:
    * if you have not set up a local API instance:
      
      ```
      docker-compose up --build
      ```
      
      Keep in mind that due to [CORS restrictions](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing), the web app running on you `localhost` cannot access the API on `https://api.hollowverse.com/graphql`. This means that pages that require data from the API will fail to load. This can be bypassed using [a browser extension](https://chrome.google.com/webstore/detail/nlfbmbojpeacfghkpbjhddihlkkiljbi). Make sure to whitelist `https://api.hollowverse.com/graphql` in the extension settings.
      
    * if you have set up a local API instance, let's say on port 8080, you can use it like this:
      
      ```
      API_ENDPOINT=http://localhost:8080/graphql docker-compose up --build
      ```

When the Docker container is started, all the required Node.js dependencies are installed inside the container, and an instance of [Webpack development server](https://webpack.js.org/configuration/dev-server/) will start inside the container. The server is exposed to the host operating system on port 8081, so you can access it from your browser on http://localhost:8081.
You can also customize the web app port by setting the `WEBPACK_DEV_PORT` environment variable when starting the Docker Compose service.

Webpack is configured to reload any changes you make to the code automatically so you don't have to reload the page in your browser to see the changes.

### Building a production version
A production version of the project can be produced by running the following commands:

```
docker container ls # Get the name or ID of `hollowverse_website`
docker exec -i -t <container name or ID> /bin/sh
yarn client/build
```

This outputs all production assets to the `client/dist` directory in the project's root. Note that building for a production environment may take some time as this configuration instructs Webpack to perform linting, type checking, code splitting, minification and other optimizations.

### Build flags
Build flags are provided to test the project with different configurations or to temporarily disable some checks in order to debug the code. These build flags can be toggled by prefixing the commands above:

* `NO_PERF_CHECKS=1`: disables the size limits enforced on produced Webpack assets. The limits are only enforced in production.
* `NO_LINT=1`: disables TSLint and ESLint in production. Because IDEs usually provide this functionality and it is expected that you fix linting issues as your are writing code, linting issues do not cause build failures in development.
* `REACT=1`: Under the hood, Webpack replaces any imports of `react` with `preact`. Preact is much smaller in size compared to React and provides a compatibility layer so this process should be completely transparent. Unless there is a good reason, you should not enable this flag in production.

### Analyzing the production bundle
If you need to analyze the dependency graph of the codebase or visualize the content of production bundles, you can produce a Webpack stats file by running the following command:

```
docker container ls # Get the name or ID of `hollowverse_website`
docker exec -i -t <container name or ID> /bin/sh
yarn client/stats
```

This will build the project in production mode but will not produce any assets. Instead, a `stats.json` file is written to the root directory which can be viewed in [Webpack Visualizer](https://chrisbateman.github.io/webpack-visualizer/). For convenience, performance limits are disabled for this command.