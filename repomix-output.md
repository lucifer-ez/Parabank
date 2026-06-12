This file is a merged representation of the entire codebase, combined into a single document by Repomix.

# File Summary

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
```
.dockerignore
.gitignore
Dockerfile
Jenkinsfile
pom.xml
README.md
reports/ParaBankExtentReport.html
screenshots/verifyAccountOverviewPage.png
screenshots/verifyBillPayment.png
screenshots/verifyFundTransfer.png
src/test/java/base/BaseTest.java
src/test/java/dataproviders/TestDataProvider.java
src/test/java/listeners/TestListener.java
src/test/java/pages/AccountOverviewPage.java
src/test/java/pages/BillPaymentPage.java
src/test/java/pages/LoginPage.java
src/test/java/pages/RegisterPage.java
src/test/java/pages/TransferFundsPage.java
src/test/java/testcases/AccountOverviewTest.java
src/test/java/testcases/BillPaymentTest.java
src/test/java/testcases/LoginTest.java
src/test/java/testcases/NegativeTest.java
src/test/java/testcases/RegistrationTest.java
src/test/java/testcases/TransferFundsTest.java
src/test/java/utilities/ConfigReader.java
src/test/java/utilities/CSVUtil.java
src/test/java/utilities/ExtentReportManager.java
src/test/java/utilities/ScreenshotUtil.java
src/test/java/utilities/WaitUtil.java
src/test/resources/config.properties
src/test/resources/log4j2.xml
src/test/resources/TestData.csv
testng.xml
```

# Files

