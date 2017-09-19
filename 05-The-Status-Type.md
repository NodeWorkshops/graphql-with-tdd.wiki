In this section we extend the schema to include a custom type - which we will call `Status`. The status type will have a `message` and a `code`. To achieve this modify the `typeDefs` value.

./src/server.js
From 
```javascript
const typeDefs = `
  type Query {
    status: String    
  }
`
```

To:
```javascript
const typeDefs = `
  type Status {
    code: Int
    message: String    
  }

  type Query {
    status: Status    
  }
`
```

Notice that the `status` query is now returning a `Status` type and not a `String`. In GraphQL `String` is a scalar type. A scalar type is a primitive value in GraphQL, [they represent the leaves of the query](http://graphql.org/learn/schema/#scalar-types). The default scalar types are:
* **Int**: A signed 32‐bit integer.
* **Float**: A signed double-precision floating-point value.
* **String**: A UTF‐8 character sequence.
* **ID**: The ID scalar type represents a unique identifier, often used to refetch an object or as the key for a cache. The ID type is serialized in the same way as a String; however, defining it as an ID signifies that it is not intended to be human‐readable.

Reference: http://graphql.org/learn/schema/#scalar-types

These are the default scalar types, however it is also possible to define custom scalar types. This is not in the scope of this section.

The `Status` type is a non-scalar type. This means we need to provide a way for GraphQL to construct a `Status` object. This is done through the use of one or more `resolvers`.

Our current set of resolvers looks like this:
```javascript
const resolvers = {
  Query: {
    status: () => "GrpahQL status: OK"
  }
}
```
First we will change the hard coded value to a hard-coded object:

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  }
}
```

Status is now returning an object `{ code: 200, msg: "OK" }`. In our type definitions we _told_ graphQL that the `status` query will return a `Status` type. Therefore graphQL will look for a resolver for the `Status` type and use it if it is supplied. 

Let's add the `Status` resolver:

./src/status

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg
  }
}
```

In Apollo Server the resolver is defined in a `resolverMap`. The `resolverMap` has a matching key for each relevant type. Each field is assigned a `resolver` function which is used to resolve the value of that field. In this case, the argument being passed into each of these methods is the object that was returned from the `status` query i.e. `{ code: 200, msg: "OK" }`.

The completed code for this sections is:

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
    code: (obj) => obj.code,
    message: (obj) => obj.msg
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

**Verification** 

Test this out in GraphiQL - _you might need to refresh the browser_

// WIP
The status query is returning an object with an id - that matches the type definition (and it is a scalar), we don't need to explicitly add a resolver for it. 

### Exercise 5.1. last-updated

Add another field to the `Status` type called `lastUpdated`. This field should return the a time stamp of when the request was fulfilled (when the response was sent). Implement the required functionality for the server to render this value as part of the `status` query.

_Hint:_ look at the default scalar types 

### Checkpoint
If you want to grab the solution for this section change to branch: `git checkout 05-the-status-type-solution`
