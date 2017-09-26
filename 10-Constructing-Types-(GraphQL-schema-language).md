There are two different ways to define a schema namely GraphQL schema language and programmatically. In these examples we have been using the  GraphQL schema language. The [official docs](http://graphql.org/graphql-js/constructing-types/) going into further detail 

> For many apps, you can define a fixed schema when the application starts, and define it using GraphQL schema language. In some cases, it's useful to construct a schema programmatically. You can do this using the GraphQLSchema constructor.

> When you are using the GraphQLSchema constructor to create a schema, instead of defining Query and Mutation types solely using schema language, you create them as separate object types.


Here is another link related to this topic: https://github.com/graphql/graphql-js/issues/596

The philosophy of Apollo graphql-tools is to use the GrpahQL schema language: http://dev.apollodata.com/tools/graphql-tools/index.html#recommendations