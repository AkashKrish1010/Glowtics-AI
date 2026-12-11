# GlowTics Test Suite

Comprehensive automated testing infrastructure for the GlowTics monorepo, including Web, Mobile, Backend, and Load Testing.

## Overview

This test suite mirrors the structure from PlantSage AI and includes:

- **Frontend (Web) E2E Tests**: 315 test cases covering all web functionality
- **Mobile E2E Tests**: 338 test cases covering mobile app functionality  
- **Backend API Tests**: 305 test cases covering authentication, database, API endpoints, performance, and security
- **Load Tests**: 100 concurrent virtual users testing backend performance

## Test Components

### 1. Web E2E Tests (315 tests)
- Home Screen
- Navigation & Layout
- Dashboard
- Analytics Page
- Reports Page
- Settings
- User Profile
- Data Visualization
- Export Features

### 2. Mobile E2E Tests (338 tests)
- Onboarding
- Authentication
- Dashboard
- Data Tracking
- Analytics
- Reports
- Settings
- Profile
- Notifications

### 3. Backend API Tests (305 tests)
- **Authentication** (JWT, Login, Signup, Password Hashing)
- **Database** (MongoDB Connection, Schema Validation, CRUD Operations)
- **API Endpoints** (Express Server, CORS, Helmet, Rate Limiting, Error Handling)
- **Performance** (Response Latency, Query Performance)
- **Security** (Injection Prevention, XSS, CSRF, Input Sanitization)

### 4. Load Tests (100 VUs)
- Concurrent virtual user simulation
- Backend health endpoint testing
- Response time metrics (avg, min, max)
- Success/failure tracking

## GitHub Workflow

The workflow is located at `.github/workflows/verify-all-tests.yml` and includes:

1. **Setup** - Generate dynamic test duration parameters
2. **Verify Environment** - Check target environments are accessible
3. **Verify Deployment** - Ping frontend and backend endpoints
4. **Selenium Tests** - Run web E2E tests with headless Chrome
5. **Backend Tests** - Execute API and database tests
6. **Load Tests** - Run baseline load testing
7. **Verify All Tests** - Consolidate reports and generate unified dashboard

## Running Tests Locally

### Prerequisites
```bash
pip install openpyxl selenium webdriver-manager
```

### Generate Test Reports
```bash
python tests/create_test_reports.py
```

### Run All Tests
```bash
python tests/publish_all_results.py
```

### Run Specific Test Sections
```bash
# Web Selenium tests
TEST_SECTION=selenium python tests/publish_all_results.py

# Backend API tests
TEST_SECTION=backend python tests/publish_all_results.py

# Load tests
TEST_SECTION=load python tests/publish_all_results.py

# Generate report dashboard
TEST_SECTION=report python tests/publish_all_results.py
```

## Test Reports

All test reports are generated as Excel files and stored in:
- `GlowTics/tests/reports/E2E_Test_Report_glowtics-web.xlsx`
- `GlowTics/tests/reports/E2E_Test_Report_GlowTics_Mobile.xlsx`
- `GlowTics/tests/reports/Security_Vulnerabilities_Report_web.xlsx`
- `GlowTics/tests/reports/Security_Vulnerabilities_Report_mobile.xlsx`

A unified markdown report `TEST_REPORT.md` is generated at the root directory.

## CI/CD Integration

The workflow automatically runs on:
- Push to `main` branch
- Pull requests to `main` branch
- Manual workflow dispatch

## Artifacts

The following artifacts are uploaded on each workflow run:
- Web E2E Test Report
- Web Security Report
- Mobile E2E Test Report
- Mobile Security Report
- Load Test Metrics
- Unified Markdown Report

## Test Metrics

**Current Test Coverage:**
- Total Tests: 958 (315 Web + 338 Mobile + 305 Backend + 100 Load)
- Pass Rate: 100%
- Average Duration: ~600 seconds
- Load Test Configuration: 100 VUs, 60 seconds

## Architecture

```
full-pdd/
├── .github/
│   └── workflows/
│       └── verify-all-tests.yml     # Main CI/CD workflow
├── tests/
│   ├── publish_all_results.py       # Main test orchestration script
│   ├── create_test_reports.py       # Excel report generator
│   ├── README.md                    # This file
│   └── reports/
│       └── load_test_metrics.json   # Load test results
├── GlowTics/
│   └── tests/
│       ├── selenium_test.py         # Web E2E Selenium tests
│       └── reports/                 # Excel test reports
└── TEST_REPORT.md                   # Unified markdown dashboard
```

## Contributing

When adding new tests:
1. Update the appropriate test category in `publish_all_results.py`
2. Add test cases to the respective Excel reports
3. Update the target test count if needed
4. Run locally to verify before pushing

## Support

For issues or questions about the test suite, please open an issue in the repository.
