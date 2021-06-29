# API Documentation

## Gateway

Gateway acts as a router for all GraphQL requests.

[Apollo Documentation/Gateway](https://www.apollographql.com/docs/federation/gateway/)

### Notes

All APIs have to be running before starting the gateway, as it fetches the schemas from all of the services listed in the [`serviceList`](https://github.com/Ohtu-KSDeitti/gateway/blob/main/src/index.js#L10). If you change any of the API schemas, the gateway must be restarted in order to update fetched schemas.

### Gateway .env file structure

Gateway environment variables file `.env` has the following structure:

```[env]
PORT=<port>
USER_API=<user-api-address>
IMAGE_API=<image-api-address>
```

### Gateway functionality

Gateway uses `ApolloServer` with `ApolloGateway`. Gateway is listening incoming queries at `localhost:PORT` (`PORT` is defined at `.env`) and ApolloGateway fetches GraphQL schemas from designated servers listed in the [`serviceList`](https://github.com/Ohtu-KSDeitti/gateway/blob/main/src/index.js#L10).

`serviceList` is defined as:

```[js]
serviceList: [
    { name: 'user-api', url: process.env.USER_API },
    { name: 'image-api', url: process.env.IMAGE_API },
  ]
```

The [`buildService`](https://github.com/Ohtu-KSDeitti/gateway/blob/main/src/index.js#L14) function is responsible for forwarding all of the requests with an `authorization` header. Correct authorization code is required for making queries from APIs.

ApolloServer has a logger function, that is only activated in development mode. See [`requestDidStart`](https://github.com/Ohtu-KSDeitti/gateway/blob/main/src/index.js#L38) for details.

### Gateway testing

Currently gateway has no tests implemented, as its function is limited to routing requests.

## User-api

User-api is responsible for all user related database transactions.

### User-api .env file structure

User-api environment variables file `.env` has the following structure:

```[env]
PORT=<port>
AWS_ACCESS_KEY_ID=<aws_accesss_key>
AWS_SECRET_KEY=<aws_secret_key>
AWS_REGION=<aws_region>
TABLE=<aws_dynamodb_tablename>
TABLE_DEV=<aws_dynamodb_tablename>
SECRET_KEY=<random string with 32 chars>
```

### User-api functionality

User-api uses `ApolloServer` with `ApolloFederation`.[Apollo Federation](https://www.apollographql.com/docs/federation/) makes it possible to implement a single data graph across multiple services via gateway. User-api is listening its specific GraphQL queries at `localhost:PORT` (`PORT` is defined at `.env`) which are routed from the [Gateway](#gateway).

For DynamoDB transactions User-api uses AWS DynamoDB Client via [aws-sdk](https://aws.amazon.com/sdk-for-javascript/) and AWS credentials (specified in `.env`).

### User-api permissions

Token is generated for each logged user which is used to grant permissions for different queries and mutations. Token is returned to frontend and is attached to each query header, to ensure the validity of given request. Validity check is maintained via [`permissions`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/src/permissions/index.js#L11) that uses  [`graphql-shield`](https://www.npmjs.com/package/graphql-shield) module. See [`permissions`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/src/permissions/index.js#L11) for more details.

### User-api types/schema

- [User-api types](https://github.com/Ohtu-KSDeitti/user-api/blob/main/src/models/userTypes.js)
- [User-api resolvers](https://github.com/Ohtu-KSDeitti/user-api/blob/main/src/models/userResolvers.js)
- [User-api resolver functions](https://github.com/Ohtu-KSDeitti/user-api/blob/main/src/models/users.js)

### User-api testing

User api has 48 tests and 81\% coverage. Unit tests were done with Jest and Jest Dynalite.

#### Jest Dynalite

[Jest Dynalite](https://www.npmjs.com/package/jest-dynalite) mocks DynamoDB by creating a DynamoDB instance into memory. Then testing can be done by using [`queries`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/tests/setup/queries.js) via [`createTestClient`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/tests/addUser.test.js#L14) from [`apollo-server-testing`](https://www.npmjs.com/package/apollo-server-testing) module.

See testing configurations [`jest-dynalite-config.js`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/jest-dynalite-config.js), [`setupBeforeEnv.js`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/tests/setup/setupBeforeEnv.js) and [`setupAfterEnv.js`](https://github.com/Ohtu-KSDeitti/user-api/blob/main/tests/setup/setupAfterEnv.js) for more details.

## Image-api

Image-api is responsible for all user image related database transactions.

### Image-api .env file structure

Image-api environment variables file `.env` has the following structure:

```[env]
PORT=<port>
AWS_ACCESS_KEY_ID=<aws_accesss_key>
AWS_SECRET_KEY=<aws_secret_key>
AWS_REGION=<aws_region>
AWS_BUCKET=<aws_s3_bucket_name>
TABLE=<aws_dynamodb_tablename>
TABLE_DEV=<aws_dynamodb_tablename>
SECRET_KEY=<random string with 32 chars>
```

### Image-api functionality

Image-api uses `ApolloServer` with `ApolloFederation`.[Apollo Federation](https://www.apollographql.com/docs/federation/) makes it possible to implement a single data graph across multiple services via gateway. User-api is listening its specific GraphQL queries at `localhost:PORT` (`PORT` is defined at `.env`) which are routed from the [Gateway](#gateway).

For DynamoDB transactions Image-api uses AWS DynamoDB Client via [aws-sdk](https://aws.amazon.com/sdk-for-javascript/) and AWS credentials (specified in `.env`). Frontend receives a signed S3 url as the query response, which can be used to upload an image to the specified S3 Bucket (`AWS_BUCKET` defined in `.env`). See [`s3.js`](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/utils/s3.js) for more details.

### Image-api permissions

Validity check is maintained via [`permissions`](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/permissions/index.js#L11) that uses  [`graphql-shield`](https://www.npmjs.com/package/graphql-shield) module. See [`permissions`](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/permissions/index.js#L11) for more details.

### Image-api types/schema

- [Image-api types](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/models/typeDefs.js)
- [Image-api resolvers](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/models/resolvers.js)
- [Image-api resolver functions](https://github.com/Ohtu-KSDeitti/image-api/blob/main/src/models/images.js)

### Image-api testing

Currently Image-api has no tests implemented.
