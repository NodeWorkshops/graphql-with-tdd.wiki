GraphQL is a technical specification, which can be found here: https://facebook.github.io/graphql/

There are numerous implementations of this spec, and the implementation we will be using is called **Apollo Server**
GitHub - https://github.com/apollographql/apollo-server
Documentation - http://dev.apollodata.com/tools/index.html#Apollo-Server-amp-tools

It is worth reading the documentation page referenced above at some stage, it provides a good overview of all the Apollo tools. We will be using some of them later in the workshop. Here is a comparison between Apollo Server and Express-GraphQL - https://github.com/apollographql/apollo-server#comparison-with-express-graphql


We need to install the following packages, graphql, apollo-server-express, graphql-tools, body-parser
```
npm install --save graphql apollo-server-express graphql-tools body-parser

```

Once those packages are installed, edit `server.js` to look as follows:

```javascript
const express = require('express')
const bodyparser = require('body-parser')
const graphqlExpress = require('apollo-server-express')


const PORT = 3000

const app = express()

const graphQLSchema = // todo

app.get('/status', (req, res) => res.send('Express status: OK'))
app.use('/graphql', bodyParser.json(), graphqlExpress({ schema: graphQLSchema }))

console.log(`Express running on ${PORT}`)
app.listen(PORT)
```






