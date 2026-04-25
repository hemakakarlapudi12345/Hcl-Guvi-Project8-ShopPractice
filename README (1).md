# ShopPractice — E-Commerce Selenium Automation Framework

A end-to-end test automation framework for the [Rahul Shetty Academy e-commerce practice app](https://rahulshettyacademy.com/client), built with **Java + Selenium WebDriver + TestNG** following the **Page Object Model (POM)** design pattern.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Test Suite](#test-suite)
- [Framework Architecture](#framework-architecture)
- [Utilities](#utilities)
- [Reports & Screenshots](#reports--screenshots)
- [Key Design Patterns](#key-design-patterns)

---

## Project Overview

ShopPractice automates the full e-commerce user journey — from account registration all the way through to order verification — against the live practice site at `https://rahulshettyacademy.com/client`.

**Automated workflows:**
- User Registration (valid & invalid scenarios)
- Login / Logout
- Product listing & selection
- Add to Cart & Cart validation
- Delete item from Cart
- Checkout with payment details
- Order placement & order history verification

---

## Tech Stack

| Tool / Library         | Version   | Purpose                              |
|------------------------|-----------|--------------------------------------|
| Java                   | 8+        | Core language                        |
| Selenium WebDriver     | 4.41.0    | Browser automation                   |
| TestNG                 | 7.10.2    | Test runner & assertions             |
| Maven                  | —         | Build & dependency management        |
| WebDriverManager       | 5.7.0     | Automatic ChromeDriver management    |
| ExtentReports          | 5.0.9     | HTML test reporting                  |
| Apache POI             | 5.2.5     | Excel support (for data-driven tests)|
| Log4j2                 | 2.22.1    | Logging                              |
| SLF4J Simple           | 2.0.12    | Logging bridge                       |

---

## Project Structure

```
ShopPractice-main/
├── pom.xml                          # Maven dependencies
├── testng.xml                       # TestNG suite configuration
├── config.properties                # Browser & credentials config
│
├── src/
│   ├── main/java/com/srm/
│   │   ├── base/
│   │   │   ├── BasePage.java        # Shared WebDriver + Wait helpers
│   │   │   └── BaseTest.java        # @BeforeMethod/@AfterMethod setup/teardown
│   │   ├── pages/
│   │   │   ├── LoginPage.java
│   │   │   ├── RegisterPage.java
│   │   │   ├── DashboardPage.java
│   │   │   ├── CartPage.java
│   │   │   ├── CheckoutPage.java
│   │   │   └── OrdersPage.java
│   │   └── utils/
│   │       ├── ConfigReader.java    # Reads config.properties
│   │       ├── ExtentManager.java   # Singleton ExtentReports setup
│   │       ├── ListenerClass.java   # ITestListener for pass/fail/screenshot
│   │       ├── RetryAnalyzer.java   # Retries failed tests up to 2×
│   │       └── ScreenshotUtil.java  # Captures PNG on failure
│   │
│   └── main/resources/
│       └── config.properties
│
├── src/test/java/com/srm/tests/
│   ├── RegisterTest.java
│   ├── LoginTest.java
│   ├── ProductTest.java
│   ├── CartTest.java
│   ├── CheckoutTest.java
│   ├── OrderTest.java
│   └── LogoutTest.java
│
├── reports/
│   └── ExtentReport.html            # Generated after test run
└── screenshots/
    └── *.png                        # Captured on test failure
```

---

## Prerequisites

- **Java JDK 8 or above** — [Download](https://adoptium.net/)
- **Apache Maven 3.6+** — [Download](https://maven.apache.org/download.cgi)
- **Google Chrome** (latest stable)
- Internet access to reach `https://rahulshettyacademy.com/client`

> ChromeDriver is managed automatically by WebDriverManager — no manual download needed.

---

## Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ShopPractice.git
cd ShopPractice

# 2. Install dependencies
mvn clean install -DskipTests
```

---

## Configuration

Edit `src/main/resources/config.properties` before running:

```properties
browser=chrome
baseUrl=https://rahulshettyacademy.com/client
timeout=10

# Credentials used by Login, Cart, Checkout, Order, and Logout tests
email=YourEmail@example.com
password=YourPassword@123
```

> **Note:** The `email` and `password` must correspond to an already-registered account on the practice site, or run `RegisterTest` first to create one.

---

## Running Tests

**Run the full suite via TestNG XML:**
```bash
mvn test -DsuiteXmlFile=testng.xml
```

**Run a single test class:**
```bash
mvn test -Dtest=LoginTest
mvn test -Dtest=CartTest
```

**Run all tests via Maven Surefire:**
```bash
mvn test
```

After execution, find the HTML report at:
```
reports/ExtentReport.html
```

---

## Test Suite

The `testng.xml` runs the following groups **sequentially** (parallel=false):

| Test Group       | Class              | Scenarios Covered                                             |
|------------------|--------------------|---------------------------------------------------------------|
| Register Tests   | `RegisterTest`     | Invalid password registration (assert fail); valid registration |
| Login Tests      | `LoginTest`        | Valid credentials, wrong credentials, empty fields (DataProvider) |
| Product Tests    | `ProductTest`      | Dashboard loads; product count > 0                            |
| Cart Tests       | `CartTest`         | Add first product; cart count increases; delete item from cart |
| Order Tests      | `OrderTest`        | Full flow: login → add → checkout → verify order history      |
| Checkout Tests   | `CheckoutTest`     | Login → add → cart → fill card/country → place order → confirm |
| Logout Tests     | `LogoutTest`       | Login then click Sign Out; assert redirect to login page      |

---

## Framework Architecture

### BasePage
All page classes extend `BasePage`, which initialises two wait strategies shared across every page:

- **`WebDriverWait`** — waits up to `timeout` seconds (from config) for explicit conditions.
- **`FluentWait`** — polls every 2 seconds for up to 20 seconds, ignoring `NoSuchElementException`.

Helper methods exposed to all pages:
```java
waitForElement(By locator)   // visibility
waitClickable(By locator)    // clickability
fluentWait(By locator)       // fluent find
```

### BaseTest
Every test class extends `BaseTest`:
- `@BeforeMethod` — launches Chrome, maximises window, navigates to `baseUrl`.
- `@AfterMethod` — calls `driver.quit()` after each test method.
- Exposes `public static WebDriver driver` used by the `ListenerClass` for screenshots.

### Page Object Classes

| Page              | Responsibility                                                                 |
|-------------------|--------------------------------------------------------------------------------|
| `LoginPage`       | Enter email/password, click login, check if login page is visible              |
| `RegisterPage`    | Navigate to register form, fill all fields, submit, assert success/error       |
| `DashboardPage`   | Check dashboard load, get product count, add first product, get cart count, logout |
| `CartPage`        | Open cart, count items, delete first item, wait for cart size to decrease      |
| `CheckoutPage`    | Click Checkout, fill CVV/name/country (India), place order via JS clicks       |
| `OrdersPage`      | Navigate to My Orders, count rows in orders table                              |

---

## Utilities

### ConfigReader
Loads `config.properties` once via a static initialiser. Use anywhere with:
```java
ConfigReader.get("email");
ConfigReader.get("baseUrl");
```

### ExtentManager
Singleton that creates `reports/ExtentReport.html` using `ExtentSparkReporter`. Only one `ExtentReports` instance exists per run.

### ListenerClass (`ITestListener`)
Registered globally in `testng.xml`. Hooks:
- `onTestStart` → creates a new Extent test node.
- `onTestSuccess` → marks node as **PASS**.
- `onTestFailure` → marks node as **FAIL**, captures a screenshot and attaches it to the report.
- `onFinish` → flushes the report to disk.

### ScreenshotUtil
Saves a timestamped PNG to `screenshots/<testName>_yyyyMMdd.png` using `TakesScreenshot`.

### RetryAnalyzer
Implements `IRetryAnalyzer`. Retries any failed test up to **2 additional times** before marking it failed.

---

## Reports & Screenshots

| Artifact | Location | Generated When |
|---|---|---|
| Extent HTML Report | `reports/ExtentReport.html` | After every test run |
| Failure Screenshots | `screenshots/*.png` | On each test failure (via ListenerClass) |
| Manual Screenshots | `screenshots/*.png` | Explicitly called in `RegisterTest` |

Open `reports/ExtentReport.html` in any browser to see a colour-coded pass/fail dashboard with embedded screenshots.

---

## Key Design Patterns

- **Page Object Model (POM)** — UI interaction logic lives in page classes; test classes only call page methods and assert outcomes.
- **Explicit & Fluent Waits** — no `Thread.sleep()`. All synchronisation is through `WebDriverWait` or `FluentWait`.
- **DataProvider** — `LoginTest` uses `@DataProvider` to drive multiple credential combinations from one test method.
- **TestNG Listener** — `ListenerClass` decouples reporting and screenshot capture from test logic.
- **Retry Analyzer** — `RetryAnalyzer` provides resilience against transient flakiness without test code changes.
- **JavascriptExecutor** — used for stubborn click and scroll interactions (e.g. checkbox, Place Order button, cart icon).
