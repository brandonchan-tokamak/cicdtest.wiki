# CI/CD Robot Framework Implementation Guide

## Overview

This guide will help you set up Continuous Integration and Continuous Deployment (CI/CD) for Robot Framework tests in your repository using GitHub Actions.

## Table of Contents

1. [[Prerequisites](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#prerequisites)](#prerequisites)
2. [[Project Structure](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#project-structure)](#project-structure)
3. [[Setting Up GitHub Actions](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#setting-up-github-actions)](#setting-up-github-actions)
4. [[Configuration Options](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#configuration-options)](#configuration-options)
5. [[Viewing Test Results](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#viewing-test-results)](#viewing-test-results)
6. [[Best Practices](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#best-practices)](#best-practices)
7. [[Troubleshooting](https://claude.ai/chat/8c8711ff-8641-487d-b005-93bd1f13b96e#troubleshooting)](#troubleshooting)

## Prerequisites

Before implementing CI/CD for Robot Framework, ensure you have:

- Robot Framework installed in your project
- Test cases written in `.robot` files
- A `requirements.txt` file with all dependencies
- Basic understanding of GitHub Actions

## Project Structure

Based on your repository, here's the recommended structure:

```
cicdtest/
├── .github/
│   └── workflows/
│       └── robot-tests.yml
├── cicdtestrobotfw/
│   └── (your test files)
├── requirements.txt
├── dockerfile (optional)
└── README.md
```

## Setting Up GitHub Actions

### Step 1: Create Workflow Directory

Create the following directory structure if it doesn't exist:

```
.github/workflows/
```

### Step 2: Create Robot Framework Workflow

Create a file named `robot-tests.yml` in `.github/workflows/` with the following content:

```yaml
name: Robot Framework Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
    
    - name: Run Robot Framework tests
      run: |
        robot --outputdir reports cicdtestrobotfw/
    
    - name: Upload test results
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: robot-framework-reports
        path: reports/
    
    - name: Publish test report
      if: always()
      uses: joonvena/robotframework-reporter-action@v2.3
      with:
        report_path: reports/
```

### Step 3: Advanced Workflow with Browser Testing

For Selenium-based tests, use this enhanced workflow:

```yaml
name: Robot Framework Tests with Selenium

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * *'  # Run daily at midnight
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.10'
    
    - name: Install Chrome
      uses: browser-actions/setup-chrome@latest
    
    - name: Install ChromeDriver
      uses: nanasess/setup-chromedriver@v2
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
    
    - name: Run Robot Framework tests
      run: |
        robot --outputdir reports \
              --loglevel INFO \
              --variable BROWSER:headlesschrome \
              cicdtestrobotfw/
    
    - name: Upload test results
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: robot-framework-reports
        path: reports/
        retention-days: 30
    
    - name: Upload screenshots on failure
      if: failure()
      uses: actions/upload-artifact@v3
      with:
        name: failure-screenshots
        path: reports/selenium-screenshot-*.png
    
    - name: Publish test report
      if: always()
      uses: joonvena/robotframework-reporter-action@v2.3
      with:
        report_path: reports/
```

## Configuration Options

### Trigger Events

Control when tests run by modifying the `on:` section:

```yaml
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:  # Manual trigger
```

### Test Execution Options

Customize Robot Framework execution with various options:

```bash
robot --outputdir reports \
      --loglevel DEBUG \
      --include smoke \
      --exclude wip \
      --variable ENVIRONMENT:staging \
      --variable BROWSER:headlesschrome \
      cicdtestrobotfw/
```

Common options:
- `--include tag`: Run tests with specific tags
- `--exclude tag`: Skip tests with specific tags
- `--variable NAME:value`: Set variable values
- `--loglevel LEVEL`: Set log level (TRACE, DEBUG, INFO, WARN, ERROR)
- `--suite suite`: Run specific test suite
- `--test testname`: Run specific test

### Parallel Test Execution

For faster execution with multiple test suites:

```yaml
- name: Run Robot Framework tests in parallel
  run: |
    pabot --processes 4 \
          --outputdir reports \
          cicdtestrobotfw/
```

Ensure `robotframework-pabot` is in your `requirements.txt`.

## Viewing Test Results

### Accessing Reports

After workflow execution:

1. Go to the **Actions** tab in your GitHub repository
2. Click on the latest workflow run
3. Scroll to **Artifacts** section
4. Download `robot-framework-reports`
5. Open `report.html` in a browser

### GitHub Pages (Optional)

Publish reports to GitHub Pages for easy access:

```yaml
- name: Deploy to GitHub Pages
  if: always()
  uses: peaceiris/actions-gh-pages@v3
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: ./reports
    destination_dir: test-reports
```

Access at: `https://<username>.github.io/<repository>/test-reports/report.html`

## Best Practices

### 1. Requirements Management

Keep your `requirements.txt` updated and specific:

```txt
robotframework==6.1.1
robotframework-seleniumlibrary==6.1.0
robotframework-browser==17.5.0
robotframework-requests==0.9.5
robotframework-pabot==2.16.0
selenium==4.15.0
```

### 2. Test Organization

Structure tests with tags for better CI/CD control:

```robot
*** Settings ***
Documentation    Test suite for login functionality

*** Test Cases ***
Valid Login Test
    [Tags]    smoke    critical
    # test steps

Invalid Password Test
    [Tags]    regression
    # test steps
```

### 3. Environment Variables

Use GitHub Secrets for sensitive data:

```yaml
- name: Run tests
  env:
    USERNAME: ${{ secrets.TEST_USERNAME }}
    PASSWORD: ${{ secrets.TEST_PASSWORD }}
  run: |
    robot --variable USERNAME:${USERNAME} \
          --variable PASSWORD:${PASSWORD} \
          cicdtestrobotfw/
```

### 4. Notifications

Add Slack or email notifications on test failure:

```yaml
- name: Notify on failure
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: 'Robot Framework tests failed!'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### 5. Matrix Testing

Test across multiple environments:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python-version: ['3.9', '3.10', '3.11']
    steps:
      # ... test steps
```

## Troubleshooting

### Common Issues

**Issue: Tests timeout**
```yaml
- name: Run tests
  timeout-minutes: 30  # Add timeout
  run: robot cicdtestrobotfw/
```

**Issue: Browser not found**
```yaml
- name: Install Chrome
  run: |
    wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
    sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
    sudo apt-get update
    sudo apt-get install google-chrome-stable
```

**Issue: Dependencies conflict**
```bash
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt --no-cache-dir
```

**Issue: Headless browser failures**

Ensure proper browser options in your test:

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${BROWSER}    headlesschrome

*** Keywords ***
Open Browser To Login Page
    ${chrome_options}=    Evaluate    sys.modules['selenium.webdriver'].ChromeOptions()    sys, selenium.webdriver
    Call Method    ${chrome_options}    add_argument    --no-sandbox
    Call Method    ${chrome_options}    add_argument    --disable-dev-shm-usage
    Create Webdriver    Chrome    options=${chrome_options}
```

### Debug Mode

Enable debug logging for troubleshooting:

```yaml
- name: Run tests with debug
  run: |
    robot --loglevel DEBUG \
          --debugfile debug.txt \
          cicdtestrobotfw/
```

## Additional Resources

- [[Robot Framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)
- [[GitHub Actions Documentation](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)
- [[Robot Framework CI/CD Examples](https://github.com/robotframework/RobotDemo)](https://github.com/robotframework/RobotDemo)
- [[SeleniumLibrary Documentation](https://robotframework.org/SeleniumLibrary/)](https://robotframework.org/SeleniumLibrary/)

## Support

For issues specific to this repository, please open an issue in the GitHub issue tracker.