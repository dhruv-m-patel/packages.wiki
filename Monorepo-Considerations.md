### Best Practices

As best practices, following considerations were made while creating this monorepo:

- Code conventions should be enforced consistently across the projects
- Enforce tests from the ground-up on all projects, whether a service or a web app or a package
- Continuous integration should be able to run all verifications acorss each package contained in monorepo
- While conventions are enforced, the individual packages should still be able to make overrides as needed

To meet the above expectations, following was done:

- Code formatting is enforced from the root of the monorepo using prettier
- Code consistency is enforced using ESLint from the root of the monorepo
- Jest and Typescript are used across all packages as a consistent strategy
- Husky is used to run `pre-commit` and `pre-push` hooks
- Github Actions workflow runs every time code is pushed to the remote origin
- Overrides are supported in individual packages
- To enforce consistency on node versions, .nvmrc and node engine checks were introduced making sure Github Actions uses same node version

### Monorepo Structure

- Initially all the packages in monorepo was setup in `packages` directory as the first start.
- After referring to some standard monorepos, it was observed that the structure could be improved by introducing more relevant folders i.e. `services`, `web` etc.
- The backend service was moved to `servides/node-service`; and the frontend was moved to `web/react-app` package to reflect the changes
- The `packages` folder is currently empty, but can certainly be utilized to add common packages for component library, domain models etc.

Potentially, the final structure could look like this:

```
|- packages
|-- component-library
|-- domain-models
|-- business-rules
|-- data-layer
|- services
|-- auth-service
|-- user-service
|-- order-service
|-- cart-service
|- web
|-- docs
|-- dotcom
```

### Problems faced while setting up Jest tests

The `node-service` is using jest explicitly, whereas `react-app` was made utilizing create-react-app which utilizes react-scripts to run tests. This introduced special problems in being able to run tests across all packages consistently and some modifications were needed.

Steps taken to resolve the issue:

1. Introduce `jest.config.base.js` at the root moving common jest configuration that all other configs can use.
2. Add `jest.config.js` that added common rules required across packages on top of shared common configuration
3. Add `jest.mock.js` at the root to mock files imports for css, scg etc.
4. Add jest.config.js in each package, import `jest.config.js` and add overrides needed specifically for the package

Specifically for react-app, this override had to be added to `jest.config.js` in the package:

```
testEnvironment: 'jsdom',
setupFilesAfterEnv: [path.join(__dirname, 'src/setupTests.ts')],
moduleNameMapper: {
  '\\.css$': '<rootDir>/jest.mock.js',
  '\\.svg$': '<rootDir>/jest.mock.js',
},
```