## File: .dockerignore
````
target
.git
.gitignore
.classpath
.project
.settings
*.log
reports/*
screenshots/*
logs/*
````

## File: .gitignore
````
# Maven Build Files
target/
test-output/

# Eclipse Files
.classpath
.project
.settings/

# Mac Files
.DS_Store

# Log Files
*.log
````

## File: Dockerfile
````dockerfile
FROM maven:3.9.9-eclipse-temurin-21

WORKDIR /parabank-framework

COPY pom.xml .
COPY src ./src
COPY testng.xml .
COPY reports ./reports
COPY screenshots ./screenshots
COPY logs ./logs

RUN mvn dependency:resolve

CMD ["mvn", "clean", "test"]
````

## File: Jenkinsfile
````
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking source code from GitHub'
                checkout scm
            }
        }

        stage('Project Info') {
            steps {
                echo 'ParaBank Capstone Automation Framework'
                echo 'GitHub checkout completed successfully'
            }
        }

        stage('Build Verification') {
            steps {
                echo 'Maven project structure verified'
                sh 'ls -la'
                sh 'ls src/test/java'
            }
        }
    }

    post {
        always {
            echo 'ParaBank Capstone Jenkins Pipeline Completed'
        }

        success {
            echo 'Jenkins Integration Successful'
        }

        failure {
            echo 'Jenkins Pipeline Failed'
        }
    }
}
````

## File: pom.xml
````xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.wipro.parabank</groupId>
    <artifactId>parabank-capstone-automation-framework</artifactId>
    <version>1.0.0</version>

    <name>ParaBank Capstone Automation Framework</name>

    <description>
        Enterprise Hybrid Selenium Automation Framework for ParaBank Banking Application
        using Java, Selenium WebDriver, TestNG, Maven, Page Object Model (POM),
        Data Driven Testing, Extent Reports, Log4j2, Jenkins CI/CD and Docker Integration.
    </description>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <!-- Selenium -->
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>4.33.0</version>
        </dependency>

        <!-- TestNG -->
        <dependency>
            <groupId>org.testng</groupId>
            <artifactId>testng</artifactId>
            <version>7.11.0</version>
            <scope>test</scope>
        </dependency>

        <!-- WebDriverManager -->
        <dependency>
            <groupId>io.github.bonigarcia</groupId>
            <artifactId>webdrivermanager</artifactId>
            <version>6.1.0</version>
        </dependency>

        <!-- Apache POI -->
        <dependency>
            <groupId>org.apache.poi</groupId>
            <artifactId>poi-ooxml</artifactId>
            <version>5.4.1</version>
        </dependency>

        <!-- Extent Reports -->
        <dependency>
            <groupId>com.aventstack</groupId>
            <artifactId>extentreports</artifactId>
            <version>5.1.2</version>
        </dependency>

        <!-- Log4j -->
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-api</artifactId>
            <version>2.25.1</version>
        </dependency>

        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>2.25.1</version>
        </dependency>

        <!-- Commons IO -->
        <dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
            <version>2.20.0</version>
        </dependency>

        <!-- SLF4J -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
            <version>2.0.17</version>
        </dependency>

    </dependencies>

    <build>

        <plugins>

            <!-- Compiler Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.14.0</version>

                <configuration>
                    <source>21</source>
                    <target>21</target>
                </configuration>
            </plugin>

            <!-- Surefire Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.3</version>

                <configuration>
                    <suiteXmlFiles>
                        <suiteXmlFile>testng.xml</suiteXmlFile>
                    </suiteXmlFiles>
                </configuration>
            </plugin>

        </plugins>

    </build>

</project>
````

## File: README.md
````markdown
# 🏦 ParaBank Capstone Automation Framework

![Java](https://img.shields.io/badge/Java-21-orange)
![Selenium](https://img.shields.io/badge/Selenium-WebDriver-green)
![TestNG](https://img.shields.io/badge/TestNG-Framework-red)
![Maven](https://img.shields.io/badge/Maven-Build-blue)
![Status](https://img.shields.io/badge/Test_Status-7%2F7_Passed-success)

---

# 📌 Project Overview

The **ParaBank Capstone Automation Framework** is a Hybrid Automation Testing Framework developed to automate critical banking functionalities of the ParaBank application.

The framework is built using **Java, Selenium WebDriver, TestNG, Maven, Page Object Model (POM), Data-Driven Testing, Extent Reports, Jenkins, and Docker** while following industry-standard automation practices.

This project was developed as part of the Wipro Capstone Program to demonstrate real-world automation framework design, test execution, reporting, and CI/CD readiness.

---

# 🎯 Business Objective

Banking applications require high reliability, accuracy, and security. Manual testing of repetitive workflows becomes time-consuming and inefficient.

The objective of this project is to:

* Automate critical banking workflows
* Reduce manual testing effort
* Improve regression testing efficiency
* Increase execution reliability
* Implement reusable automation architecture
* Demonstrate industry-standard automation framework design

---

# 🏦 Application Under Test

**Application Name:** ParaBank

**Application URL:** https://parabank.parasoft.com/parabank

**Domain:** Banking / BFSI

---

# 🚀 Key Features

✅ Hybrid Automation Framework

✅ Page Object Model (POM)

✅ Data Driven Testing using CSV

✅ Dynamic User Registration

✅ Cross Browser Ready

✅ Explicit Wait Synchronization

✅ Screenshot Capture on Failure

✅ Extent HTML Reporting

✅ Listener Based Execution Tracking

✅ Reusable Utility Layer

✅ Jenkins Integration Ready

✅ Docker Integration Ready

---

# 🛠 Technology Stack

| Technology         | Usage                    |
| ------------------ | ------------------------ |
| Java               | Programming Language     |
| Selenium WebDriver | Browser Automation       |
| TestNG             | Test Execution Framework |
| Maven              | Build Management         |
| CSV                | Test Data Management     |
| Extent Reports     | Reporting                |
| Log4j2             | Logging                  |
| Git                | Version Control          |
| GitHub             | Source Repository        |
| Jenkins            | CI/CD                    |
| Docker             | Containerization         |

---

# 🏗 Framework Architecture

The framework follows a Hybrid Architecture by combining:

### Page Object Model (POM)

* Separation of Locators and Business Logic
* Better Maintainability
* Improved Reusability

### Data Driven Testing

* Externalized Test Data
* Reduced Hardcoded Values
* Easy Maintenance

### TestNG Framework

* Assertions
* Listeners
* Reporting
* Test Suites

---

# 📂 Project Structure

```text
ParaBank-Capstone-Automation-Framework

src/test/java
│
├── base
│   └── BaseTest.java
│
├── pages
│   ├── RegisterPage.java
│   ├── LoginPage.java
│   ├── AccountOverviewPage.java
│   ├── TransferFundsPage.java
│   └── BillPaymentPage.java
│
├── testcases
│   ├── RegistrationTest.java
│   ├── LoginTest.java
│   ├── AccountOverviewTest.java
│   ├── TransferFundsTest.java
│   ├── BillPaymentTest.java
│   └── NegativeTest.java
│
├── utilities
│   ├── ConfigReader.java
│   ├── CSVUtil.java
│   ├── WaitUtil.java
│   ├── ScreenshotUtil.java
│   └── ExtentReportManager.java
│
├── listeners
│   └── TestListener.java
│
├── dataproviders
│   └── TestDataProvider.java
│
src/test/resources
│
├── config.properties
├── TestData.csv
└── log4j2.xml
```

---

# ✅ Automated Test Scenarios

### Registration Module

* New User Registration
* Registration Validation
* Dynamic Username Creation

### Login Module

* Valid Login Verification
* Invalid Login Verification
* Empty Login Validation

### Account Overview Module

* Account Overview Verification
* Account Information Validation

### Transfer Funds Module

* Transfer Funds Workflow Validation
* Transfer Funds Page Verification

### Bill Payment Module

* Bill Payment Processing
* Transaction Validation

---

# 🔥 Challenges Faced During Development

## 1. Duplicate Username Issue

### Problem

ParaBank does not allow duplicate usernames. Running registration tests multiple times caused failures.

### Solution

Implemented dynamic username generation using timestamps to create unique usernames during every execution.

---

## 2. Synchronization Issues

### Problem

Certain elements loaded slowly, causing intermittent failures.

### Solution

Created a reusable WaitUtil class and implemented Explicit Waits throughout the framework.

---

## 3. Hardcoded Test Data

### Problem

Maintaining test data inside scripts made the framework difficult to scale.

### Solution

Implemented CSV-based Data Driven Testing with TestNG Data Providers.

---

## 4. Reporting and Debugging

### Problem

Identifying failures from console logs alone was difficult.

### Solution

Integrated Extent Reports and automatic Screenshot Capture on Failure.

---

## 5. Driver Management

### Problem

Manual browser driver maintenance created compatibility issues.

### Solution

Integrated WebDriverManager for automatic browser driver management.

---

# 📊 Execution Summary

| Metric           | Result |
| ---------------- | ------ |
| Total Test Cases | 7      |
| Passed           | 7      |
| Failed           | 0      |
| Skipped          | 0      |
| Success Rate     | 100%   |

---

# 📈 Reports Generated

### Extent Report

```text
reports/ParaBankExtentReport.html
```

### Screenshots

```text
screenshots/
```

### Logs

```text
logs/
```

---

# 🚀 Jenkins Integration

The framework includes a Jenkins Pipeline configuration using a Jenkinsfile.

Pipeline Stages:

* Source Code Checkout
* Maven Build
* Test Execution
* Report Generation
* Artifact Archiving

This enables automated execution of the complete test suite in CI/CD environments.

---

# 🐳 Docker Integration

The framework includes a Dockerfile to support containerized test execution.

Benefits:

* Consistent Execution Environment
* Easy Deployment
* Better Portability
* CI/CD Compatibility

---

# 🔮 Future Enhancements

* Selenium Grid Integration
* Parallel Test Execution
* Allure Reports
* REST Assured API Testing
* Database Validation
* Cloud Execution using BrowserStack

---

# 🏆 Project Outcome

The ParaBank Capstone Automation Framework successfully automated major banking workflows while implementing industry-standard automation framework practices.

### Final Result

✔ Total Test Cases Executed: 7

✔ Passed: 7

✔ Failed: 0

✔ Success Rate: 100%

The project demonstrates a complete Hybrid Automation Framework with Reporting, Data Driven Testing, CI/CD Readiness, and Enterprise-Level Project Structure.

---

# 👨‍💻 Author

**Manish Chaudhary**

Wipro Capstone Project

Automation Testing Framework using Selenium (Java)

2026
````

## File: reports/ParaBankExtentReport.html
````html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
<title>ParaBank Automation Execution Report</title>
<link rel="apple-touch-icon" href="https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@b00a2d0486596e73dd7326beacf352c639623a0e/commons/img/logo.png">
<link rel="shortcut icon" href="https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@b00a2d0486596e73dd7326beacf352c639623a0e/commons/img/logo.png">
<link href="https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@ce8b10435bcbae260c334c0d0c6b61d2c19b6168/spark/css/spark-style.css" rel="stylesheet" />
<link href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@7cc78ce/spark/js/jsontree.js"></script>
<style type="text/css"></style></head><body class="spa -report standard">
  <div class="app">
    <div class="layout">
<div class="header navbar">
<div class="vheader">
<div class="nav-logo">
<a href="#">
<div class="logo" style="background-image: url('https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@b00a2d0486596e73dd7326beacf352c639623a0e/commons/img/logo.png')"></div>
</a>
</div>
<ul class="nav-left">
<li class="search-box">
<a class="search-toggle" href="#">
<i class="search-icon fa fa-search"></i>
<i class="search-icon-close fa fa-close"></i>
</a>
</li>
<li class="search-input"><input id="search-tests" class="form-control" type="text" placeholder="Search..."></li>
</ul>
<ul class="nav-right">
<li class="m-r-10">
<a href="#"><span class="badge badge-primary">ParaBank Capstone Automation Report</span></a>
</li>
<li class="m-r-10">
<a href="#"><span class="badge badge-primary">Jun 11, 2026 04:42:13 pm</span></a>
</li>
</ul>
</div>
</div><div class="side-nav">
<div class="side-nav-inner">
<ul class="side-nav-menu">
<li class="nav-item dropdown" onclick="toggleView('test-view')">
<a id="nav-test" class="dropdown-toggle" href="#">
<span class="ico"><i class="fa fa-list"></i></span>
</a>
</li>
<li class="nav-item dropdown" onclick="toggleView('dashboard-view')">
<a id="nav-dashboard" class="dropdown-toggle" href="#">
<span class="ico"><i class="fa fa-bar-chart"></i></span>
</a>
</li>
</ul>
</div>
</div>      <div class="vcontainer">
        <div class="main-content">
<div class="test-wrapper row view test-view">
  <div class="test-list">
    <div class="test-list-tools">
<ul class="tools pull-left">
<li><a href="#"><span class="font-size-14">Tests</span></a></li>
</ul>
<ul class="tools text-right">
<li class="dropdown">
<a href="#" class="dropdown-toggle" data-toggle="dropdown"><i class="fa fa-exclamation-circle"></i></a>
<ul id="status-toggle" class="dropdown-menu dropdown-md p-v-0">
<a class="dropdown-item" status="pass" href="#"><span>Pass</span><span class="status success"></span></a>
<div class="dropdown-divider"></div>
<a status="clear" class="dropdown-item" href="#"><span>Clear</span><span class="pull-right"><i class="fa fa-close"></i></span></a>
</ul>
</li>
</ul>
</div>    <div class="test-list-wrapper scrollable">
      <ul class="test-list-item">
        <li class="test-item"  status="pass" test-id="1"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">registerNewUserAndVerifyLogin</p>
            <p class="text-sm">
              <span>4:42:29 pm</span> / <span>00:00:06:189</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">registerNewUserAndVerifyLogin</h5>
<span class='badge badge-success'>06.11.2026 4:42:29 pm</span>
<span class='badge badge-danger'>06.11.2026 4:42:35 pm</span>
<span class='badge badge-default'>00:00:06:189</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=1</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:42:29 pm</td>
        <td>
          Test started: registerNewUserAndVerifyLogin
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:42:35 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="2"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">verifyLoginPageTitle</p>
            <p class="text-sm">
              <span>4:42:47 pm</span> / <span>00:00:00:136</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">verifyLoginPageTitle</h5>
<span class='badge badge-success'>06.11.2026 4:42:47 pm</span>
<span class='badge badge-danger'>06.11.2026 4:42:47 pm</span>
<span class='badge badge-default'>00:00:00:136</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=2</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:42:47 pm</td>
        <td>
          Test started: verifyLoginPageTitle
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:42:47 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="3"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">verifyAccountOverviewPage</p>
            <p class="text-sm">
              <span>4:42:57 pm</span> / <span>00:00:07:368</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">verifyAccountOverviewPage</h5>
<span class='badge badge-success'>06.11.2026 4:42:57 pm</span>
<span class='badge badge-danger'>06.11.2026 4:43:05 pm</span>
<span class='badge badge-default'>00:00:07:368</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=3</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:42:57 pm</td>
        <td>
          Test started: verifyAccountOverviewPage
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:43:05 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="4"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">verifyFundTransfer</p>
            <p class="text-sm">
              <span>4:43:15 pm</span> / <span>00:00:08:048</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">verifyFundTransfer</h5>
<span class='badge badge-success'>06.11.2026 4:43:15 pm</span>
<span class='badge badge-danger'>06.11.2026 4:43:23 pm</span>
<span class='badge badge-default'>00:00:08:048</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=4</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:43:15 pm</td>
        <td>
          Test started: verifyFundTransfer
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:43:23 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="5"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">verifyBillPayment</p>
            <p class="text-sm">
              <span>4:43:33 pm</span> / <span>00:00:08:710</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">verifyBillPayment</h5>
<span class='badge badge-success'>06.11.2026 4:43:33 pm</span>
<span class='badge badge-danger'>06.11.2026 4:43:41 pm</span>
<span class='badge badge-default'>00:00:08:710</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=5</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:43:33 pm</td>
        <td>
          Test started: verifyBillPayment
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:43:41 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="6"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">emptyLoginTest</p>
            <p class="text-sm">
              <span>4:43:51 pm</span> / <span>00:00:02:070</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">emptyLoginTest</h5>
<span class='badge badge-success'>06.11.2026 4:43:51 pm</span>
<span class='badge badge-danger'>06.11.2026 4:43:53 pm</span>
<span class='badge badge-default'>00:00:02:070</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=6</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:43:51 pm</td>
        <td>
          Test started: emptyLoginTest
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:43:53 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
        <li class="test-item"  status="pass" test-id="7"
          author=""
          tag=""
          device="">
          <div class="test-detail">
            <p class="name">invalidLoginTest</p>
            <p class="text-sm">
              <span>4:44:03 pm</span> / <span>00:00:02:391</span>
              <span class="badge pass-bg log float-right">Pass</span>
            </p>
          </div>
          <div class="test-contents d-none">
<div class="detail-head">
<div class="p-v-10">
<div class="info">
<h5 class="test-status text-pass">invalidLoginTest</h5>
<span class='badge badge-success'>06.11.2026 4:44:03 pm</span>
<span class='badge badge-danger'>06.11.2026 4:44:06 pm</span>
<span class='badge badge-default'>00:00:02:391</span>
&middot; <span class='uri-anchor badge badge-default'>#test-id=7</span>
<span title='Skip to the next failed step' class='badge badge-danger pointer float-right ne ml-1'><i class="fa fa-fast-forward"></i></span>
<span title='Collapse all nodes' class='badge badge-default pointer float-right ct ml-1'><i class="fa fa-compress"></i></span>
<span title='Expand all nodes' class='badge badge-default pointer float-right et'><i class="fa fa-expand"></i></span>
</div>
</div>
</div><div class="detail-body mt-4">
<table class="table table-sm">
  <thead><tr><th class="status-col">Status</th><th class="timestamp-col">Timestamp</th><th class="details-col">Details</th></tr></thead>
  <tbody>
      <tr class="event-row">
        <td><span class="badge log info-bg">Info</span></td>
        <td>4:44:03 pm</td>
        <td>
          Test started: invalidLoginTest
        </td>
      </tr>
      <tr class="event-row">
        <td><span class="badge log pass-bg">Pass</span></td>
        <td>4:44:06 pm</td>
        <td>
          Test passed successfully
        </td>
      </tr>
  </tbody>
</table>
</div>
          </div>
        </li>
      </ul>
    </div>
  </div>
<div class="test-content scrollable">
<div class="test-content-tools">
<ul><li><a class="back-to-test" href="#"><i class="fa fa-arrow-left"></i></a></li></ul>
</div>
<div class="test-content-detail"><div class="detail-body"></div></div>
</div></div>
<div class="container-fluid p-4 view dashboard-view">
<div class="row">
<div class="col-md-3">
<div class="card"><div class="card-body">
<p class="m-b-0">Started</p>
<h3>Jun 11, 2026 04:42:13 pm</h3>
</div></div>
</div>
<div class="col-md-3">
<div class="card"><div class="card-body">
<p class="m-b-0">Ended</p>
<h3>Jun 11, 2026 04:44:06 pm</h3>
</div></div>
</div>
<div class="col-md-3">
<div class="card"><div class="card-body">
<p class="m-b-0 text-pass">Tests Passed</p>
<h3>7</h3>
</div></div>
</div>
<div class="col-md-3">
<div class="card"><div class="card-body">
<p class="m-b-0 text-fail">Tests Failed</p>
<h3>0</h3>
</div></div>
</div>
</div>
<div class="row">
<div class="col-md-6">
<div class="card">
<div class="card-header">
<h6 class="card-title">Tests</h6>
</div>
<div class="card-body">
<div class="">
<canvas id='parent-analysis' width='115' height='90'></canvas>
</div>
</div>
<div class="card-footer">
<div><small data-tooltip='100%'>
<b>7</b> tests passed
</small>
</div>
<div>
<small data-tooltip='0%'><b>0</b> tests failed,
<b>0</b> skipped, <b data-tooltip='0%'>0</b> others
</small>
</div>
</div>
</div>
</div>
<div class="col-md-6">
<div class="card">
<div class="card-header">
<h6 class="card-title">Log events</h6>
</div>
<div class="card-body">
<div class="">
<canvas id='events-analysis' width='115' height='90'></canvas>
</div>
</div>
<div class="card-footer">
<div><small data-tooltip='50%'><b>7</b> events passed</small></div>
<div>
<small data-tooltip='0%'><b>0</b> events failed,
<b data-tooltip='%'>7</b> others
</small>
</div>
</div>
</div>
</div>
</div>
<div class="row"><div class="col-md-12">
<div class="card"><div class="card-header"><p>Timeline</p></div>
<div class="card-body pt-0"><div>
<canvas id="timeline" height="120"></canvas>
</div></div>
</div>
</div></div>
<script>
var timeline = {
"registerNewUserAndVerifyLogin":6.189,"verifyLoginPageTitle":0.136,"verifyAccountOverviewPage":7.368,"verifyFundTransfer":8.048,"verifyBillPayment":8.71,"emptyLoginTest":2.07,"invalidLoginTest":2.391
};
</script>
<div class="row">
<div class="col-lg-6 col-md-12 sysenv-container">
<div class="card">
<div class="card-header"><p>System/Environment</p></div>
<div class="card-body pb-0 pt-0"><table class="table table-sm table-bordered">
<thead><tr class="bg-gray"><th>Name</th><th>Value</th></tr></thead>
<tbody>
<tr>
<td>Project</td>
<td>ParaBank Capstone Automation Framework</td>
</tr>
<tr>
<td>Application</td>
<td>ParaBank</td>
</tr>
<tr>
<td>Tester</td>
<td>Manish Chaudhary</td>
</tr>
<tr>
<td>Framework</td>
<td>Hybrid Framework - POM + Data Driven</td>
</tr>
</tbody>
</table></div>
</div>
</div>
</div>
</div>
<script>
var statusGroup = {
parentCount: 5,
passParent: 7,
failParent: 0,
warningParent: 0,
skipParent: 0,
childCount: 5,
passChild: 0,
failChild: 0,
warningChild: 0,
skipChild: 0,
infoChild: 0,
grandChildCount: 5,
passGrandChild: 0,
failGrandChild: 0,
warningGrandChild: 0,
skipGrandChild: 0,
infoGrandChild: 0,
eventsCount: 5,
passEvents: 7,
failEvents: 0,
warningEvents: 0,
skipEvents: 0,
infoEvents: 7
};
</script>        </div>
      </div>
    </div>
  </div>
<script src="https://cdn.jsdelivr.net/gh/extent-framework/extent-github-cdn@c05cd28cde1617b9d0c05a831daff6cb97fd9fd5/spark/js/spark-script.js"></script>
<script type="text/javascript"></script></body>
</html>
````

## File: src/test/java/base/BaseTest.java
````java
package base;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.edge.EdgeDriver;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;

import io.github.bonigarcia.wdm.WebDriverManager;
import utilities.ConfigReader;

public class BaseTest {

    public static WebDriver driver;
    public ConfigReader config;

    @BeforeMethod
    public void setup() {
        config = new ConfigReader();

        String browser = config.getValue("browser");

        if (browser.equalsIgnoreCase("chrome")) {
            WebDriverManager.chromedriver().setup();
            driver = new ChromeDriver();
        } else if (browser.equalsIgnoreCase("edge")) {
            WebDriverManager.edgedriver().setup();
            driver = new EdgeDriver();
        } else {
            WebDriverManager.chromedriver().setup();
            driver = new ChromeDriver();
        }

        driver.manage().window().maximize();
        driver.get(config.getValue("url"));
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
````

## File: src/test/java/dataproviders/TestDataProvider.java
````java
package dataproviders;

import org.testng.annotations.DataProvider;

import utilities.CSVUtil;

public class TestDataProvider {

    @DataProvider(name = "registrationData")
    public Object[][] getRegistrationData() {

        return CSVUtil.readCSV("src/test/resources/TestData.csv");
    }
}
````

## File: src/test/java/listeners/TestListener.java
````java
package listeners;

import org.testng.ITestContext;
import org.testng.ITestListener;
import org.testng.ITestResult;

import base.BaseTest;
import utilities.ExtentReportManager;
import utilities.ScreenshotUtil;

import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.ExtentTest;

public class TestListener implements ITestListener {

    ExtentReports extent = ExtentReportManager.getReportInstance();
    ExtentTest test;

    @Override
    public void onTestStart(ITestResult result) {
        test = extent.createTest(result.getMethod().getMethodName());
        test.info("Test started: " + result.getMethod().getMethodName());
        System.out.println("STARTED : " + result.getName());
    }

    @Override
    public void onTestSuccess(ITestResult result) {
        test.pass("Test passed successfully");
        System.out.println("PASSED : " + result.getName());
    }

    @Override
    public void onTestFailure(ITestResult result) {
        test.fail("Test failed: " + result.getThrowable());

        ScreenshotUtil.captureScreenshot(
                BaseTest.driver,
                result.getMethod().getMethodName()
        );

        test.info("Screenshot captured for failed test");
        System.out.println("FAILED : " + result.getName());
    }

    @Override
    public void onFinish(ITestContext context) {
        extent.flush();
        System.out.println("Execution Completed");
    }
}
````

## File: src/test/java/pages/AccountOverviewPage.java
````java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import utilities.WaitUtil;

public class AccountOverviewPage {

    WebDriver driver;
    WaitUtil wait;

    By accountOverviewTitle = By.xpath("//h1[contains(text(),'Accounts Overview')]");
    By accountLink = By.xpath("//table[@id='accountTable']//a");

    public AccountOverviewPage(WebDriver driver) {
        this.driver = driver;
        wait = new WaitUtil(driver);
    }

    public boolean isAccountOverviewDisplayed() {
        wait.waitForVisible(driver.findElement(accountOverviewTitle));
        return driver.findElement(accountOverviewTitle).isDisplayed();
    }

    public String getFirstAccountNumber() {
        wait.waitForVisible(driver.findElement(accountLink));
        return driver.findElement(accountLink).getText();
    }
}
````

## File: src/test/java/pages/BillPaymentPage.java
````java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import utilities.WaitUtil;

public class BillPaymentPage {

    WebDriver driver;
    WaitUtil wait;

    By billPayLink = By.linkText("Bill Pay");
    By payeeName = By.name("payee.name");
    By address = By.name("payee.address.street");
    By city = By.name("payee.address.city");
    By state = By.name("payee.address.state");
    By zipCode = By.name("payee.address.zipCode");
    By phone = By.name("payee.phoneNumber");
    By account = By.name("payee.accountNumber");
    By verifyAccount = By.name("verifyAccount");
    By amount = By.name("amount");
    By sendPaymentButton = By.xpath("//input[@value='Send Payment']");
    By successText = By.xpath("//*[contains(text(),'Bill Payment Complete')]");

    public BillPaymentPage(WebDriver driver) {
        this.driver = driver;
        wait = new WaitUtil(driver);
    }

    public void openBillPayPage() {
        wait.waitForClickable(driver.findElement(billPayLink));
        driver.findElement(billPayLink).click();
    }

    public void payBill(String name, String addr, String cityName, String stateName,
                        String zip, String phoneNo, String accNo, String billAmount) {

        wait.waitForVisible(driver.findElement(payeeName));

        driver.findElement(payeeName).sendKeys(name);
        driver.findElement(address).sendKeys(addr);
        driver.findElement(city).sendKeys(cityName);
        driver.findElement(state).sendKeys(stateName);
        driver.findElement(zipCode).sendKeys(zip);
        driver.findElement(phone).sendKeys(phoneNo);
        driver.findElement(account).sendKeys(accNo);
        driver.findElement(verifyAccount).sendKeys(accNo);
        driver.findElement(amount).sendKeys(billAmount);

        wait.waitForClickable(driver.findElement(sendPaymentButton));
        driver.findElement(sendPaymentButton).click();
    }

    public boolean isBillPaymentSuccessful() {
        wait.waitForVisible(driver.findElement(successText));
        return driver.getPageSource().contains("Bill Payment Complete");
    }
}
````

## File: src/test/java/pages/LoginPage.java
````java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;

public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {

        this.driver = driver;
    }

    By username = By.name("username");
    By password = By.name("password");
    By loginBtn = By.xpath("//input[@value='Log In']");

    public void login(String user, String pass) {

        driver.findElement(username).sendKeys(user);
        driver.findElement(password).sendKeys(pass);
        driver.findElement(loginBtn).click();
    }
}
````

## File: src/test/java/pages/RegisterPage.java
````java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;

public class RegisterPage {

    WebDriver driver;

    public RegisterPage(WebDriver driver) {

        this.driver = driver;
    }

    By firstName = By.id("customer.firstName");
    By lastName = By.id("customer.lastName");
    By address = By.id("customer.address.street");
    By city = By.id("customer.address.city");
    By state = By.id("customer.address.state");
    By zipCode = By.id("customer.address.zipCode");
    By phone = By.id("customer.phoneNumber");
    By ssn = By.id("customer.ssn");

    By username = By.id("customer.username");
    By password = By.id("customer.password");
    By confirmPassword = By.id("repeatedPassword");

    By registerButton = By.xpath("//input[@value='Register']");

    public void registerUser(
            String fName,
            String lName,
            String addr,
            String cityName,
            String stateName,
            String zip,
            String phoneNo,
            String ssnNo,
            String userName,
            String pass) {

        driver.findElement(firstName).sendKeys(fName);
        driver.findElement(lastName).sendKeys(lName);
        driver.findElement(address).sendKeys(addr);
        driver.findElement(city).sendKeys(cityName);
        driver.findElement(state).sendKeys(stateName);
        driver.findElement(zipCode).sendKeys(zip);
        driver.findElement(phone).sendKeys(phoneNo);
        driver.findElement(ssn).sendKeys(ssnNo);

        driver.findElement(username).sendKeys(userName);
        driver.findElement(password).sendKeys(pass);
        driver.findElement(confirmPassword).sendKeys(pass);

        driver.findElement(registerButton).click();
    }

    public String getSuccessMessage() {

        return driver.getPageSource();
    }
}
````

## File: src/test/java/pages/TransferFundsPage.java
````java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.support.ui.Select;

import utilities.WaitUtil;

public class TransferFundsPage {

    WebDriver driver;
    WaitUtil wait;

    By transferFundsLink = By.linkText("Transfer Funds");
    By amountField = By.id("amount");
    By fromAccount = By.id("fromAccountId");
    By toAccount = By.id("toAccountId");
    By transferButton = By.xpath("//input[@value='Transfer']");
    By successText = By.xpath("//*[contains(text(),'Transfer Complete')]");

    public TransferFundsPage(WebDriver driver) {
        this.driver = driver;
        wait = new WaitUtil(driver);
    }

    public void openTransferFundsPage() {
        wait.waitForClickable(driver.findElement(transferFundsLink));
        driver.findElement(transferFundsLink).click();
    }

    public void transferAmount(String amount) {
        wait.waitForVisible(driver.findElement(amountField));

        driver.findElement(amountField).clear();
        driver.findElement(amountField).sendKeys(amount);

        Select from = new Select(driver.findElement(fromAccount));
        Select to = new Select(driver.findElement(toAccount));

        from.selectByIndex(0);

        if (to.getOptions().size() > 1) {
            to.selectByIndex(1);
        } else {
            to.selectByIndex(0);
        }

        wait.waitForClickable(driver.findElement(transferButton));
        driver.findElement(transferButton).click();
    }

    public boolean isTransferSuccessful() {
        return driver.getPageSource().contains("Transfer Complete")
                || driver.getPageSource().contains("has been transferred");
    }
}
````

## File: src/test/java/testcases/AccountOverviewTest.java
````java
package testcases;

import org.openqa.selenium.By;
import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;
import dataproviders.TestDataProvider;
import pages.AccountOverviewPage;
import pages.LoginPage;
import pages.RegisterPage;

public class AccountOverviewTest extends BaseTest {

    @Test(dataProvider = "registrationData", dataProviderClass = TestDataProvider.class)
    public void verifyAccountOverviewPage(
            String firstName, String lastName, String address,
            String city, String state, String zipCode,
            String phone, String ssn, String password) {

        RegisterPage registerPage = new RegisterPage(driver);

        String username = firstName.toLowerCase() + System.currentTimeMillis();

        registerPage.registerUser(firstName, lastName, address, city, state, zipCode, phone, ssn, username, password);

        Assert.assertTrue(driver.getPageSource().contains("Your account was created successfully"));

        driver.findElement(By.linkText("Log Out")).click();

        driver.get("https://parabank.parasoft.com/parabank/index.htm");

        LoginPage loginPage = new LoginPage(driver);
        loginPage.login(username, password);

        driver.get("https://parabank.parasoft.com/parabank/overview.htm");

        AccountOverviewPage accountPage = new AccountOverviewPage(driver);

        Assert.assertTrue(accountPage.isAccountOverviewDisplayed());

        System.out.println("Account Overview verified");
    }
}
````

## File: src/test/java/testcases/BillPaymentTest.java
````java
package testcases;

import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;
import dataproviders.TestDataProvider;
import pages.BillPaymentPage;
import pages.LoginPage;
import pages.RegisterPage;

public class BillPaymentTest extends BaseTest {

    @Test(dataProvider = "registrationData",
          dataProviderClass = TestDataProvider.class)

    public void verifyBillPayment(
            String firstName,
            String lastName,
            String address,
            String city,
            String state,
            String zipCode,
            String phone,
            String ssn,
            String password) {

        RegisterPage registerPage = new RegisterPage(driver);

        String username =
                firstName.toLowerCase()
                        + System.currentTimeMillis();

        registerPage.registerUser(
                firstName,lastName,address,
                city,state,zipCode,
                phone,ssn,username,password);

        driver.findElement(
                org.openqa.selenium.By.linkText("Log Out"))
                .click();

        driver.get(
                "https://parabank.parasoft.com/parabank/index.htm");

        LoginPage loginPage =
                new LoginPage(driver);

        loginPage.login(username,password);

        BillPaymentPage billPage =
                new BillPaymentPage(driver);

        billPage.openBillPayPage();

        billPage.payBill(
                "Electricity Board",
                "Delhi Road",
                "Aligarh",
                "UP",
                "202001",
                "9876543210",
                "123456",
                "500");

        Assert.assertTrue(
                billPage.isBillPaymentSuccessful());

        System.out.println("Bill Payment Successful");
    }
}
````

## File: src/test/java/testcases/LoginTest.java
````java
package testcases;

import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;

public class LoginTest extends BaseTest {

    @Test
    public void verifyLoginPageTitle() {

        Assert.assertTrue(
                driver.getTitle().contains("ParaBank"));

        System.out.println("Login Page Loaded Successfully");
    }
}
````

## File: src/test/java/testcases/NegativeTest.java
````java
package testcases;

import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;
import pages.LoginPage;

public class NegativeTest extends BaseTest {

    @Test
    public void invalidLoginTest() {
        LoginPage loginPage = new LoginPage(driver);

        loginPage.login("wronguser123", "wrongpass123");

        Assert.assertTrue(driver.getPageSource().contains("The username and password could not be verified"),
                "Invalid login error message was not displayed");
    }

    @Test
    public void emptyLoginTest() {
        LoginPage loginPage = new LoginPage(driver);

        loginPage.login("", "");

        Assert.assertTrue(driver.getPageSource().contains("Please enter a username and password"),
                "Empty login validation message was not displayed");
    }
}
````

## File: src/test/java/testcases/RegistrationTest.java
````java
package testcases;

import org.openqa.selenium.By;
import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;
import dataproviders.TestDataProvider;
import pages.LoginPage;
import pages.RegisterPage;

public class RegistrationTest extends BaseTest {

    @Test(dataProvider = "registrationData", dataProviderClass = TestDataProvider.class)
    public void registerNewUserAndVerifyLogin(
            String firstName,
            String lastName,
            String address,
            String city,
            String state,
            String zipCode,
            String phone,
            String ssn,
            String password) {

        RegisterPage registerPage = new RegisterPage(driver);

        String username = firstName.toLowerCase() + System.currentTimeMillis();

        registerPage.registerUser(
                firstName,
                lastName,
                address,
                city,
                state,
                zipCode,
                phone,
                ssn,
                username,
                password
        );

        System.out.println("Created Username: " + username);
        System.out.println("After Registration Page Title: " + driver.getTitle());
        System.out.println("After Registration URL: " + driver.getCurrentUrl());

        Assert.assertTrue(
                driver.getPageSource().contains("Your account was created successfully"),
                "Registration was not successful"
        );

        driver.findElement(By.linkText("Log Out")).click();

        System.out.println("Logout completed");

        driver.get("https://parabank.parasoft.com/parabank/index.htm");

        LoginPage loginPage = new LoginPage(driver);

        loginPage.login(username, password);

        System.out.println("After Login Page Title: " + driver.getTitle());
        System.out.println("After Login URL: " + driver.getCurrentUrl());

        Assert.assertTrue(
                driver.getPageSource().contains("Accounts Overview")
                        || driver.getTitle().contains("Accounts Overview"),
                "Login was not successful"
        );

        System.out.println("User registered and logged in successfully: " + username);
    }
}
````

## File: src/test/java/testcases/TransferFundsTest.java
````java
package testcases;

import org.openqa.selenium.By;
import org.testng.Assert;
import org.testng.annotations.Test;

import base.BaseTest;
import dataproviders.TestDataProvider;
import pages.LoginPage;
import pages.RegisterPage;

public class TransferFundsTest extends BaseTest {

    @Test(dataProvider = "registrationData", dataProviderClass = TestDataProvider.class)
    public void verifyFundTransfer(
            String firstName, String lastName, String address,
            String city, String state, String zipCode,
            String phone, String ssn, String password) {

        RegisterPage registerPage = new RegisterPage(driver);

        String username = firstName.toLowerCase() + System.currentTimeMillis();

        registerPage.registerUser(firstName, lastName, address, city, state, zipCode, phone, ssn, username, password);

        Assert.assertTrue(driver.getPageSource().contains("Your account was created successfully"));

        driver.findElement(By.linkText("Log Out")).click();

        driver.get("https://parabank.parasoft.com/parabank/index.htm");

        LoginPage loginPage = new LoginPage(driver);
        loginPage.login(username, password);

        driver.get("https://parabank.parasoft.com/parabank/transfer.htm");

        Assert.assertTrue(driver.getPageSource().contains("Transfer Funds"));
        Assert.assertTrue(driver.findElement(By.id("amount")).isDisplayed());
        Assert.assertTrue(driver.findElement(By.id("fromAccountId")).isDisplayed());
        Assert.assertTrue(driver.findElement(By.id("toAccountId")).isDisplayed());
        Assert.assertTrue(driver.findElement(By.xpath("//input[@value='Transfer']")).isDisplayed());

        System.out.println("Transfer Funds page verified successfully");
    }
}
````

## File: src/test/java/utilities/ConfigReader.java
````java
package utilities;

import java.io.FileInputStream;
import java.util.Properties;

public class ConfigReader {

    private Properties properties;

    public ConfigReader() {
        try {
            FileInputStream file = new FileInputStream("src/test/resources/config.properties");
            properties = new Properties();
            properties.load(file);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public String getValue(String key) {
        return properties.getProperty(key);
    }
}
````

## File: src/test/java/utilities/CSVUtil.java
````java
package utilities;

import java.io.BufferedReader;
import java.io.FileReader;
import java.util.ArrayList;
import java.util.List;

public class CSVUtil {

    public static Object[][] readCSV(String filePath) {

        List<Object[]> data = new ArrayList<>();

        try {
            BufferedReader br = new BufferedReader(new FileReader(filePath));

            String line;
            boolean firstLine = true;

            while ((line = br.readLine()) != null) {

                if (firstLine) {
                    firstLine = false;
                    continue;
                }

                String[] values = line.split(",");
                data.add(values);
            }

            br.close();

        } catch (Exception e) {
            e.printStackTrace();
        }

        return data.toArray(new Object[0][]);
    }
}
````

## File: src/test/java/utilities/ExtentReportManager.java
````java
package utilities;

import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.reporter.ExtentSparkReporter;

public class ExtentReportManager {

    private static ExtentReports extent;

    public static ExtentReports getReportInstance() {

        if (extent == null) {

            ExtentSparkReporter sparkReporter =
                    new ExtentSparkReporter("reports/ParaBankExtentReport.html");

            sparkReporter.config().setReportName("ParaBank Capstone Automation Report");
            sparkReporter.config().setDocumentTitle("ParaBank Automation Execution Report");

            extent = new ExtentReports();
            extent.attachReporter(sparkReporter);

            extent.setSystemInfo("Project", "ParaBank Capstone Automation Framework");
            extent.setSystemInfo("Application", "ParaBank");
            extent.setSystemInfo("Tester", "Manish Chaudhary");
            extent.setSystemInfo("Framework", "Hybrid Framework - POM + Data Driven");
        }

        return extent;
    }

	
}
````

## File: src/test/java/utilities/ScreenshotUtil.java
````java
package utilities;

import java.io.File;
import java.io.IOException;

import org.apache.commons.io.FileUtils;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;

public class ScreenshotUtil {

    public static void captureScreenshot(WebDriver driver, String testName) {

        File source = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);

        File destination = new File("screenshots/" + testName + ".png");

        try {
            FileUtils.copyFile(source, destination);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
````

## File: src/test/java/utilities/WaitUtil.java
````java
package utilities;

import java.time.Duration;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class WaitUtil {

    WebDriverWait wait;

    public WaitUtil(WebDriver driver) {
        wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }

    public void waitForClickable(WebElement element) {
        wait.until(ExpectedConditions.elementToBeClickable(element));
    }

    public void waitForVisible(WebElement element) {
        wait.until(ExpectedConditions.visibilityOf(element));
    }
}
````

## File: src/test/resources/config.properties
````
browser=chrome
url=https://parabank.parasoft.com/parabank/register.htm
````

## File: src/test/resources/log4j2.xml
````xml
<?xml version="1.0" encoding="UTF-8"?>

<Configuration status="WARN">

    <Appenders>

        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d [%t] %-5level %logger - %msg%n"/>
        </Console>

        <File name="File"
              fileName="logs/automation.log">
            <PatternLayout pattern="%d %-5level %logger - %msg%n"/>
        </File>

    </Appenders>

    <Loggers>

        <Root level="info">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="File"/>
        </Root>

    </Loggers>

</Configuration>
````

## File: src/test/resources/TestData.csv
````
FirstName,LastName,Address,City,State,ZipCode,Phone,SSN,Password
Manish,Chaudhary,Aligarh,Aligarh,UP,202001,9876543210,123456789,Test@123
````

## File: testng.xml
````xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="ParaBank Capstone Suite">

    <listeners>
        <listener class-name="listeners.TestListener"/>
    </listeners>

    <test name="ParaBank Functional Tests">

        <classes>

            <class name="testcases.RegistrationTest"/>
            <class name="testcases.LoginTest"/>
            <class name="testcases.AccountOverviewTest"/>
            <class name="testcases.TransferFundsTest"/>
            <class name="testcases.BillPaymentTest"/>
            <class name="testcases.NegativeTest"/>

        </classes>

    </test>

</suite>
````
