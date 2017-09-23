At the moment our code looks similar to this (don't worry if your implementation is not exactly the same):

```javascript
const express = require('express')
const bodyparser = require('body-parser')
const os = require('os')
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

  type CPU {
    model: String
    speed: Int
    times: Times
  }

  type Times {
    user: Int 
    nice: Int 
    sys: Int 
    idle: Int 
    irq: Int 
  }

  type Query {
    status: Status    
    cpuDetails(cpuNumber: Int): CPU
    cpuList: [CPU]
  }
`

const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => os.cpus()[args.cpuNumber],
    cpuList: () =>  os.cpus()
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  },
  CPU: {
    model: (cpu) => cpu.model,
    speed: (cpu) => cpu.speed,
    times: (cpu) => cpu.times
  },
  Times: {
    user: (times) => times.user,
    nice: (times) => times.nice,
    sys: (times) => times.sys,
    idle: (times) => times.idle,
    irq: (times) => times.irq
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

In this section we are going to focus on refactoring the resolvers. We will start by turning our attention back to the `status` query and the related resolvers. 

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => os.cpus()[args.cpuNumber],
    cpuList: () =>  os.cpus()
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  },
...
...
...
```

In this case, the resolver for `code` is known as a trivial resolver. It simply returns a value from the passed in object, using the same key as specified in the `Status` type. As explained on [graphql.org](http://graphql.org/learn/execution/#trivial-resolvers) 

> many GraphQL libraries will let you omit resolvers this simple and will just assume that if a resolver isn't provided for a field, that a property of the same name should be read and returned.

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
...
...
...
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
...
...
...
```


Test that the query still works. 

### Exercise - Refactor all CPU related resolvers

Go through all the resolvers related to resolving `cpuDetails` and `cpuList`. Remove or comment out all 'trivial resolvers'. Make sure you keep testing as you go...

### Checkpoint
If you want to grab the solution for this section change to branch: `git checkout 09-trivial-resolvers-solution`

