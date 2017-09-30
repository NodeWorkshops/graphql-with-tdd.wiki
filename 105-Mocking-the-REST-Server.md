Given that 'An API of Ice And Fire' is an external endpoint, it is _probably_ a good idea to mock it. This will allow us to run the tests without actually calling out to the real service.

Jest allows us to mock functions in a similar way to Sinon. See this for more details - http://facebook.github.io/jest/docs/en/mock-functions.html#content

While that is perfectly fine to use, Jest gives us an alternative known as manual mocks - http://facebook.github.io/jest/docs/en/manual-mocks.html#content   

> Manual mocks are used to stub out functionality with mock data. For example, instead of accessing a remote resource like a website or a database, you might want to create a manual mock that allows you to use fake data. This ensures your tests will be fast and not flaky.

This seems like a good fit for us and we will take this approach in this example. We will mock the library function that we will use to fetch data from the API.

We will be using the popular library *Axios* to make the HTTP requests. Let's install that now

```
npm install --save axios
``` 

To implement a manual mock on jest, we need to create a `__mocks__` folder. As we will be mocking a node module, this `__mocks__` folder must be adjacent to the `node_modules` folder. 

Add the following

```javascript
// ./__mocks__/axios.js
const books = require('../__mockData__/books')
const axios = jest.genMockFromModule('axios')

axios.get = (url) => Promise.resolve({ data: books })

module.exports = axios
```

Next add a new folder called `__mockData__` adjacent to node_modules. Using your browser go to `https://anapioficeandfire.com/api/books` and copy the response to a new file - `__mockData__/books.json` 

```
[{"url":"https://anapioficeandfire.com/api/books/1","name":"A Game of Thrones","isbn":"978-0553103540","authors":["George R. R. Martin"],"numberOfPages":694,"publisher":"Bantam Books","country":"United States","mediaType":"Hardcover","released":"1996-08-01T00:00:00","characters":["https://anapioficeandfire.com/api/characters/2","https://anapioficeandfire.com/api/characters/12",
...
...
...
```

Finally add the following to booksIntegrationTests

```javascript
// ./src/booksIntegrationTests.js
jest.mock('axios')

const request = require('supertest')
...
...
...
```

Now when we start using axios we will use the mock instead of the real library.

Here is an important note from the Jest documentation 

> When a manual mock exists for a given module, Jest's module system will use that module when explicitly calling jest.mock('moduleName'). However, manual mocks will take precedence over node modules even if jest.mock('moduleName') is not called. To opt out of this behavior you will need to explicitly call jest.unmock('moduleName') in tests that should use the actual module implementation.

Refer to the [official docs](https://facebook.github.io/jest/docs/en/manual-mocks.html#content) to see how to make the manual mocks more flexible. 

#### Checkpoint

To get the solution to this section go checkout 105-mocking-rest-api-solution