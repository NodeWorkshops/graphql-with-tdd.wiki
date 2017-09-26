Picking up from the last section we have code which is similar to:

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

In this section we will add a second entry to the `Query` type which will give the client an alternative key to query on. The objective here is to return the details of a single CPU\Core of the server. The details we are interested in are `model` and `speed`. The client will send a parameter specifying which CPU\core to report on. 

In order to obtain these details we will be using the OS module - https://nodejs.org/docs/latest/api/os.html#os_os

It the OS module provides a method `cpus` which returns an array of objects containing information about each CPU\core installed. 

### Exercise return details about a specific server CPU\core  

#### Require the OS module

In order to use this module we need to require near the top of `server.js`

```
const os = require('os')
```

#### Specify the CPU type

Define a CPU type within `typeDefs`. This will be similar to `Status`. It should only have fields for `model` and `speed`.
 
#### Specify the cpuDetails on the `Query` type

Next we need to update the `Query` type to allow a client to request the details of a CPU\core. We need to allow client to specify an a number to indicate which CPU\core to report on. To allow this the `Query` type defined under `typeDefs` should be changed from:

```
  type Query {
    status: Status    
  }
```

To 

```
  type Query {
    status: Status    
    cpuDetails(cpuNumber: Int): CPU
  }
```

#### Add a cpuDetails resolver

The client is going to specify exactly which CPU they are interested in by specifying the `cpuNumber` parameter. GraphQL will pass this value to the resolver when executing it. As detailed in the [Apollo documentation](http://dev.apollodata.com/tools/graphql-tools/resolvers.html#Resolver-function-signature) every resolver accepts four positional arguments: 

```javascript
fieldName(obj, args, context, info) { result }
```

You can read about all of the arguments on the [official documentation](http://dev.apollodata.com/tools/graphql-tools/resolvers.html#Resolver-function-signature), the one we are interested here is `args`.  

> args: An object with the arguments passed into the field in the query. For example, if the field was called with author(name: "Ada"), the args object would be: { "name": "Ada" }.

In our case we have defined the parameter as `cpuNumber`. Therefore we can use `args.cpuNumber` to obtain the requested CPU\core

Complete the `cpuDetails` resolver below, using `args.cpuNumber` to return the requested object from `os.cpus()`.

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => // complete this resolver function
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  }
}
```



#### Add a CPU resolver

The `cpuDetails` resolver uses `os.cpus()` to return an object that represents the required CPU\core.

The type definition for that resolver is `cpuDetails(cpuNumber: Int): CPU`

Therefore the GraphQL engine knows it needs to resolve that object to an object that conforms to the `CPU` type. In order to do this it looks for relevant resolvers. The `CPU.model` resolver is completed below. Add that and the `CPU.speed` resolver to your code.

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => // complete this resolver function, from previous section 
  },
  Status: {
    code: (obj) => obj.code,
    message: (obj) => obj.msg,
    lastUpdated: () => new Date().toString()
  },
  CPU: {
    model: (cpu) => cpu.model,
    speed: (cpu) => // complete this resolver function
  }
}
```

There will be more on the execution path in a later section. 

**Verification**

Use GrpahiQL to verify that this new endpoint is working. Note, you will need to use a named parameter to specify the `cpuNumber`.


### Checkpoint

The solution can be found on branch 06-parameters-in-queries-solution