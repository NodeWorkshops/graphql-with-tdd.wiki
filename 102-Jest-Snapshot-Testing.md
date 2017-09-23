In the last section we added the following test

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

In this case we only had one property to check on the body namely status. With larger payloads testing each property can become tedious. Jest has a feature called snapshot testing which can help in this situation. As the name implies, this entails taking a serialised snapshot of an object - in this case it will be the `response.body` object. On the first test run a snapshot is saved as a baseline. On future test runs, this baseline is used in the test assertion.

To learn more about snapshot testing read this: https://facebook.github.io/jest/docs/en/snapshot-testing.html#content

Nest we will update the test to use the snapshot mechanism

Change this
```javascript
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
To

```javascript
describe('Graphql status', () => {
    test('It should respond with a success message', async () => {
        const response = await request(app)
            .post('/graphql')
            .send({'query': 'query  { status }'})
        expect(response.statusCode).toBe(200)
        expect(response.body).toMatchSnapshot();
    });
 });
```

After saving the file, the test should run and pass.

#### Verification

You can find the snapshot save in `./src/__tests__/__snapshots__`

_Note:_ these snapshots should be checked in to Git

#### Checkpoint

To get a working version of this section checkout 102-snapshot-testing-solution 

