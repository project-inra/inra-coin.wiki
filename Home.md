### Development

We have prepared multiple commands to help you develop `inra-coin` on your own. You will need a local copy of [Node.js](https://nodejs.org/en/) installed on your machine. Don't forget to install all `Node.js` dependencies from [npm](https://www.npmjs.com/).

```bash
$ npm install
```

#### Usage

```bash
$ npm run <command>
```

#### List of commands

| Command         | Description                                       |
|-----------------|---------------------------------------------------|
| `prepare`       | Prepares `inra-coin`                              |
| `clean`         | Deletes cache and build directories               |
| `start`         | Rebuilds `inra-coin` on changes                   |
| `build`         | Builds `inra-coin`                                |
| `watch:modules` | Rebuilds JavaScript modules on changes            |
| `watch`         | Rebuilds on all of changes                        |
| `build:modules` | Builds JavaScript modules                         |
| `build`         | Builds everything                                 |
| `lint:scripts`  | Lints and fixes JavaScript files                  |
| `lint`          | Lints and fixes everything                        |
| `flow`          | [Flow](https://flow.org/) utility                 |
| `test:mocha`    | Runs Mocha test suite                             |
| `test:list`     | Runs linter test suite                            |
| `test`          | Runs all test suites                              |

> **Note:** In some cases, you might need to run those scripts with administrator privileges (`sudo`).

### Tests

We use [Travis-CI](https://travis-ci.org/project-inra/inra-coin/) for continuous integration. Each module should be covered by tests independently. Tests should reside at `module/__tests__` directory. You can run our test suite with the following command:

```bash
$ npm test
```