# Supermarket For QA Tests 🛒

## About the Project

**SupermarketForQaTests** is a test automation project designed to practice and demonstrate Quality Assurance (QA) skills through automated testing.

The project uses Playwright to automate end-to-end tests and Playwright BDD to organize test scenarios following the Behaviour Driven Development (BDD) approach.

The main goal is to create structured, maintainable and reusable automated tests for supermarket-related functionalities.

## Technologies & Tools

- **JavaScript** – Programming language.
- **Node.js** – JavaScript runtime environment.
- **Playwright** – End-to-end test automation framework.
- **Playwright Test** – Test runner.
- **Playwright BDD** – BDD integration with Playwright.
- **Gherkin** – Business-readable syntax for test scenarios.
- **Page Object Model (POM)** – Test organization and maintainability.

## Project Structure

```text
SupermarketForQaTests/
│
├── .features-gen/
│   └── features/
│
├── features/
│   └── *.feature
│
├── pages/
│   └── Page Objects
│
├── steps/
│   └── Step Definitions
│
├── tests/
│   └── Automated Tests
│
├── package.json
├── package-lock.json
├── playwright.config.js
├── playwright.simple.config.js
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/jamillefigueira/SupermarketForQaTests.git
```

2. Navigate to the project folder:

```bash
cd SupermarketForQaTests
```

3. Install dependencies:

```bash
npm install
```

4. Install Playwright browsers:

```bash
npx playwright install
```

## Running the Tests

The project provides different commands to execute the automated tests.

### Run all Playwright tests

```bash
npm test
```

### Run simple tests

```bash
npm run test:simple
```

### Run BDD tests

```bash
npm run test:bdd
```

### Run all test suites

```bash
npm run test:all
```

## Test Automation Approach

The project is organized to support two approaches to test automation:

**1. Traditional Playwright Tests**

Automated tests written using Playwright Test.

**2. Behaviour Driven Development (BDD)**

Test scenarios written in Gherkin using `.feature` files, with step definitions implemented in JavaScript.

This separation helps improve test readability, reusability and maintainability.

## Project Goals

- Practice end-to-end test automation.
- Apply Playwright automation techniques.
- Explore Behaviour Driven Development (BDD).
- Organize tests using the Page Object Model.
- Improve test code reusability and maintainability.
- Develop practical QA Automation skills.

## Author

**Jamille Figueira**

GitHub: [@jamillefigueira](https://github.com/jamillefigueira)

---

*This project is part of my journey in Quality Assurance and Test Automation.*
