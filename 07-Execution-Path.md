In this section we take a closer look at the execution path. In GrpahQL the flow of execution is determined by the type definitions, the actual execution occurs in resolvers. [graphql.org](http://graphql.org/learn/execution/) attempts to explain the execution:

> You can think of each field in a GraphQL query as a function or method of the previous type which returns the next type. In fact, this is exactly how GraphQL works. Each field on each type is backed by a function called the resolver which is provided by the GraphQL server developer. When a field is executed, the corresponding resolver is called to produce the next value.

> If a field produces a scalar value like a string or number, then the execution completes. However if a field produces an object value then the query will contain another selection of fields which apply to that object. This continues until scalar values are reached. GraphQL queries always end at scalar values.

Don't be concerned if this confused you, we will use examples to try to gain a deeper understanding of the flow. 

At the moment we have a query defined as `cpuDetails(cpuNumber: Int): CPU`. When a query is received, the matching resolver for that is called (think of the resolver as the _void main_ entry point). 

```javascript
cpuDetails: (obj, args) => os.cpus()[args.cpuNumber]
```

In this case, an object is returned from the `cpuDetails` resolver. According to the schema, this object needs to be resolved to a `CPU` type. GraphQL then calls the relevant resolvers. Each of these resolvers are called, and passed in the object that was returned by `cpuDetails`. 



