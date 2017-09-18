In this section we extend the schema to include a custom type - which we will call status. The status type will have a message and a code. To achieve this modify the `typeDefs` value.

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

Notice that the `status` query is now returning a `Status` type and not a `String`. In GraphQL `String` is a scalar type (a single entity) while `Status` is a non-scalar type. This means we need to provide a way for GraphQL to construct a `Status` object. This is done through the use of `resolvers`.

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

In Apollo Server the resolver is defined with a matching key of the type, and then each field is assigned a function which is used to resolve the value of that field. In this case, the argument being passed into each of these methods is the object that was returned from the `status` query i.e. `{ code: 200, msg: "OK" }`.

Test this out in GraphiQL - you might need to refresh the browser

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

// WIP
The status query is returning an object with an id - that matches the type definition (and it is a scalar), we don't need to explicitly add a resolver for it. 
