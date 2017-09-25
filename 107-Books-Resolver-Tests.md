First we tests from the level of the express app, then we wrote a test from the level of the schema, now we will write a test at the resolver level. In order to test the resolvers, we will need to expose them - in other words we need to refactor them into their own file and export them.

Currently we have

```javascript
// ./src/schema.js
const { makeExecutableSchema } = require('graphql-tools')


const typeDefs = `
type Query {
  status: String   
}
`

const resolvers = {
    Query: {
        status: () => "GrpahQL status: OK"
    }
}

module.exports =  makeExecutableSchema({ typeDefs, resolvers })
```

Let's refactor the resolvers into their own file

```javascript
// ./src/resolvers.js

const resolvers = {
    Query: {
        status: () => "GrpahQL status: OK"
    }
}


module.exports = resolvers
```

Then update schema.js to

```javascript
// ./src/schema.js
const { makeExecutableSchema } = require('graphql-tools')
const resolvers = require('./resolvers')

const typeDefs = `
type Query {
  status: String   
}
`

module.exports =  makeExecutableSchema({ typeDefs, resolvers })
```

Now we can write a test specifically targeting the resolver (which have not written yet)

```javascript
// ./src/__tests__/booksSchemaTests.js
jest.mock('axios')

const { Query, Book } = require('../resolvers');

describe('resolvers - Query.books', () => {
    test('It should respond with the books', async () => {
        const books = await Query.books()
        expect(books.length).toBe(10)
        expect(books[0].name).toBe("A Game of Thrones")
        expect(books[0].isbn).toBe("978-0553103540")      
        expect(books[2].name).toBe("A Storm of Swords")
        expect(books[9].isbn).toBe("978-0345537263")                    
    });
 });

```

Resolvers for `Book` are trivial, so we will not implement them and they cannot be directly tested. 

#### Verification

At this point you should have 3 tests failing

#### Checkpoint

Get the solution up to here by checking out 

 