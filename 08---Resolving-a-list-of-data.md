In this section we will create a new query that allows clients to get the details of all CPUs\core. 

#### Add the `cpuList` Query type

Let's start by updating the `Query` type within `typeDefs`. This new entry point should return a list of `CPU` types. This is denoted by the square brackets

```javascript
  type Query {
    status: Status    
    cpuDetails(cpuNumber: Int): CPU
    cpuList: [CPU]
  }
```

#### Add the `cpuList` resolver

Next add the matching `cpuList` resolver. This should return all the objects returned from `os.cpus()`.

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => os.cpus()[args.cpuNumber],
    cpuList: () =>  // add the missing resolver
  },
...
...
...
```

GraphQL takes the list of objects returned by `os.cpus()` and resolves them one at a time, in a similar way to how it handled the individual result from `cpuDetails`. 

#### Verification 

Use GraphiQL to test this new query. 

### Checkpoint

The solution can be found on branch 08-lists

