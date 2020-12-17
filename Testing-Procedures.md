Our team uses [Cypress](https://www.cypress.io/) as our UI and Integration Testing Framework and [Mocha](https://mochajs.org/) as our Unit Testing Framework.
Since we are creating a chrome extension, there were specific changes we had to make to our testing procedures

# Writing Tests
### Cypress 
* Write tests within the `cypress/integration/chrome_tests` folder
* For tests that require a path through storage, make sure to enable a "runtest" route by setting that variable within the `window.localStorage` and any other related variables.
* Feel free to refer to `cypress/integration/chrome_tests/main_page_tests.js` as an example.
### Mocha
* Write tests within the `test` folder
* For tests that require a path through storage, make sure to enable a "mochatest" route by setting that variable within the `window.localStorage` and any other related variables.
* For tests that require other packages, you can add them to the file `code/mocha_test/testHelper.js`.
* Feel free to refer to `test/storage_test.js` as an example.

# Running Tests
### Cypress
1. Within the TwoTenInc folder, run `npx serve`. This should create a server to run the application on http://localhost:5000
2. In a separate process/terminal, within the TwoTenInc folder, run `./node_modules/.bin/cypress open`. This should begin Cypress.
3. Within Cypress, choose the test file you want to run!
### Mocha
1. Within the TwoTenInc folder, run `npm run mochatest path_to_folder_or_file_to_test`. This will run the tests for the specified files!

# Automated Tests
### Cypress
1. In each test file, make sure to include test that fails at the end of file if you want a screenshot of results.
2. In package.json, change the path `cypress/integration/chrome_tests/*` for **cy:run** to a desired testing file or folder.
3. On the command line, go to the extension folder
4. Run `npm run cy:run` to run headless test. 
### Mocha
1. In package.json, add a path for **mochatest** to a desired testing file or folder (by default it is set to the `test` folder).
3. On the command line, go to the extension folder
4. Run `npm run mochatest` to run all tests. 
### Automate Both Tests
1. Simply run `npm run test`, and the mocha tests specified by **mochatest** and cypress tests specified by **cy:run** will all be run.

## Having Issues?
* Try running `npm install` to make sure you have all the dependencies.