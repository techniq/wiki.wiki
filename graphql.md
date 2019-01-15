- Aggregates
  - https://github.com/blueflag/graphql-aggregate
  - https://scaphold.io/community/blog/aggregations-in-graphql/
  - https://github.com/thepont/graphql-aggregate-sample
  - https://docs.scaphold.io/aggregations/advanced/
  - https://docs.scaphold.io/tutorials/aggregations-in-graphql/
  - https://github.com/graphcool/framework/issues/1312

- Libraries
  - .NET
    - https://github.com/graphql-dotnet/graphql-dotnet
    - https://github.com/ckimes89/graphql-net - Convert GraphQL to IQueryable
    - https://github.com/ChilliCream/hotchocolate
    - https://github.com/voronov-maxim/OdataToEntity/wiki/GraphQL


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