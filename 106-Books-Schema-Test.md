In the previous section we tested agains the express app. In this section we peal back a layer and write a test against the actual schema. 

In oder to do this we would need to expose the schema. We can achieve this by extracting the schema into a new file (`schema.js`) and importing it in `app.js`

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


