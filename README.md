# FleetDrive360 QA Automation Framework

## Overview

This repository contains the **End-to-End (E2E) Automation Testing Framework** for the FleetDrive360 application.
The framework is built using **Playwright** and integrates **Allure Reports** for detailed test reporting.

Automation tests are executed automatically using **GitHub Actions CI/CD**, and the latest test report is published via **GitHub Pages**.

---

## Tech Stack

* **Playwright** – End-to-End UI automation framework
* **JavaScript / Node.js** – Test scripting language
* **Allure Report** – Test reporting and analytics
* **GitHub Actions** – CI/CD pipeline for test execution
* **GitHub Pages** – Hosting automation test reports

---

## Project Structure

```
fd360-playwright/
│
├── tests/                     # Test specifications
│   ├── Login.spec.js
│   ├── Forgetpassword.spec.js
│   └── DriverManngemnt.spec.js
│
├── playwright.config.js       # Playwright configuration
├── package.json               # Project dependencies
│
├── allure-results/            # Raw test results (generated)
├── allure-report/             # Generated Allure report
│
└── .github/
    └── workflows/
        └── playwright-ci.yml  # CI/CD pipeline
```

---

## Prerequisites

Ensure the following tools are installed:

* Node.js (v18 or higher)
* npm
* Git

---

## Installation

Clone the repository:

```
git clone https://github.com/<your-org>/fd360-playwright-automation.git
cd fd360-playwright-automation
```

Install dependencies:

```
npm install
```

Install Playwright browsers:

```
npx playwright install
```

---

## Running Tests Locally

Run all tests:

```
npx playwright test
```

Run tests in headed mode:

```
npx playwright test --headed
```

Run a specific test file:

```
npx playwright test tests/Login.spec.js
```

---

## Generate Allure Report Locally

Run tests with Allure reporter:

```
npx playwright test --reporter=line,allure-playwright
```

Generate report:

```
allure generate allure-results --clean -o allure-report
```

Open report:

```
allure open allure-report
```

---

## CI/CD Pipeline

Automation tests run automatically using **GitHub Actions** when:

* Code is pushed to `main`
* A Pull Request is created
* Workflow is triggered manually

Pipeline steps:

1. Install dependencies
2. Install Playwright browsers
3. Run automation tests
4. Generate Allure report
5. Deploy report to GitHub Pages

---

## Automation Report

The latest automation report is available here:

```
https://<your-org>.github.io/fd360-playwright-automation/
```

The report includes:

* Test execution results
* Pass / Fail status
* Execution history and trends
* Failure details with screenshots

---

## Test Coverage

Current automation covers:

* Login functionality
* Forgot Password flow
* Driver Management module
* UI validation and form validation

---

## Contribution Guidelines

1. Create a feature branch
2. Add or update test cases
3. Run tests locally
4. Submit a Pull Request for review

---

## Maintained By

QA Automation Team
