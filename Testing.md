# Testing

The application is tested with unit tests and integration tests. Microservices are tested mainly with unit tests and client side is tested mostly with integration tests and few unit tests.  

## Commands

Unit tests: `yarn test`
Cypress tests: open Cypress console: `yarn run cypress:open`, open browser: `yarn start:test`

## Microservices

The structure of microservice tests are built to use dynamoDB to test different queries and resolvers. Unit tests are created with Jest. 

## Front End

The structure of Front End is to test queries and mutations by mocking the client. This is done by creating mock queries and mutations to `configs/mocks.js` file and using _MockedProvider_ as test environment. Then integration tests are ran by Cypress, simulating queries and mutations sent by the mocked client. 

## Code coverage

Code coverage can be read from the main page of the app, it contains coverage from the Jest tests. CI-pipeline is pushing Jest-tests to the _Codecov_ that is passing the code coverage to the codecov-badge located in the frontend_ksd every time the main branch gets new changes to the app. 
