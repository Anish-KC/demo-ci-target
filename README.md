# demo-ci-target
A Node.js demo project implementing automated unit testing and Continuous Integration (CI) using GitHub Actions. Includes mathematical functions, test cases, and automated workflows triggered by push and pull requests.
# Demo CI Target

A simple Node.js project demonstrating automated testing using GitHub Actions (CI/CD).

## 📌 Project Overview

This project demonstrates how to implement Continuous Integration (CI) using GitHub Actions. It includes a basic mathematical addition function and automated unit testing using Node.js built-in testing tools.

## ✨ Features

- Simple addition functionality.
- Automated unit testing.
- GitHub Actions integration.
- Automatic test execution on Push and Pull Requests.
- Node.js 20 environment.

## 🛠️ Tech Stack

- JavaScript
- Node.js
- GitHub Actions
- Node.js Test Runner

## 📂 Project Structure

demo-ci-target/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── package.json
├── math.js
├── math.test.js
└── README.md

## ⚙️ Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/demo-ci-target.git

Navigate into the project:

cd demo-ci-target

## ▶️ Run Tests

Execute the following command:

npm test

## 🔄 Continuous Integration

GitHub Actions automatically runs the test workflow whenever:

- Code is pushed to the repository.
- A Pull Request is created.

The workflow:
1. Checks out the repository.
2. Sets up Node.js 20.
3. Runs automated tests.
4. Reports the test results.

##
