# Installation instructions

## Development and local use 

In order to run this project locally, you need to have `git` and `node` installed. This project was made using node version 17 so we don't recommend using anything older than that.

## Yarn package manager 

If you don't have yarn installed (this can be tested with `yarn` from the root) you can install yarn globally using a command

`npm install --global yarn`

After installing yarn package manager and creating a appropriate .env file, you need to install the project's dependencies using yarn. You are able to do this by going to `frontend_ksd` root of the repository and using command 

`yarn`

To optimize build use

`yarn build`

## Running yarn commands

### Start application

You are able to the Front End side with the command

`yarn start`

### Tests

To run _jest tests_ use command

`yarn test`

To use test environment for cypress tests use command

`yarn run start:test

After this you have mocked GraphQL Apollo Provider running. Then run

`yarn run cypress:open`

Then there will be automatically opening chrome window for testing client

### Code quality

For the quality maintenance this software is using Eslint. Front End is using Airbnb rules, Google for Back End. To check that the producted code is by the book, run command

`yarn lint` 






