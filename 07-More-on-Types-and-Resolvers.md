Picking up from the last section we have:

./src/server.js

```javascript
const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express')
const { makeExecutableSchema } = require('graphql-tools')


const PORT = 3000

const app = express()

const typeDefs = `
  type Status {
    code: Int
    message: String   
    lastUpdated: String 
  }

  type Query {
    status: Status    
  }
`

const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  },
  Status: {
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  }
}

const graphQLSchema =  makeExecutableSchema({
  typeDefs,
  resolvers,
});


app.get('/status', (req, res) => res.send('Express status: OK'))

app.use('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```

At the moment we have one entry point. This is the `status` query defined in the `Query` type. As explained in [grpahql.org](http://graphql.org/learn/execution/#trivial-resolvers) 

> You can think of each field in a GraphQL query as a function or method of the previous type which returns the next type. In fact, this is exactly how GraphQL works. Each field on each type is backed by a function called the resolver which is provided by the GraphQL server developer. When a field is executed, the corresponding resolver is called to produce the next value.

> If a field produces a scalar value like a string or number, then the execution completes. However if a field produces an object value then the query will contain another selection of fields which apply to that object. This continues until scalar values are reached. GraphQL queries always end at scalar values.

TODO: make this make sense
In our case, the execution begins in the `Query.status` resolver. The schema for that _tells_ grpahQL that `status` will return a value of `Status` - this is a non-scalar type. Therefore GraphQL will use the relevant resolvers defined under `Status` to obtain an object conforming to the `Status` type. All the fields within the `Status` type are scalar, so the execution will stop after the `Status` resolvers have completed. 
----

As with most aspects of GrpahQL, it is easier to understand these concepts through examples. In this section we will add a second entry to the `Query` type which will give the clients (GrpahiQL) an alternative key to query on.

## Exercise 7.1 Add a new query which returns the host name of the server

Node gives us a way to obtain the host name of the server - https://nodejs.org/docs/latest/api/os.html#os_os_hostname

To use this you need to require it near the top of `./src/server`: `const os = require('os')`. Then you can use all the functions of `os`.

The goal of this exercise is to create a new query that will allow is to query the server for various properties.  



