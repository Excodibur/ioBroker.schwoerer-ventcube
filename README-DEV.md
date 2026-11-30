## Developer manual
This section is intended for the developer.

### Modifying adapter code
**Never** change any JS-files in ***build***-folder manually. Always perform modifications on TypeScript (.ts) files in src folder and run `npm run build` command to regenerate JS files. The ***build***-folder was only commited to the repository to satisfy some checks made by https://github.com/ioBroker/ioBroker.repochecker.

### Scripts in `package.json`
Several npm scripts are predefined for your convenience. You can run them using `npm run <scriptname>`
| Script name        | Description                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------|
| `build`            | Re-compile the TypeScript sources.                                                                |
| `watch`            | Re-compile the TypeScript sources and watch for changes.                                          |
| `check`            | Type-check the TypeScript sources without emitting files.                                         |
| `mockserver`       | Start a Ventcube (Modbus) mock-server on localhost:10502                                          |
| `test:unit`        | Executes the tests you defined in `*.test.ts` files.                                              |
| `test:package`     | Ensures your `package.json` and `io-package.json` are valid.                                      |
| `test:integration` | Starts a **Ventcube mockserver** and tests the adapter against it with an actual ioBroker instance. Run `npm run build` first. |
| `test`             | Runs `test:unit` and `test:package`.                                                              |
| `lint`             | Runs `ESLint` to check your code for formatting errors and potential bugs.                        |

### Tests

#### Unit Tests
At the moment there are no real unit tests for this adapter

#### Integration Tests
`npm run test:integration` starts the Ventcube mock-server in a child process, runs the integration tests against it and stops the mock-server afterwards. This works the same on Linux, macOS and Windows. The mock-server is loaded from the ***build***-folder, so run `npm run build` first.

##### Mockserver
The adapter comes with a Ventcube (Modbus) mock-server that can be started via `npm run mockserver`. Upon each start the adapter generates a set of dummy values (within the ranges supported by Ventcube) and writes the current value-list to a textfile that can be used as basis for comparison in the integration tests.

The mock-server also supports write requests (to registers), but it won't check if the values are supported by Ventcube. This is due to limitations of the Modbus server concept. If a value is updated, the server also upates the textfile.

##### Testcases
Currently the most basic scenarios are checked. This includes:
- Start of the adapter and successful connection to mock
- Check if the adapter is able to retrieve data from server
- Check if the adapter is able to udpate data on the server

