# JS Expert Testing

JavaScript testing exercises with mocks, stubs, spies, end-to-end tests and coverage.

## Features

- CSV parser tested with mock files
- Star Wars API service tested with stubs
- Fibonacci generator tested with spies
- HTTP API with end-to-end tests and coverage

## Stack

- **Backend:** Node.js
- **Testing:** Mocha, Sinon, Supertest, nyc
- **Tooling:** Faker

## Setup

Requires Node.js and npm.

```bash
git clone git@github.com:IgrPhillipe/js-expert-testing.git
cd js-expert-testing/JavascriptTesting
for d in 0[2-5]-*; do (cd "$d" && npm install); done
```

Commands run inside each lesson folder.

| Lesson | Command |
| --- | --- |
| `01-mocks` | `node index.test.js` |
| `02-stubs` | `node service.test.js` |
| `03-spies` | `node src/fibonacci.test.js` |
| `04-end-to-end-coverage` | `npm run test:coverage` |
| `05-tdd-project` | `npm run seed` |

## Status

Unmaintained. Built in 2022.

Known issue: `01-mocks` fails outside 2022, and `04-end-to-end-coverage` fails on current Node.js.
