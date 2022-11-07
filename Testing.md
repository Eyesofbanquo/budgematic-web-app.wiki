## Philosophy

The idea is that there should be tests and the code should be structured in a testable way. This may require using design patterns and/or SOLID principles but a precedent must be set.

## Layers

## Unit Tests

**Dependencies:** 
- [Mocha](https://mochajs.org) 
- [Chai](https://www.chaijs.com)

These tests will look to _only_ test single dependencies in the project. Tests should have a designated `sut` and each test should test only ONE thing.


## Integration Tests

**Dependencies:** 
- [Chai HTTP](https://www.chaijs.com/plugins/chai-http/)

These tests will test the server itself using mock data.

***

### Resources

[Building a project with TypeScript, Express, Mocha and Chai](https://dev.to/oliverjumpertz/building-a-project-with-typescript-express-mocha-and-chai-13fc)