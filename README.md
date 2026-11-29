# JS Expert Testing

Exercises from the testing module of the JavaScript Expert course, covering mocks, stubs, spies, end-to-end tests with coverage and the start of a TDD project in plain Node.js.

## Features
- Mocks: CSV-to-JSON parser validated against valid and invalid mock files with Node's `assert`
- Stubs: Star Wars API (SWAPI) planet service tested with Sinon stubs instead of real HTTP calls
- Spies: generator-based Fibonacci checked for call count and arguments with Sinon spies
- End-to-end and coverage: native `http` API with contact and login routes, tested with Mocha and Supertest, coverage with nyc
- TDD project: car rental entities, user stories and a Faker seed script that generates a JSON mock database

## Tech Stack
- **Runtime:** Node.js
- **Testing:** Node `assert`, Sinon, Mocha, Supertest, nyc
- **Tooling:** Faker

## Getting Started

### Prerequisites
- Node.js, npm

### Installation
Each lesson is a separate folder with its own `package.json` (lesson 01 has no dependencies).
```bash
git clone git@github.com:IgrPhillipe/js-expert-testing.git
cd js-expert-testing/JavascriptTesting
cd 02-stubs && npm install && cd ..   # repeat for 03, 04 and 05
```

### Running
Run each lesson from inside its folder:
```bash
# 01-mocks
node index.test.js

# 02-stubs
node service.test.js

# 03-spies
node src/fibonacci.test.js

# 04-end-to-end-coverage
npm test                 # Mocha in watch mode
npm run test:coverage    # coverage report with nyc

# 05-tdd-project
npm run seed             # regenerate database/*.json with Faker
```
The last assertion in `01-mocks` expects birth years computed in 2022, so it fails when run in later years.

## Project Structure
```text
JavascriptTesting/
  01-mocks/                 CSV parser and mock files
  02-stubs/                 SWAPI service with Sinon stubs
  03-spies/                 Fibonacci generator with Sinon spies
  04-end-to-end-coverage/   HTTP API, Mocha/Supertest tests, nyc report
  05-tdd-project/           car rental user stories, entities and seed
```

## Context
Study repository from June 2022, written while following the JavaScript Expert course; the TDD project stops at the mock database lesson. No longer maintained.
