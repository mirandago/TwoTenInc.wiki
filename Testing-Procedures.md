Our team uses [Cypress](https://www.cypress.io/) as our JavaScript Testing Framework.
Since we are creating a chrome extension, there were specific changes we had to make to our testing procedures

# Writing Tests
* Write tests within the `cypress/integration/chrome_tests` folder
* For tests that require a path through storage, make sure to enable a "runTests" route by setting that variable within the `window.localStorage` and any other related variables.
* Feel free to refer to `cypress/integration/chrome_tests/awful_counter_tests.js` as an example.

# Running Tests
1. Within the TwoTwnInc folder, run `npx serve`. This should create a server to run the application on http://localhost:5000
2. In a separate process/terminal, within the TwoTenInc folder, run `./node_modules/.bin/cypress open`. This should begin Cypress.
3. Within Cypress, choose the test file you want to run!