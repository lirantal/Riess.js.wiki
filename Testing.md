# Testing

The testing stack has seen the following changes in terms of technology tools from the original MEAN.JS 1 repository:

| MEAN.JS 1 | Riess.js 
| --- | --- |
| Mocha Test Runner | Ava Test Runner
| Should.js Assertion | Ava built-in Assertion
| `Supertest` as REST client | `Request` as REST client

Important enhancements 

* With MEAN.JS 1 there was no distinction between the type of tests, however in Riess.js tests are separated into unit, integration and e2e testing and allow to run one or the other, and also set them up and run them differently if that is required.

* Where MEAN.JS 1 used `Superagent` and `Supertest` to wrap up `ExpressJS` on an ephemeral port, Riess.js spins up a real server for integration tests. This allows to de-couple the actual server from the test runner server if required for future scalability requirements.

## Tooling Pre-requisite

Install the Ava globally:

```sh
yarn global add ava
```

## Unit Testing

## Integration Testing

Run integration tests using:

```sh
npm run gulp test:integration
```

## End to End Testing