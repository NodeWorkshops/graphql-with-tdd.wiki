In case you are feeling a bit lost. Our goal is to retrieve all the books found within this REST endpoint - https://anapioficeandfire.com/api/books

We have written tests at various layers and now we are going to implement the code to perform the action.

The first step is to update the schema. Within `typeDefs` add a new type for the query and for book. 

```javascript
// ./src/schema.js

const typeDefs = `
type Query {
  status: String,
  books: [Book]   
}
type Book {
    url: String
    name: String
    isbn: String
    mediaType: String
    released: String
}
`
```

Next up we add the resolver

```javascript
// ./src/resolvers.js
const axios = require('axios')

const resolvers = {
    Query: {
        status: () => "GrpahQL status: OK",
        books: () =>  axios.get('https://anapioficeandfire.com/api/books').then((res) => res.data)
    }
}


module.exports = resolvers
```
We don't need `Book` resolvers as all of them are implicit. 

What is interesting about the `Query.books` resolver is that it returns a promise. The GrpahQL engine is smart enough to wait for the promise to be resolved, it well then take the resolved data and continue down the usual GrpahQL execution path.

#### Verification

Run all 4 tests, and they should all should pass!!!!

# Checkpoint

To the get the solution checkout 108-fetching-data-from-rest-solution