The Hollowverse website is implemented as a client-side web app that consumes [a publicly-accessible GraphQL API](https://api.hollowverse.com/graphql).

To get started with the development of the API, you should familiarize yourself with GraphQL. The official GraphQL website has an excellent, easy to understand [introduction to GraphQL](http://graphql.org/learn/). You should at least have a grasp of the basic components of the GraphQL specification:

* [Queries and Mutations](http://graphql.org/learn/queries/)
* [Schemas & Types](http://graphql.org/learn/schema/)

After getting familiar with the basics, head over to the [GraphiQL interactive playground for the Hollowverse API](https://api.hollowverse.com/graphiql). Try performing a couple of queries and check the results. GraphiQL will help you with automatic completion, comments, and documentation.

## Making changes to the API code

To start work on the API code, fork the API repository, [hollowverse/api](https://github.com/hollowverse/api), and install the dependencies using [`yarn`](https://yarnpkg.com/en/).

You will also need a local instance of MySQL. We recommend using Docker to launch an isolated instance for development. This way you can easily remove the database and start again if something goes wrong while developing.

The following command will fetch the official MySQL Docker image and run a container with the standard MySQL port exposed to your operating system:

```
docker run -d -p 3306 --name 'mysql-hollowverse' --network host -e MYSQL_ROOT_PASSWORD='123456' -e MYSQL_DATABASE='hollowverse' mysql
```

The database name, port and password must match the fallback connection configuration defined in [src/database/connection.ts](https://github.com/hollowverse/api/blob/master/src/database/connection.ts).

To fill the database with randomly generated data, run the following command:

```
yarn database/mock
```

You will also need to generate TypeScript types from the GraphQL schema:

```
yarn generate-schema-types
```

Now you are ready to start a development instance of the API server:

```
yarn dev
```

This will start the API server in watch mode, so any changes to the database or server code will restart the server and any changes to the GraphQL schema files will regenerate the corresponding TypeScript type definitions.

