### Requirements.txt Management

Keep your `requirements.txt` updated with pinned versions for reproducibility:

```txt
robotframework==6.1.1
robotframework-seleniumlibrary==6.1.0
selenium==4.15.0
```

**To update to latest versions:**
```bash
pip install --upgrade robotframework robotframework-seleniumlibrary selenium
pip freeze > requirements.txt
```

**For parallel execution, add:**
```txt
robotframework-pabot==2.16.0
```

**Then update your workflow:**

```yaml
- name: Run tests in Docker container
  run: |
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      --network host \
      --shm-size=2gb \
      robot-tests:${{ github.sha }} \
      bash -c "
        python -m http.server 8000 &
        sleep 3
        cd cicdtestrobotfw
        pabot --processes 4 \
              --variable BROWSER:headlesschrome \
              --outputdir results regression/
      "
```

**Benefits of pabot:**
- 4x faster execution (with 4 processes)
- Each suite runs in parallel
- Results are automatically merged

### Multiple Test Stages

Run different test types in separate stages:

```yaml
jobs:
  smoke-tests:
    runs-on: ubuntu-latest
    steps:
      # ... checkout and build
      - name: Run smoke tests
        run: |
          docker run --rm \
            -v ${{ github.workspace }}:/workspace \
            --network host --shm-size=2gb \
            robot-tests:${{ github.sha }} \
            bash -c "
              python -m http.server 8000 &
              sleep 3
              cd cicdtestrobotfw
              robot --include smoke --outputdir results regression/
            "

  regression-tests:
    needs: smoke-tests
    runs-on: ubuntu-latest
    steps:
      # ... checkout and build
      - name: Run regression tests
        run: |
          docker run --rm \
            -v ${{ github.workspace }}:/workspace \
            --network host --shm-size=2gb \
            robot-tests:${{ github.sha }} \
            bash -c "
              python -m http.server 8000 &
              sleep 3
              cd cicdtestrobotfw
              robot --exclude smoke --outputdir results regression/
            "
```# CI/CD Robot Framework Implementation Guide

## Overview

