<div align="center">

# OpenCart Hybrid & BDD Test Automation Framework

**A dual-runner Java automation framework combining Selenium WebDriver, TestNG and Cucumber BDD.**

![Java 11](https://img.shields.io/badge/Java-11-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Selenium 4.44.0](https://img.shields.io/badge/Selenium-4.44.0-43B02A?style=flat-square&logo=selenium&logoColor=white)
![TestNG 7.12.0](https://img.shields.io/badge/TestNG-7.12.0-FF6C37?style=flat-square)
![Cucumber 7.29.0](https://img.shields.io/badge/Cucumber-7.29.0-23D96C?style=flat-square&logo=cucumber&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.8+-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Docker Grid](https://img.shields.io/badge/Docker-Selenium_Grid-2496ED?style=flat-square&logo=docker&logoColor=white)

[Framework Overview](#-overview) · [Architecture](#-architecture) · [Features](#-key-features) · [Run Tests](#-getting-started) · [Reports](#-reports-and-diagnostics)

</div>

---

## 📌 Overview

This project automates key user journeys in the [OpenCart demo application](https://tutorialsninja.com/demo/) using a **hybrid test automation architecture**.

The framework supports two execution styles in one Maven project:

1. **Cucumber BDD:** business-readable Gherkin scenarios executed through Cucumber and TestNG.
2. **Standalone TestNG:** conventional TestNG test classes using the same page objects and driver-management components.

Both paths share the Page Object Model, `BaseClass` and `DriverManager`. Execution can be configured for local browsers or a Docker-based Selenium Grid.

> This is a personal automation framework project built to demonstrate framework design, browser automation, parallel execution, reporting and CI workflow integration.

## 🧭 Table of Contents

- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Test Coverage](#-test-coverage)
- [Getting Started](#-getting-started)
- [Execution Commands](#-execution-commands)
- [Reports and Diagnostics](#-reports-and-diagnostics)
- [CI Workflow](#-ci-workflow)
- [Author](#-author)

## ✨ Key Features

| Capability | Implementation |
|---|---|
| Dual test execution | Cucumber BDD suite and standalone TestNG suite |
| Design pattern | Page Object Model with shared page classes |
| Thread safety | `ThreadLocal<WebDriver>` and `ThreadLocal<ExtentTest>` |
| Browser coverage | Chrome, Firefox and Edge |
| Execution modes | Local and remote Selenium Grid |
| Configuration | External properties with command-line overrides |
| Data-driven tests | Apache POI and Cucumber Scenario Outlines |
| Failure handling | Retry support and failure screenshots |
| Reporting | ExtentReports Spark and Allure |
| Logging | Log4j2 console and rolling-file logging |
| CI | GitHub Actions workflow with Docker Grid and archived artifacts |

### Parallel and cross-browser execution

Driver and report-test instances are isolated per execution thread to avoid sharing mutable test state across parallel runs. Browser, operating system, headless mode and execution environment can be supplied through configuration and Maven properties.

### Docker Selenium Grid

The supplied `docker-compose.yml` defines a Selenium Hub and Chrome, Firefox and Edge nodes. Browser nodes join the same Docker network and register with the Hub.

## 🏛️ Architecture

```text
                    Maven / TestNG
                          |
              +-----------+-----------+
              |                       |
         Cucumber Runner         TestNG Suite
              |                       |
         Feature Files             Test Classes
              |                       |
        Step Definitions               |
              |                       |
              +-----------+-----------+
                          |
                    Page Objects
                          |
                 BaseClass / Utilities
                          |
                   DriverManager
                 ThreadLocal<WebDriver>
                          |
              +-----------+-----------+
              |                       |
          Local Browser          Selenium Grid
                                  Docker Hub
                                      |
                           Chrome / Firefox / Edge
```

### Execution entry points

- `testng.xml`: Cucumber BDD cross-browser suite.
- `testng-hybrid.xml`: standalone TestNG functional suite.

Both suites reuse the framework's shared page objects and browser lifecycle components.

## 🧰 Technology Stack

| Area | Technology | Version / Detail |
|---|---|---|
| Language | Java | 11 |
| Browser automation | Selenium WebDriver | 4.44.0 |
| Test runner | TestNG | 7.12.0 |
| BDD | Cucumber JVM / cucumber-testng | 7.29.0 |
| Build | Apache Maven | 3.8+ |
| Test data | Apache POI | 5.5.1 |
| Reporting | ExtentReports | 5.1.2 |
| Cucumber reporting adapter | Extent Cucumber adapter | 1.14.0 |
| Allure | Allure | 2.29.1 |
| Logging | Log4j2 | 2.26.0 |
| Grid | Docker Selenium Grid | 4.27.0 |
| CI | GitHub Actions | Workflow in `.github/workflows/` |

## 📂 Project Structure

```text
Selenium-Cucumber-BDD-OpenCart-Framework/
├── .github/
│   └── workflows/
│       └── maven-tests.yml
├── src/
│   └── test/
│       ├── java/
│       │   ├── factory/          # ThreadLocal DriverManager
│       │   ├── pageObjects/      # Reusable page classes
│       │   ├── runners/          # Cucumber TestNG runner
│       │   ├── stepDefinitions/  # Step definitions and hooks
│       │   ├── testBase/         # BaseClass and browser lifecycle
│       │   ├── testCases/        # Standalone TestNG tests
│       │   └── utilities/        # Reports, Excel and data providers
│       └── resources/
│           ├── features/         # Gherkin feature files
│           ├── config.properties
│           ├── qa.properties
│           ├── extent.properties
│           └── log4j2.xml
├── docker-compose.yml
├── pom.xml
├── testng.xml
└── testng-hybrid.xml
```

## 🧪 Test Coverage

| Module | Test class | Cucumber feature | Coverage |
|---|---|---|---|
| Registration | `TC_001_AccountRegistrationTest` | `Registration.feature` | Dynamic user registration and account confirmation |
| Login | `TC_002_LoginTest` | `Login.feature` | Valid login and negative login scenarios |
| Data-driven login | `TC_003_LoginDDT` | `Login.feature` | Excel-driven positive and negative credentials |
| Product search | `TC_004_SearchTest` | `Search.feature` | Existing products and no-result validation |
| Shopping cart | `TC_005_AddToCartTest` | `AddToCart.feature` | Product selection, quantity update and cart verification |
| End-to-end | `TC_006_EndToEndTest` | `EndToEndFlow.feature` | Login, search, add to cart, verify cart and logout |

## 🚀 Getting Started

### Prerequisites

- JDK 11 or higher with `JAVA_HOME` configured.
- Apache Maven 3.8 or higher.
- Chrome, Firefox or Edge for local execution.
- Docker Desktop for containerized Grid execution.
- Git.

Verify Java and Maven:

```bash
java -version
mvn -version
```

### Clone the repository

```bash
git clone https://github.com/Danish1029/Selenium-Cucumber-BDD-OpenCart-Framework.git
cd Selenium-Cucumber-BDD-OpenCart-Framework
```

## ▶️ Execution Commands

### Standalone TestNG suite

```bash
mvn clean test -Denv=qa -Dbrowser=chrome -DsuiteXmlFile=testng-hybrid
```

### Cucumber BDD suite

```bash
mvn clean test -Denv=qa -Ddataproviderthreadcount=1
```

### Headless execution

```bash
mvn clean test -Denv=qa -Dbrowser=chrome -Dheadless=true -DsuiteXmlFile=testng-hybrid
```

### Start Docker Selenium Grid

Start the Hub and Chrome node:

```bash
docker compose up -d selenium-hub chrome
```

To start all configured browser nodes:

```bash
docker compose up -d
```

Open the Grid console at `http://localhost:4444/ui`.

### Execute against the remote Grid

```bash
mvn clean test -Denv=qa -Dexecution_env=remote -Dos=linux -Dbrowser=chrome -DsuiteXmlFile=testng-hybrid -DautoOpenReport=false
```

### Stop Grid containers

```bash
docker compose down
```

> Keep credentials and environment-specific secrets out of source control. Use local configuration or CI secrets for sensitive values.

## 📊 Reports and Diagnostics

| Artifact | Location / Command |
|---|---|
| Extent Spark HTML | `reports/AutomationReport_<timestamp>.html` |
| Allure results | Generated during test execution |
| Allure interactive report | `mvn allure:serve` |
| Failure screenshots | `screenshots/` |
| Execution logs | `logs/` |

The Extent report includes execution metadata and failure screenshots. Allure provides a separate view of execution steps and attachments.

## ⚙️ CI Workflow

The repository includes a GitHub Actions workflow at:

`/.github/workflows/maven-tests.yml`

The workflow is configured to provision Docker Selenium Grid, wait for Grid readiness, execute Maven tests and archive reports/screenshots as workflow artifacts.

## 👨‍💻 Author

**Danish Akhtar Ansari**  
Automation Test Engineer

[GitHub](https://github.com/Danish1029) · [LinkedIn](https://www.linkedin.com/in/danish-akhtar-ansari-mob917004033922/)

---

<div align="center">

**Built to make UI automation more reusable, parallel-safe and maintainable.**

</div>
