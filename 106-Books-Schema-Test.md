In a previous section we tested against the express app. In this section we peel back a layer and write a test against the actual schema. In oder to do this we would need to expose the schema. We can achieve this by extracting the schema into a new file (`schema.js`) and importing it in `app.js`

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

App is reduced to

```javascript
// ./src/app.js 

const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express')
const schema = require('./schema.js')

const app = express()

app.use('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema }))

module.exports = app
```

#### Verification

Ensure that only 1 test is failing (booksIntegrationTests.js)


### Testing the schema

Next we write a test interacting directly against the schema object

```javascript
// ./src/booksSchemaTests.js
jest.mock('axios')

const { graphql } = require('graphql')
const schema = require('../schema')

describe('Books schema', () => {
    test('It should respond with a list of all the books', async () => {
        const query = '{ books { name, isbn } }'
        const result = await graphql(schema, query)
        const books = result.data.books
        expect(books.length).toBe(10)
        expect(books[0].name).toBe("A Game of Thrones")
        expect(books[0].isbn).toBe("978-0553103540")      
        expect(books[2].name).toBe("A Storm of Swords")
        expect(books[9].isbn).toBe("978-0345537263")            
    });
 });
```

#### Verification

Run all the tests, and you should have 2 failing tests

#### Checkpoint

To get the solution to this section checkout 106-books-schema-test


