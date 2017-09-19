Most GraphQL implementations attempt to infer resolvers which can reduce the amount of code we need to write. At the moment our code looks similar to this (don't worry if your implementation is not exactly the same):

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
    code: (obj) => obj.code,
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

In this section we are going to focus on the resolvers:

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  }
}
```

In this case, the resolver for `code` is known as a trivial resolver. It simply returns a value from the passed in object, using the same key as specified in the `Status` type. As explained on [graphql.org](http://graphql.org/learn/execution/#trivial-resolvers) "... many GraphQL libraries will let you omit resolvers this simple and will just assume that if a resolver isn't provided for a field, that a property of the same name should be read and returned."

This means in our case we don't have to provide a resolver for `code`. We do however need to provide one for `message` because `obj` has a key of `msg` which does not match `message` defined on the `Status` type.

Change the resolver from:
```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  }
}
```
To
```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" })
  },
  Status: {
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  }
}
```

**Verification**

Test that the endpoint still works. 

### Checkpoint
If you want to grab the solution for this section change to branch: `git checkout 06-refactoring-status-type-solution`

