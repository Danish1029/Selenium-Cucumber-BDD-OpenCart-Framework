<div align="center">

# OpenCart Hybrid & BDD Test Automation Framework

**Java UI automation with Selenium WebDriver, TestNG and Cucumber BDD.**

![Java 11](https://img.shields.io/badge/Java-11-ED8B00?style=flat-square&logo=openjdk)
![Selenium 4.44.0](https://img.shields.io/badge/Selenium-4.44.0-43B02A?style=flat-square&logo=selenium)
![TestNG 7.12.0](https://img.shields.io/badge/TestNG-7.12.0-FF6C37?style=flat-square)
![Cucumber 7.29.0](https://img.shields.io/badge/Cucumber-7.29.0-23D96C?style=flat-square&logo=cucumber)
![Docker Grid](https://img.shields.io/badge/Docker-Selenium_Grid-2496ED?style=flat-square&logo=docker)

</div>

## Overview

This project automates key user journeys in the [OpenCart demo application](https://tutorialsninja.com/demo/) using a hybrid test automation architecture.

The Maven project supports two execution approaches:

1. **Cucumber BDD:** Gherkin feature scenarios executed through Cucumber and TestNG.
2. **Standalone TestNG:** conventional TestNG test classes that reuse the same page objects and browser-management components.

Both execution paths share the Page Object Model, `BaseClass`, utilities and `DriverManager`. Tests can run locally or against a Docker-based Selenium Grid.

> Personal framework project demonstrating UI automation design, BDD, cross-browser execution, parallel-safe driver management, reporting and CI workflow integration.

## Key Features

| Area | Capability |
|---|---|
| Test execution | Cucumber BDD and standalone TestNG suites |
| Design | Page Object Model with reusable page classes |
| Driver management | `ThreadLocal<WebDriver>` |
| Reporting isolation | `ThreadLocal<ExtentTest>` |
| Browsers | Chrome, Firefox and Edge |
| Execution | Local and remote Selenium Grid |
| Configuration | External properties and Maven system properties |
| Test data | Apache POI and Cucumber Scenario Outlines |
| Failure handling | Retry support and failure screenshots |
| Reports | ExtentReports Spark and Allure |
| Logging | Log4j2 console and rolling-file logging |
| CI | GitHub Actions workflow with Docker Grid and archived artifacts |

## Architecture

```text
                         Maven / TestNG
                               |
                 +-------------+-------------+
                 |                           |
           Cucumber Runner              TestNG Suite
                 |                           |
           Feature Files                Test Classes
                 |                           |
          Step Definitions                  |
                 +-------------+-------------+
                               |
                         Page Objects
                               |
                    BaseClass / Utilities
                               |
                         DriverManager
                      ThreadLocal<WebDriver>
                               |
                 +-------------+-------------+
                 |                           |
            Local Browser               Selenium Grid
                                      Docker Hub + Nodes
```

**Execution entry points**
- `testng.xml`: Cucumber BDD suite.
- `testng-hybrid.xml`: standalone TestNG functional suite.

## Technology Stack

| Component | Technology |
|---|---|
| Language | Java 11 |
| Browser automation | Selenium WebDriver 4.44.0 |
| Test runner | TestNG 7.12.0 |
| BDD | Cucumber JVM 7.29.0 |
| Build | Apache Maven |
| Test data | Apache POI 5.5.1 |
| Reporting | ExtentReports 5.1.2, Allure 2.29.1 |
| Logging | Log4j2 2.26.0 |
| Grid | Docker Selenium Grid 4.27.0 |
| CI | GitHub Actions |

## Project Structure

```text
Selenium-Cucumber-BDD-OpenCart-Framework/
├── .github/workflows/maven-tests.yml
├── src/test/
│   ├── java/
│   │   ├── factory/          # ThreadLocal DriverManager
│   │   ├── pageObjects/      # Reusable page classes
│   │   ├── runners/          # Cucumber TestNG runner
│   │   ├── stepDefinitions/  # Steps and hooks
│   │   ├── testBase/         # BaseClass and browser lifecycle
│   │   ├── testCases/        # Standalone TestNG tests
│   │   └── utilities/        # Reports, Excel and data providers
│   └── resources/
│       ├── features/
│       ├── config.properties
│       ├── qa.properties
│       ├── extent.properties
│       └── log4j2.xml
├── docker-compose.yml
├── pom.xml
├── testng.xml
└── testng-hybrid.xml
```

## Test Coverage

| Module | Test class | Feature | Coverage |
|---|---|---|---|
| Registration | `TC_001_AccountRegistrationTest` | `Registration.feature` | User registration and confirmation |
| Login | `TC_002_LoginTest` | `Login.feature` | Valid and negative login |
| Data-driven login | `TC_003_LoginDDT` | `Login.feature` | Excel-driven credentials |
| Product search | `TC_004_SearchTest` | `Search.feature` | Product results and no-result validation |
| Shopping cart | `TC_005_AddToCartTest` | `AddToCart.feature` | Product selection, quantity and cart verification |
| End-to-end | `TC_006_EndToEndTest` | `EndToEndFlow.feature` | Login, search, add to cart, cart verification and logout |

## Getting Started

**Prerequisites:** JDK 11+, Maven 3.8+, Git, and Chrome/Firefox/Edge. Docker Desktop is required for Grid execution.

```bash
java -version
mvn -version
git clone https://github.com/Danish1029/Selenium-Cucumber-BDD-OpenCart-Framework.git
cd Selenium-Cucumber-BDD-OpenCart-Framework
```

### Run standalone TestNG suite

```bash
mvn clean test -DsuiteXmlFile=testng-hybrid
```

### Run Cucumber BDD suite

```bash
mvn clean test -DsuiteXmlFile=testng
```

### Headless execution

```bash
mvn clean test -Dheadless=true -Dbrowser=chrome -DsuiteXmlFile=testng-hybrid
```

### Start Selenium Grid and run remotely

```bash
docker compose up -d
mvn clean test -Dexecution_env=remote -Dos=linux -Dbrowser=chrome -DsuiteXmlFile=testng-hybrid
```

Grid console: `http://localhost:4444/ui`

```bash
docker compose down
```

## Reports and Diagnostics

- Extent Spark HTML reports: `reports/`
- Allure results: `target/allure-results/`
- Allure interactive report: `mvn allure:serve`
- Failure screenshots: `screenshots/`
- Execution logs: `logs/`

The GitHub Actions workflow at `.github/workflows/maven-tests.yml` is configured to provision Docker Selenium Grid, execute Maven tests and archive reports/screenshots as workflow artifacts.

Do not commit passwords, tokens or other secrets. Use local configuration or CI secrets.

## Author

**Danish Akhtar Ansari** · Automation Test Engineer

[GitHub](https://github.com/Danish1029) · [LinkedIn](https://www.linkedin.com/in/danish-akhtar-ansari-mob917004033922/)
