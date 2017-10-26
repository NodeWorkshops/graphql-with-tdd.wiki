In this section we will start moving towards test driven development. We will begin with a minimal setup. Change to branch 

```
100-test-configuration
```
_Note: do not switch to `100-test-configuration-solution` by mistake_

This is similar to the setup we had in section 04, with a simple status message being returned. Next up we need to install the required testing tools


```
npm install jest supertest superagent --save-dev
```

Update package.json to include the following test options under `scripts`, also add the jest configuration

```
  "scripts": {
    "dev": "nodemon ./src/server.js",
    "server": "node ./src/server.js",
    "test": "jest --coverage",
    "test:watch": "jest --watch --coverage"
 
  },
  "jest": {
    "collectCoverage": true,
    "coverageFormats": ["json", "html"]
  },
```

By default jest runs test files located in directories named `__tests__`. Note the double underscore on each side. On big projects it is recommended to nest these directories amongst the production code. While our example is not that big, we are going to follow that recommendation just to get some experience with that structure.

To verify that jest is installed and working the following folder
```
./src/__tests__
```
Within that folder create a file called `appTest.js` with the following content

```javascript
// ./src/__tests__/appTest.js

describe('Example test', () => {
   test('It should pass', async () => {
       expect(1).toBe(1)
   });
});

```

Run it with
```
npm run test:watch
```

#### Verification

You should see test results, indicating that 1 test passed.

There is also an HTML test coverage report at `./coverage/lcov-report/index.html`


#### Checkpoint

If you want to get the solution of this section checkout: 100-test-configuration-solution




