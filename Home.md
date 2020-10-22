# Seed Connector

[![npm](https://img.shields.io/npm/l/awilix.svg?maxAge=1000)](https://git.4all.com/quiq/poc/connector-seed/master/LICENSE.md)
[![JavaScript Style Guide](https://img.shields.io/badge/code%20style-standard-brightgreen.svg)](http://standardjs.com/)

This is the reference project for new services on quiq.<br>
The base project comes ready for use, so feel free to clone or fork the repo.<br>
For improvements, create a new branch from develop, eg. feat/new-awesome and then open a Merge Request and send to review.

> We use Domain Driven Design and Dependecy injection based on the joshuaalpuerto node-ddd-boilerplate with Awilix.

You could find more info about these projects bellow
> [Awilix](https://github.com/jeffijoe/awilix#awilix)

> [Intro to Dependency Injection with Awilix](https://medium.com/@Jeffijoe/dependency-injection-in-node-js-2016-edition-f2a88efdd427)

> [DDD boilerplate](https://github.com/joshuaalpuerto/node-ddd-boilerplate)

# Get Started

- [Node.js seed connector](#seed-connector)
- [Get Started](#get-started)
- [Packages](#packages)
- [Installation](#installation)
- [Run](#run)
  - [Scripts](#scripts)
- [Api Docs](#docs)

# Packages

- [Node >= v12.18+ <12.19.0](http://nodejs.org/)
- [Express](https://npmjs.com/package/express)
- [Awilix](https://www.npmjs.com/package/awilix)
- [Joi](https://www.npmjs.com/package/joi)
- [aws-sdk](https://www.npmjs.com/package/aws-sdk)
- [Nodemon](https://www.npmjs.com/package/nodemon)
- [Axios](https://www.npmjs.com/package/axios)
- [Morgan](https://www.npmjs.com/package/morgan)
- [JEST](https://www.npmjs.com/package/jest) + [NYC](https://www.npmjs.com/package/nyc)
- [ESLint](https://www.npmjs.com/package/eslint)
- [Prettier](https://www.npmjs.com/package/prettier)


# Installation

Install only with `yarn`

```
yarn install
```

# Run

## Scripts

This boilerplate comes with a collection of npm scripts to make your life easier, you'll run them with `npm run <script name>`:

- `dev`: Run the application in development mode
- `start` Run the application in production mode (prefer not to do that in development)
- `test`: Run the test suite
- `test:unit`: Run only the unit tests
- `test:features`: Run only the features tests
- `test:coverage`: Run only the unit tests and generate code coverage for them, the output will be on `coverage` folder
- `lint`: Lint the codebase

# Docs
Docs (Swagger/OAS 3.0) are at `http://localhost:[PORT]/api/docs`

