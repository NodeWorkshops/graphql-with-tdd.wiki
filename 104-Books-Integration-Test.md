In this section we will create an integration test for obtaining the the books from `https://anapioficeandfire.com/api/books`. We begin be adding the following file and test case:

```javascript
// ./src/booksIntegrationTests.js

const request = require('supertest')
const app = require('../app')

describe('Fetching books', () => {
    test('It should respond with a list of all the books', async () => {
        const response = await request(app)
            .post('/graphql')
            .send({'query': 'query  { books { name } }'})
        expect(response.statusCode).toBe(200)
        expect(response.body.data.books.length).toBe(10)
    });
 });
 
```

This should fail at this stage. This is a high level integration test, it is a type of sanity check to make sure the endpoint is serving the data. We will write a more thorough test when we flesh out the schema. Next up we cover mocking in Jest. 

#### Checkpoint

To get the latest code base checkout 104-books-integration-test-solution