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

The client is going to specify exactly which CPU they are interested in by specifying the `cpuNumber` parameter. GraphQL will pass this value to the resolver when executing it.  


# Exercises

#### Exercise 6.1 Add a new query which returns the host name of the server

The goal of this exercise is to create a new query that will allow is to query the servers name.

Node gives us a way to obtain the host name of the server - https://nodejs.org/docs/latest/api/os.html#os_os_hostname

To use this you need to require it near the top of `./src/server`: `const os = require('os')`. Then you can use all the functions of `os`.

To create a new query we need to define this in the `typeDefs`. Don't create a second query, add it to the existing `Query`. This could look like this:

const typeDefs = `
  type Status {
    code: Int
    message: String   
    lastUpdated: String 
  }

  type Query {
    status: Status,
    serverDetails: Server    
  }
`

Next we need to define a type for `Server`. This only needs a definition for the `hostName`.

Once this is done, add the resolvers. Add a resolver named `serverDetails` as a sibling of `status`. Make sure this resolver returns an object (not undefined or null). 

You may choose to implement this resolver in one of these ways:

```javascript
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    serverDetails: () => os
  },
```
or 

```javascript
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    serverDetails: () => ({ hostName: os.hostname })
  },
```
Implement the `Server` resolver if required. 

Verify that the new endpoint is working as expected in GrpahiQL.

TODO: Use diagrams to explain these sections 
Note the chain of execution:

1. The client makes a request
2. The `serverDetails` resolver was called, and it returned an object
3. The `Server` resolvers are called (even if they are not explicitly defined)
3.1 The `Server` resolvers are passed the object returned by the parent `serverDetails` resolver
4. There are not more non-scalar values to resolve, so the request is sent back to the client

#### Exercise 7.2 Update the 'server details' query to return operating system type

`os.type` will provide this information - https://nodejs.org/docs/latest/api/os.html#os_os_type

This should be another property on the `Server` type.

The chain of execution here is the same as in 7.1.

#### Exercise 7.3 Update the 'server details' query to return details of the first CPU\core installed on the server

Edit he query so that it can also return details of the first CPU\core returned by `os.cpus()` - https://nodejs.org/docs/latest/api/os.html#os_os_cpus

The details we are interested in are `model` and `speed`.

To achieve this, define a new type `CPU` (or what ever you prefer to name it). It should contain two properties for the `model` and `speed`.

Modify the code so that these details of the first CPU\core are provided. 

Note the chain of execution:

1. The client makes a request
2. The `serverDetails` resolver was called, and it returned an object
3. The `Server` resolvers are called (even if they are not explicitly defined)
3.1 The `Server` resolvers are passed the object returned by the parent `serverDetails` resolver
4. The `CPU` field is a non-scalar field, therefore its resolvers are called
4.1 The value received by the `CPU` resolvers depends on what was returned by the `CPU` resolver defined in `Server`resolvers 

4. There are not more non-scalar values to resolve, so the request is sent back to the client

An example GraphQL query is: 
```
{
  serverDetails {
    hostName
    osType
    CPU {
      model
      speed
    }
  }
}
```


#### Exercise 7.4 Update the 'server details' query to return details of ALL CPUs\cores installed on the server

In order to return all CPUs\cors we need change the `Server` type to have an array. Assuming you have the following `Server` type:

```
  type Server {
    hostName: String,
    osType: String,
    CPU: CPU
  }
```
  
Change it to:

```
  type Server {
    hostName: String,
    osType: String,
    CPUList: [CPU]
  }
```

Now make the relevant resolver return an array of CPUs\cores.


Compare your results to the following query and response:

GraphiQL request
```
{
  serverDetails {
    hostName
    osType
    CPUList {
      model
      speed
    }
  }
}
```
GraphiQL response

```json
{
  "data": {
    "serverDetails": {
      "hostName": "LWDL-DARYN0317",
      "osType": "Windows_NT",
      "CPUList": [
        {
          "model": "Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz",
          "speed": 2904
        },
        {
          "model": "Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz",
          "speed": 2904
        },
        {
          "model": "Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz",
          "speed": 2904
        },
        {
          "model": "Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz",
          "speed": 2904
        }
      ]
    }
  }
}
```

#### Exercise 7.5 Update the 'server details' query to return the times of all of the CPUs\cores installed on the server

An example of the times are shown here: https://nodejs.org/docs/latest/api/os.html#os_os_cpus

They are user, nice, sys etc.

This example is a bit different to the others, as the values can not be obtained by calling 'static' type methods. They are instance properties of the related CPU\core. This will show us how data is passed down from one resolver to the next.

1. Define a `Times` type, with properties for user, nice, sys etc.
2. Define a property on the CPU type named `times` which is of type `Times`
3. Verify that the `Server` resolver is returning a list of CPUs for the `CPUList` field
4. Add a key in `resolvers` for the `CPU` type if you don't already have one
5. In `resolvers.CPU` add a resolver for `times` - this resolver function takes an argument called 'cpuObj'
6. Make the resolver from step 5 return the `times` object e.g. `cpuObj.times`
7. Verify that this is working in GrpahiQL


### checkpoint

The solution can be found on branch 07-more-on-types-and-resolvers