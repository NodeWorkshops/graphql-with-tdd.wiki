In this section we take a closer look at the execution path. In GrpahQL the flow of execution is determined by the type definitions, the actual execution occurs in resolvers. [graphql.org](http://graphql.org/learn/execution/) attempts to explain the execution:

> You can think of each field in a GraphQL query as a function or method of the previous type which returns the next type. In fact, this is exactly how GraphQL works. Each field on each type is backed by a function called the resolver which is provided by the GraphQL server developer. When a field is executed, the corresponding resolver is called to produce the next value.

> If a field produces a scalar value like a string or number, then the execution completes. However if a field produces an object value then the query will contain another selection of fields which apply to that object. This continues until scalar values are reached. GraphQL queries always end at scalar values.

Don't be concerned if this confused you, we will use examples to try to gain a deeper understanding of the flow. 

At the moment we have a query defined as `cpuDetails(cpuNumber: Int): CPU`. When a query is received, the matching resolver for that is called (think of the resolver as the _void main_ entry point). 

```javascript
cpuDetails: (obj, args) => os.cpus()[args.cpuNumber]
```

In this case, an object is returned from the `cpuDetails` resolver. According to the schema, this object needs to be resolved to a `CPU` type. GraphQL then calls the relevant resolvers. Each of these resolvers are called, and passed in the object that was returned by `cpuDetails`. 

```javascript
  CPU: {
    model: (cpu) => cpu.model,
    speed: (cpu) => cpu.speed
  }
```

In this case, the `cpu` variable will be what ever was returned from `cpuDetails`. This is a kind of parent child relationship between a query and a type. This relationship also exists between types. We will see an example of that next.

### Exercise - Returning times for a CPU\core

In this section we will also returns the `times` as shown here: https://nodejs.org/docs/latest/api/os.html#os_os_cpus

#### Define a Times Type

Under `typeDefs`, define a type that has properties for each of the time entries. These include user, nice, sys, idle, irq.

#### Add a Times field to the CPU type

Add a times field to the the CPU type e.g.

```
  type CPU {
    model: String
    speed: Int
    times: Times
  }
```
 
#### Add the resolvers

Firstly we need to add a resolver under the CPU key, to _help_ GraphQL resolve the `times` value

```javascript
const resolvers = {
...
...
...
  CPU: {
    model: (cpu) => cpu.model,
    speed: (cpu) => cpu.speed,
    times: (cpu) => cpu.times
  }
...
...
...
```

In the `CPU` type definition `times` is defined as being of type `Times`. This is a non-scalar type, therefore GrpahQL will look for the relevant resolvers for the `Times` type. Those resolvers will be called with whatever object was returned from the `CPU.times` resolver defined above.

Add the resolvers for the `Times` type:

```javascript
const resolvers = {
  Query: {
    status: () => ({ code: 200, msg: "OK" }),
    cpuDetails: (obj, args) => os.cpus()[args.cpuNumber]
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
    user: (times) => times.nice,
    user: (times) => times.sys,
    user: (times) => times.idle,
    user: (times) => times.irq
  }
}
```

#### Verification

Use GrpahiQL to verify that this new endpoint is working.

#### Checkpoint

The solution can be found on branch 07-execution-path



