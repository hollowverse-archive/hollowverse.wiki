## Setting up development environment

We recommend using [Docker Compose](https://docs.docker.com/compose/) for most contributors. Docker Compose creates an isolated development environment with all the required dependencies. This repository is already configured to be used with Docker Compose.

To get started with the development:

1. [Install Docker Compose](https://docs.docker.com/compose/install/).
2. Fork [hollowverse/hollowverse](https://github.com/hollowverse/hollowverse), and clone the fork to your machine:
  ```
   mkdir -p ./hollowverse
   git clone <url to your fork> ./hollowverse/hollowverse
  ```
3. You will also need a local instance of our API, which can be set up by following [the API development guide](https://github.com/hollowverse/hollowverse/wiki/API-Development).
4. Switch to the cloned repository:
    ```
    cd ./hollowverse/hollowverse
    ```
5. Bring up the Docker Compose service:
    * if you have set up a local API instance with the default ports:
      
      ```
      docker-compose up --build
      ```
      
    * if you have set up a local API instance with custom ports:
      
      ```
      API_PORT=<custom API port> docker-compose up --build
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

## Project management
For now we try to leverage GitHub milestones and issues as much as possible. We don't use a Kanban board or any other project management tools.

### Branching and merging strategy
We follow [GitHub Flow](https://guides.github.com/introduction/flow/). Members of the Hollowverse organization can create and push branches up and open PRs. Others can fork and send PRs.

`master` is a protected branch. Before any PR is merged to it, the PR has to be reviewed by one other person and it has to pass the CI tests. Once a PR is merged to `master`, it is automatically deployed to production.

### Working on an issue
When a developer starts working on an issue, they assign the issue to themselves. As soon as they have any changes the developer will open a PR to announce that they've started working on the issue. The PR message usually contains a link such as "Closes #323", which creates a cross-reference between the PR and the issue. The PR message may also include a description of the planned solution.

PRs that are work-in-progress will have a the `work-in-progress` label on them. When the PR is ready to merge, the `work-in-progress` label is removed.

The PR may contain commit messages that can be helpful for seeing progress and for reviewing the changes on the PR.

