One of the key benefits of GraphQL is the tooling. GraphiQL is great example of this, it is an example of the rich tools a defined schema enables. Officially GraphiQL is a graphical interactive in-browser GraphQL IDE - https://github.com/graphql/graphiql


To use GraphiQL within Apollo Server we need use `graphiqlExpress` from `apollo-server-express` and configure it as middleware.

The key lines are marked with: // <--- take note
The changes are highlighted here: https://github.com/NodeWorkshops/graphql-with-tdd/commit/fa80a9989e9adf99ef250941a53bccae5ef19665#diff-e6a5b42b2f7a26c840607370aed5301a

./src/server.js 

```javascript 
const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress, graphiqlExpress } = require('apollo-server-express') // <--- take note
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

app.use('/graphiql', graphiqlExpress({ endpointURL: '/graphql' })); // <--- take note
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```


**Verification**

To test this, open your browser and go to: http://localhost:3000/graphiql

In the left column type the following:
```
{
  status
}
```
You might notice the type assistance. 

Run the query by pressing the `play` button and the result will appear on the right.

If you want to grab the solution for this section change to branch: ``git checkout 04-configure-graphiql-solution``
