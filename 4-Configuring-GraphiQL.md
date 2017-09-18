One of the key benefits of GrpahQL is the tooling. GraphiQL is great example of this, it is an example of the rich tools a defined schema enables. Officially GraphiQL is a graphical interactive in-browser GraphQL IDE - https://github.com/graphql/graphiql


To use GraphiQL within Apollo Server we need use `graphiqlExpress` from `apollo-server-express` and configure it as middleware.

./src/server.js - The key lines are 3 and 30

```javascript 
const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express')
const { makeExecutableSchema } = require('graphql-tools')


const PORT = 3000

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
  resolvers,
});

app.get('/status', (req, res) => res.send('Express status: OK'))

app.use('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```


