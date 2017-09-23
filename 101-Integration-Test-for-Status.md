In this section we will write a basic integration test for the current status query. At the moment a GrpahiQL request of 

```
{
  status
}
``` 

Returns

```
{
  "data": {
    "status": "GrpahQL status: OK"
  }
}
```

In order to write a test for this we need to export the express app, so that we don't need to start the server when testing it. Therefore we will split-up the code in `./server.js`

Add the following

```javascript 
// ./src/app.js 

const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express')
const { makeExecutableSchema } = require('graphql-tools')

const app = express()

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

const graphQLSchema =  makeExecutableSchema({
 typeDefs,
 resolvers
});

app.get('/status', (req, res) => res.send({code: 200, message: 'Express status: OK'}))

app.use('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema: graphQLSchema }))

module.exports = app
```

Then update `./src/server.js` to 


```javascript
const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express')
const { makeExecutableSchema } = require('graphql-tools')
const app = require('./app')

const PORT = 3000



app.listen(PORT, () => console.log(`Express running on ${PORT}`))

```

Now we can create an integration test for the status query. Open `appTest.js`, remove the example test and add the following


```javascript
// ./src/appTest.js

const request = require('supertest')
const app = require('../app')

describe('Graphql status', () => {
    test('It should respond with a success message', async () => {
        const response = await request(app)
            .post('/graphql')
            .send({'query': 'query  { status }'})
        expect(response.statusCode).toBe(200)
        expect(response.body.data.status).toBe("GrpahQL status: OK")
    });
 });
 
```

#### Verification

Make sure that you have one test passing and no tests failing.

#### Checkpoint 

To get the solution to this section checkout: 101-integration-test-for-status-solution