This guide will help you set up Continuous Integration and Continuous Deployment (CI/CD) for Robot Framework tests in your repository using GitHub Actions with Docker.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Project Structure](#project-structure)
3. [Setting Up GitHub Actions](#setting-up-github-actions)
4. [Configuration Options](#configuration-options)
5. [Viewing Test Results](#viewing-test-results)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## 1. Prerequisites

Before implementing CI/CD for Robot Framework, ensure you have:

- Robot Framework installed in your project
- Test cases written in `.robot` files
- A `requirements.txt` file with all dependencies
- Basic understanding of GitHub Actions

## Project Structure

Based on your repository, here's the current structure:

```
cicdtest/
├── .github/
│   └── workflows/
│       └── main.yml              # Your GitHub Actions workflow
├── cicdtestrobotfw/
│   ├── regression/               # Your test suites
│   │   └── *.robot              # Robot Framework test files
│   └── results/                  # Test output directory (auto-generated)
│       ├── report.html
│       ├── log.html
│       └── output.xml
├── dockerfile                    # Docker configuration
├── requirements.txt              # Python dependencies
├── index.html                    # Local HTML file for testing
├── style.css                     # Supporting files
├── script.js
└── README.md
```

---

## 2. Setting Up GitHub Actions

### Step 1: Create Workflow Directory

Create the following directory structure if it doesn't exist:

```
.github/workflows/
```

### Step 2: Understanding Your Current Workflow

Your repository uses a Docker-based approach for running Robot Framework tests. The workflow file is located at `.github/workflows/main.yml`:

```yaml
name: Robot Framework Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:
  schedule:
    - cron: '0 18 * * *'  # Runs every day at 6:00 PM
    
jobs:
  robot-tests:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4
    
    - name: Build Docker image
      run: docker build -t robot-tests:${{ github.sha }} .
    
    - name: Run tests in Docker container
      run: |
        docker run --rm \
          -v ${{ github.workspace }}:/workspace \
          --network host \
          --shm-size=2gb \
          robot-tests:${{ github.sha }} \
          bash -c "
            # Start web server in background
            python -m http.server 8000 &
            sleep 3
            
            # Run Robot Framework tests with Chrome options
            cd cicdtestrobotfw
            robot --variable BROWSER:headlesschrome --outputdir results regression/
          "
      continue-on-error: true
    
    - name: Get current date
      id: date
      run: echo "TODAY=$(date +'%Y-%m-%d')" >> $GITHUB_OUTPUT
    
    - name: Upload test results
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: robot-test-${{ steps.date.outputs.TODAY }}
        path: cicdtestrobotfw/results/
```

### Workflow Breakdown

**Trigger Events:**
- `push` to main branch: Runs on every commit
- `pull_request` to main branch: Runs on PRs for validation
- `workflow_dispatch`: Allows manual triggering from GitHub UI
- `schedule`: Automatically runs daily at 6:00 PM UTC

**Key Components:**

1. **Docker Build**: Creates a Docker image tagged with the commit SHA for reproducibility
2. **Test Execution**: Runs tests inside a Docker container with:
   - Volume mounting for workspace access
   - Host network mode for local server testing
   - 2GB shared memory for Chrome browser
3. **Web Server**: Starts a Python HTTP server on port 8000 for testing local HTML files
4. **Test Results**: Uploads artifacts with date-stamped naming for easy tracking

### Step 3: Dockerfile Configuration

Your repository uses a Docker-based approach with the following `dockerfile`:

```dockerfile
FROM python:3.10.13-slim

RUN apt-get update && apt-get install -y \
    wget gnupg unzip \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | gpg --dearmor -o /usr/share/keyrings/google-chrome-keyring.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome-keyring.gpg] http://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

WORKDIR /workspace
CMD ["bash"]
```

**Dockerfile Breakdown:**

1. **Base Image**: Uses Python 3.10.13-slim for a lightweight, stable environment
2. **Chrome Installation**: 
   - Installs Google Chrome Stable using official repository
   - Uses proper GPG key handling for security
   - Cleans up apt lists to reduce image size
3. **Python Dependencies**: 
   - Copies and installs requirements early for better Docker layer caching
   - Uses `--no-cache-dir` to reduce image size
4. **Working Directory**: Sets `/workspace` as the working directory (matches your workflow volume mount)
5. **Default Command**: Uses `bash` allowing flexible command execution in your workflow

**Key Features:**
- ✅ Lightweight slim image reduces build time
- ✅ Proper GPG key handling for Chrome installation
- ✅ Layer caching optimization (requirements installed before copying all files)
- ✅ Chrome automatically includes ChromeDriver in newer versions
- ✅ Cleanup commands reduce final image size

---

## 3. Configuration Options

### Trigger Events

Your workflow is configured with multiple trigger events:

```yaml
on:
  push:
    branches: [ main ]           # Runs on every push to main
  pull_request:
    branches: [ main ]           # Runs on PRs targeting main
  schedule:
    - cron: '0 18 * * *'         # Runs daily at 6:00 PM UTC (2:00 AM Singapore time)
  workflow_dispatch:              # Manual trigger from GitHub UI
```

**To customize the schedule:**
- `'0 18 * * *'` - 6:00 PM UTC daily
- `'0 */6 * * *'` - Every 6 hours
- `'0 9 * * 1-5'` - 9:00 AM UTC, Monday-Friday
- Use [[crontab.guru](https://crontab.guru/)](https://crontab.guru) for help with cron expressions

### Test Execution Options

Your current workflow runs tests in the `regression/` folder within the Docker container. To customize test execution, modify the Robot Framework command in your workflow:

```bash
# Current command in your workflow
robot --variable BROWSER:headlesschrome --outputdir results regression/
```

**Customization Options:**

```bash
# Run specific test suites
robot --variable BROWSER:headlesschrome --outputdir results regression/suite_name.robot

# Run tests with specific tags
robot --include smoke --variable BROWSER:headlesschrome --outputdir results regression/

# Exclude certain tests
robot --exclude wip --variable BROWSER:headlesschrome --outputdir results regression/

# Set log level
robot --loglevel DEBUG --variable BROWSER:headlesschrome --outputdir results regression/

# Run specific test cases
robot --test "Test Case Name" --variable BROWSER:headlesschrome --outputdir results regression/

# Multiple variables
robot --variable BROWSER:headlesschrome \
      --variable ENVIRONMENT:staging \
      --variable TIMEOUT:30 \
      --outputdir results regression/
```

**Modify your workflow to use these options:**

```yaml
- name: Run tests in Docker container
  run: |
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      --network host \
      --shm-size=2gb \
      robot-tests:${{ github.sha }} \
      bash -c "
        python -m http.server 8000 &
        sleep 3
        cd cicdtestrobotfw
        robot --include smoke \
              --loglevel INFO \
              --variable BROWSER:headlesschrome \
              --outputdir results regression/
      "
```

### Docker Container Configuration

Your workflow uses Docker with specific configurations for optimal test execution:

```yaml
docker run --rm \
  -v ${{ github.workspace }}:/workspace \    # Mount workspace for file access
  --network host \                           # Use host network for local server access
  --shm-size=2gb \                          # Increase shared memory for Chrome
  robot-tests:${{ github.sha }}             # Use commit-specific image tag
```

**Key Parameters:**
- `--rm`: Automatically remove container after execution
- `-v`: Volume mount for accessing test files and saving results
- `--network host`: Allows container to access services on localhost:8000
- `--shm-size=2gb`: Prevents Chrome crashes due to insufficient shared memory

**To add environment variables:**

```yaml
docker run --rm \
  -v ${{ github.workspace }}:/workspace \
  --network host \
  --shm-size=2gb \
  -e TEST_ENV=staging \
  -e API_KEY=${{ secrets.API_KEY }} \
  robot-tests:${{ github.sha }}
```

---

## 4. Viewing Test Results

### Accessing Reports

Your workflow automatically uploads test results with date-stamped artifacts:

1. Go to the **Actions** tab in your GitHub repository
2. Click on the latest "Robot Framework Test" workflow run
3. Scroll to the **Artifacts** section at the bottom
4. Download the artifact named `robot-test-YYYY-MM-DD` (e.g., `robot-test-2025-10-06`)
5. Extract the ZIP file
6. Open `report.html` in your browser to view the test report

**Artifact Structure:**
```
robot-test-2025-10-06/
├── report.html      # Main test report with pass/fail status
├── log.html         # Detailed execution log with keywords
└── output.xml       # Machine-readable test results
```

### Understanding the Date-Stamped Naming

Your workflow uses a smart naming convention:

```yaml
- name: Get current date
  id: date
  run: echo "TODAY=$(date +'%Y-%m-%d')" >> $GITHUB_OUTPUT

- name: Upload test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: robot-test-${{ steps.date.outputs.TODAY }}
    path: cicdtestrobotfw/results/
```

This ensures:
- Easy identification of when tests were run
- Multiple test runs on the same day will overwrite (preventing clutter)
- Quick access to specific date's results

### Artifact Retention

By default, GitHub Actions keeps artifacts for 90 days. To customize:

```yaml
- name: Upload test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: robot-test-${{ steps.date.outputs.TODAY }}
    path: cicdtestrobotfw/results/
    retention-days: 30  # Keep for 30 days
```

---

## 5. Best Practices

### Dockerfile Optimization

Your current Dockerfile is already well-optimized! Here are some additional improvements you can consider:

**Current Dockerfile (Optimized):**
```dockerfile
FROM python:3.10.13-slim

RUN apt-get update && apt-get install -y \
    wget gnupg unzip \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | gpg --dearmor -o /usr/share/keyrings/google-chrome-keyring.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome-keyring.gpg] http://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

WORKDIR /workspace
CMD ["bash"]
```

**Optional Enhancements:**

```dockerfile
FROM python:3.10.13-slim

# Add labels for better image management
LABEL maintainer="your-email@example.com"
LABEL description="Robot Framework test environment with Chrome"
LABEL version="1.0"

# Install Chrome and dependencies in a single layer
RUN apt-get update && apt-get install -y \
    wget gnupg unzip \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | gpg --dearmor -o /usr/share/keyrings/google-chrome-keyring.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome-keyring.gpg] http://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

# Copy only requirements first for better caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Set working directory
WORKDIR /workspace

# Optional: Set environment variables
ENV PYTHONUNBUFFERED=1
ENV ROBOT_OPTIONS="--loglevel INFO"

CMD ["bash"]
```

**Why Your Dockerfile Works Well:**
- Uses specific Python version (3.10.13) for reproducibility
- Combines RUN commands to reduce layers
- Installs Chrome using modern GPG keyring method
- Removes apt lists to keep image small
- Leverages Docker layer caching by copying requirements.txt first
- Flexible CMD allows workflow to execute custom commands

### Test Organization with Tags

Structure your tests with tags to control execution in CI/CD:

```robot
*** Settings ***
Documentation    Regression test suite for login functionality
Library          SeleniumLibrary

*** Variables ***
${URL}           http://localhost:8000
${BROWSER}       headlesschrome

*** Test Cases ***
Valid Login Test
    [Tags]    smoke    critical    regression
    [Documentation]    Test successful login with valid credentials
    Open Browser    ${URL}/index.html    ${BROWSER}
    # test steps
    Close Browser

Invalid Password Test
    [Tags]    regression    negative
    [Documentation]    Test login failure with invalid password
    Open Browser    ${URL}/index.html    ${BROWSER}
    # test steps
    Close Browser

UI Layout Test
    [Tags]    ui    regression
    [Documentation]    Verify UI elements are displayed correctly
    Open Browser    ${URL}/index.html    ${BROWSER}
    # test steps
    Close Browser
```

**Run specific tags in your workflow:**

```yaml
# Run only smoke tests
robot --include smoke --variable BROWSER:headlesschrome --outputdir results regression/

# Run critical and smoke tests
robot --include criticalORsmoke --variable BROWSER:headlesschrome --outputdir results regression/

# Run everything except UI tests
robot --exclude ui --variable BROWSER:headlesschrome --outputdir results regression/
```

### Environment Variables and Secrets

Use GitHub Secrets for sensitive data in your Docker-based workflow:

**Step 1: Add secrets to GitHub**
1. Go to Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Add secrets like `TEST_USERNAME`, `TEST_PASSWORD`, `API_KEY`

**Step 2: Pass secrets to Docker container:**

```yaml
- name: Run tests in Docker container
  env:
    TEST_USERNAME: ${{ secrets.TEST_USERNAME }}
    TEST_PASSWORD: ${{ secrets.TEST_PASSWORD }}
    API_KEY: ${{ secrets.API_KEY }}
  run: |
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      --network host \
      --shm-size=2gb \
      -e TEST_USERNAME="${TEST_USERNAME}" \
      -e TEST_PASSWORD="${TEST_PASSWORD}" \
      -e API_KEY="${API_KEY}" \
      robot-tests:${{ github.sha }} \
      bash -c "
        python -m http.server 8000 &
        sleep 3
        cd cicdtestrobotfw
        robot --variable BROWSER:headlesschrome \
              --variable USERNAME:${TEST_USERNAME} \
              --variable PASSWORD:${TEST_PASSWORD} \
              --outputdir results regression/
      "
```

**Step 3: Use variables in Robot Framework:**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}         http://localhost:8000
${USERNAME}    %{TEST_USERNAME}
${PASSWORD}    %{TEST_PASSWORD}

*** Test Cases ***
Login Test
    Open Browser    ${URL}/index.html    headlesschrome
    Input Text      id:username    ${USERNAME}
    Input Text      id:password    ${PASSWORD}
    Click Button    id:login
    Close Browser
```

### Notifications on Test Failure

Add Slack notifications to your workflow:

```yaml
- name: Upload test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: robot-test-${{ steps.date.outputs.TODAY }}
    path: cicdtestrobotfw/results/

- name: Check test results
  id: test-results
  run: |
    if grep -q '"fail": 0' cicdtestrobotfw/results/output.xml; then
      echo "status=success" >> $GITHUB_OUTPUT
    else
      echo "status=failure" >> $GITHUB_OUTPUT
    fi

- name: Notify Slack on failure
  if: steps.test-results.outputs.status == 'failure'
  uses: slackapi/slack-github-action@v1.24.0
  with:
    payload: |
      {
        "text": "🔴 Robot Framework Tests Failed",
        "blocks": [
          {
            "type": "section",
            "text": {
              "type": "mrkdwn",
              "text": "*Robot Framework Tests Failed*\n<${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View Results>"
            }
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

**Email notifications:**

```yaml
- name: Send email on failure
  if: failure()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: "Robot Framework Tests Failed - ${{ github.repository }}"
    body: |
      Test run failed for commit ${{ github.sha }}
      View results: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
    to: your-team@example.com
    from: CI/CD Pipeline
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

---

## 6. Troubleshooting

### Common Issues

**Issue 1: Tests timeout in Docker**

```yaml
# Add timeout to prevent hanging
- name: Run tests in Docker container
  timeout-minutes: 30
  run: |
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      --network host \
      --shm-size=2gb \
      robot-tests:${{ github.sha }} \
      bash -c "
        python -m http.server 8000 &
        sleep 3
        cd cicdtestrobotfw
        robot --variable BROWSER:headlesschrome \
              --outputdir results regression/
      "
```

**Issue 2: Chrome crashes with "DevToolsActivePort file doesn't exist"**

Your Dockerfile already handles this well, but if you still encounter issues, ensure `--shm-size=2gb` is set in your Docker run command (already configured in your workflow).

**Issue 3: Cannot access localhost:8000 from tests**

Your workflow uses `--network host` which should work. If issues persist, try:

```bash
# Check if server is running
docker run --rm \
  -v ${{ github.workspace }}:/workspace \
  --network host \
  --shm-size=2gb \
  robot-tests:${{ github.sha }} \
  bash -c "
    python -m http.server 8000 &
    sleep 5
    curl http://localhost:8000 || echo 'Server not accessible'
    cd cicdtestrobotfw
    robot --variable BROWSER:headlesschrome --outputdir results regression/
  "
```

**Issue 4: Docker build fails**

```bash
# Clear Docker cache and rebuild
docker system prune -a
docker build --no-cache -t robot-tests:latest .
```

**Issue 5: Requirements installation fails**

Update your Dockerfile to handle pip upgrade:

```dockerfile
COPY requirements.txt .
RUN pip install --upgrade pip setuptools wheel \
    && pip install --no-cache-dir -r requirements.txt
```

**Issue 6: Tests fail only in CI, work locally**

Add debug output to your workflow:

```yaml
- name: Run tests in Docker container
  run: |
    docker run --rm \
      -v ${{ github.workspace }}:/workspace \
      --network host \
      --shm-size=2gb \
      robot-tests:${{ github.sha }} \
      bash -c "
        # Debug information
        echo '=== Environment Info ==='
        python --version
        google-chrome --version
        pip list | grep robot
        
        # Start server
        python -m http.server 8000 &
        sleep 3
        
        # Run tests with debug log
        cd cicdtestrobotfw
        robot --loglevel DEBUG \
              --variable BROWSER:headlesschrome \
              --outputdir results regression/
      "
```

**Issue 7: Browser options not working properly**

Ensure your Robot Framework tests use proper Chrome options:

```robot
*** Settings ***
Library    SeleniumLibrary

*** Keywords ***
Open Chrome Browser
    [Arguments]    ${url}
    ${chrome_options}=    Evaluate    sys.modules['selenium.webdriver'].ChromeOptions()    sys, selenium.webdriver
    Call Method    ${chrome_options}    add_argument    --headless
    Call Method    ${chrome_options}    add_argument    --no-sandbox
    Call Method    ${chrome_options}    add_argument    --disable-dev-shm-usage
    Call Method    ${chrome_options}    add_argument    --disable-gpu
    Create Webdriver    Chrome    options=${chrome_options}
    Go To    ${url}
```

Or use the simpler approach with SeleniumLibrary's built-in headless Chrome:

```robot
*** Test Cases ***
Simple Test
    Open Browser    http://localhost:8000    headlesschrome
    # Your test steps
    Close Browser
```

**Issue 8: Results not uploaded**

Your workflow already has `if: always()` which ensures uploads happen even on failure. If artifacts are missing:

```yaml
- name: Debug results directory
  if: always()
  run: |
    echo "=== Checking results directory ==="
    ls -la cicdtestrobotfw/results/ || echo "Results directory not found"
    find . -name "*.html" -o -name "output.xml"

- name: Upload test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: robot-test-${{ steps.date.outputs.TODAY }}
    path: cicdtestrobotfw/results/
    if-no-files-found: warn
```

---

## Additional Resources

- [[Robot Framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)
- [[GitHub Actions Documentation](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)
- [[Robot Framework CI/CD Examples](https://github.com/robotframework/RobotDemo)](https://github.com/robotframework/RobotDemo)
- [[SeleniumLibrary Documentation](https://robotframework.org/SeleniumLibrary/)](https://robotframework.org/SeleniumLibrary/)

## Support

For issues specific to this repository, please open an issue in the GitHub issue tracker.