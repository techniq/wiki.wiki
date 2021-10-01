## Articles
- [How to GraphQL](https://www.howtographql.com/)
- [Explaining GraphQL Connections](https://blog.apollographql.com/explaining-graphql-connections-c48b7c3d6976)
- [GraphQL schema stitching](https://blog.apollographql.com/graphql-schema-stitching-8af23354ac37)
- https://www.prisma.io/tutorials/

## Clients
- [GraphQL Clients](https://graphql.org/graphql-js/graphql-clients/)
  - [Serving over HTTP](https://graphql.org/learn/serving-over-http/)
- [Exploring different GraphQL Clients](https://medium.com/open-graphql/exploring-different-graphql-clients-d1bc69de305f)
- [Apollo Client](https://www.apollographql.com/docs/react/)
  - https://github.com/trojanowski/react-apollo-hooks
  - https://github.com/prisma/http-link-dataloader
  - [How to disable cache in apollo-link or apollo-client?](https://stackoverflow.com/questions/47879016/how-to-disable-cache-in-apollo-link-or-apollo-client)
- https://github.com/arackaf/micro-graphql-react
- https://github.com/FormidableLabs/urql
- https://github.com/jaydenseric/graphql-react
- https://github.com/capaj/use-graphql-request
- https://github.com/grafoojs/grafoo/
- [How to build a GraphQL App with Fetch](https://www.prisma.io/tutorials/build-react-graphql-app-with-fetch-ct19)

### gql
- https://github.com/apollographql/graphql-tag - A JavaScript template literal tag that parses GraphQL queries
- https://github.com/smooth-code/fraql - GraphQL fragments made simple
- https://github.com/cj/jsgql - Javascript to graphql-tag/gql
- https://github.com/apollographql/eslint-plugin-graphql - Check your GraphQL query strings against a schema

## Tools
### 
- https://github.com/graphql/graphiql
- https://github.com/prisma/graphql-playground
- https://github.com/OneGraph/graphiql-explorer
- https://altair.sirmuel.design/ - Altair GraphQL Client
- https://github.com/hasura/graphqurl
- http://graphqldesigner.com/

### cli
- https://github.com/graphql-cli/graphql-cli
- https://github.com/apollographql/apollo-tooling
- https://github.com/prisma/graphql-config
- https://github.com/Mayank1791989/gql
- https://github.com/APIs-guru/graphql-faker
- https://graphql-inspector.com/

### Visual / Documentation
- http://nathanrandal.com/graphql-visualizer/
- https://apis.guru/graphql-voyager/
- https://github.com/2fd/graphdoc
- https://github.com/sheerun/graphqlviz
- https://github.com/Macroz/GraphQLviz
- https://github.com/Brbb/graphql-rover

## Aggregates
- https://github.com/blueflag/graphql-aggregate
- https://github.com/thepont/graphql-aggregate-sample
- https://docs.scaphold.io/aggregations/advanced/
- https://docs.scaphold.io/tutorials/aggregations-in-graphql/
- https://github.com/prisma/prisma/issues/1312
- https://hasura.io/docs/latest/graphql/core/databases/postgres/queries/aggregation-queries.html
- https://dgraph.io/docs/graphql/queries/aggregate


## Introspection
Schema
```gql
query {
  __schema {
    queryType {
      fields {
        name
        type {
          kind
          ofType {
            kind
            name
          }
        }
      }
    }
  }
}
```

Fields on type
```gql
query {
  __type(name: "Person") {
    kind
    name
    fields {
      name
      type {
        kind
        name
        description
      }
    }
  }
}
```
- https://graphql.org/learn/introspection/
- https://stackoverflow.com/questions/37397886/get-graphql-whole-schema-query


## .NET
### Libraries
- https://github.com/graphql-dotnet/graphql-dotnet
- https://github.com/SimonCropp/GraphQL.EntityFramework - Adds EntityFramework Core IQueryable support to GraphQL
- https://github.com/ckimes89/graphql-net - Convert GraphQL to IQueryable
- https://github.com/ChilliCream/hotchocolate
- https://github.com/voronov-maxim/OdataToEntity/wiki/GraphQL

### Articles
- [Building a GraphQL API with ASP.NET Core 2 and Entity Framework Core](https://fullstackmark.com/post/17/building-a-graphql-api-with-aspnet-core-2-and-entity-framework-core)
- [How to implement Generic Queries by combining EntityFramework Core and GraphQL.NET?](https://hackernoon.com/how-to-implement-generic-queries-by-combining-entityframework-core-and-graphql-net-77ac8faf4a22)
- [GraphQL with ASP.NET Core (Part- I : Hello World)](http://fiyazhasan.me/graphql-with-asp-net-core/)
- [GraphQL in .NET Core project](https://medium.com/@mczachurski/graphql-in-net-core-project-fb333241ff0a)
- [GraphQL — error handling](https://medium.com/@mczachurski/graphql-error-handling-17979dc571da)

### Examples
- https://github.com/JacekKosciesza/StarWars - GraphQL 'Star Wars' example using GraphQL for .NET, ASP.NET Core, Entity Framework Core
- https://github.com/graphql-dotnet/examples
- https://github.com/Dotnet-Boxed/Templates
  - https://elanderson.net/2018/07/asp-net-core-with-graphql-using-net-boxed/

## Node.js / Javascript
- https://github.com/acarl005/join-monster - A GraphQL to SQL query execution layer for query planning and batch data fetching
- https://github.com/mwilliamson/node-graphjoiner
- https://www.prisma.io/graphql
- https://hasura.io/

## Cloud
- https://hasura.io/
- https://dgraph.io/
- https://fauna.com/

## DataSets
- [GitHub GraphQL API v4](https://developer.github.com/v4/)
- [Star Wars API](https://graphql.org/swapi-graphql/)
- [Pokemon API](https://graphql-pokemon.now.sh)
- http://apis.guru/graphql-apis/

## More
- https://github.com/chentsulin/awesome-graphql