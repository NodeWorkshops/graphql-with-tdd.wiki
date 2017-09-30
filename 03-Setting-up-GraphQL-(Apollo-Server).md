GraphQL is a technical specification, which can be found here: https://facebook.github.io/graphql/

There are numerous implementations of this spec, and the implementation we will be using is called **Apollo Server**
* GitHub - https://github.com/apollographql/apollo-server
* Documentation - http://dev.apollodata.com/tools/index.html#Apollo-Server-amp-tools

It is worth reading the documentation page referenced above at some stage, it provides a good overview of all the Apollo tools. We will be using some of them later in the workshop. Here is a comparison between Apollo Server and Express-GraphQL - https://github.com/apollographql/apollo-server#comparison-with-express-graphql


We need to install the following packages, graphql, apollo-server-express, graphql-tools, body-parser
```
npm install --save graphql apollo-server-express graphql-tools body-parser

```

Once those packages are installed, edit `./src/server.js` to look as follows:

```javascript
const express = require('express')
const bodyparser = require('body-parser') 
const { graphqlExpress } = require('apollo-server-express') // this is using Object destructuring -  https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment
// the line is above is the same as: const graphqlExpress = require('apollo-server-express').graphqlExpress

const PORT = 3000

const app = express()

const graphQLSchema = // todo

app.get('/status', (req, res) => res.send('Express status: OK'))
app.use('/graphql', bodyParser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```

This sets up Apollo Server as express middle-ware. The Apollo Server will handle all `POST` requests to `/graphql`. We will will look at this code in more detail later, for now we just want to get a running example up. We can't use this endpoint yet as we are missing a schema - which is needed by any GraphQL server.

In this section we will create a minimal schema to manually test the GraphQL setup. First we create the types and the resolvers in `./src/server.js`

```javascript
const express = require('express')
const bodyparser = require('body-parser')
const { graphqlExpress } = require('apollo-server-express')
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
app.use('/graphql', bodyparser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```

**Verification**

Before diving deeper, let's test this to see if it works. We need to make a `POST` request, which means it is easier to test this in Postman or curl. We will use Postman - https://www.getpostman.com/

Configure postman to do a `POST` to `http://localhost:3000/graphql`

Under the body tab, choose `raw` and `JSON (application/json)`

Within the body text box enter the following JSON:

```json
{
	"query": "query  { status }"
}
```

Click `Send`, and scroll down to the bottom to see the response, which should look like this:

```json
{
    "data": {
        "status": "GrpahQL status: OK"
    }
}
```

Refer to this [StackOverflow response](https://stackoverflow.com/a/46367177/259477) to learn more about the shape of this request.

## What have I done?

In this section we configured a GrpahQL server - this was the Apollo Server implementation. In the Apollo server the schema is defined by defining `types` and related `resolver` functions. These are combined by `makeExecutableSchema` to create a GraphQL schema which Apollo Server (graphqlExpress) can use. We will dig a bit deeper into `types` and `resolver` functions in later sections.  





If you have had any trouble getting this working, feel free to switch to branch: 03-configure-apollo-server-solution
```
git checkout 03-configure-apollo-server-solution
```




