# Testing Policy

**Version:** 1.0  
**Date:** July 2026  
**Project:** AutoFlow Trade Simulator

---

## 1. Introduction

This document defines the testing standards, procedures, and responsibilities for the AutoFlow Trade Simulator project. It establishes a consistent approach to planning, executing, documenting, and reviewing testing activities to ensure software quality, reliability, and compliance with project requirements.

---

## 2. Testing Objectives

- Detect defects and errors early in the development process
- Ensure the system satisfies its functional and non-functional requirements
- Prevent regressions when code changes are made
- Build confidence in the codebase before deployment
- Meet the coverage targets defined in this policy

---

## 3. Testing Types

### 3.1 Unit Testing

Unit tests focus on individual functions, methods, or classes in isolation. External dependencies (databases, APIs, file systems) are mocked to ensure tests are fast, deterministic, and pinpoint exactly where a bug exists.

**Scope:**
- Backend: All service methods, utility functions, and validation logic
- Frontend: Utility functions, data transformations, and component logic

### 3.2 Integration Testing

Integration tests verify that components work together correctly. Tests use FastAPI's `TestClient` to call real API endpoints, a dedicated test database, and seeded test data.

**Scope:**
- API endpoint behaviour
- Database interactions (CRUD operations)
- Authentication and authorisation flows
- Trade execution (buy/sell)
- Portfolio management

### 3.3 End-to-End (E2E) Testing

E2E tests simulate real user interactions in a browser. They test complete user journeys from start to finish.

**Scope (Critical Flows):**
- User registration → login → dashboard
- Login → buy a stock
- Login → sell a stock
- Login → view portfolio
- Login → view transaction history

### 3.4 Performance Testing

Performance tests measure system responsiveness, stability, and scalability under load.

**Scope:**
- API response times under load (k6)
- Frontend performance and Core Web Vitals (Lighthouse)
- Baseline established in Sprint 1; regression checks run periodically

### 3.5 Accessibility Testing

Accessibility tests ensure the application is usable by people with disabilities and complies with WCAG 2.2 AA standards.

**Scope:**
- Colour contrast
- Keyboard navigation
- Focus indicators
- Screen reader compatibility

---

## 4. Testing Tools

| Tool | Purpose | Where Used |
|------|---------|------------|
| **pytest** | Unit and integration testing | Backend (FastAPI) |
| **pytest-cov** | Coverage reporting | Backend |
| **Jest** | Unit testing | Frontend (React/Next.js) |
| **Jest --coverage** | Coverage reporting | Frontend |
| **Playwright** | End-to-end testing | Full system |
| **k6** | Performance testing | API endpoints |
| **Lighthouse** | Performance and accessibility auditing | Frontend pages |

---

## 5. Coverage Targets

| Test Type | Coverage Target |
|-----------|-----------------|
| **Unit Tests** | >80% |
| **Integration Tests** | >70% |
| **E2E Tests** | Critical flows only |
| **Performance Tests** | Baseline established |
| **Accessibility Tests** | Lighthouse score >90 |

Coverage is measured using pytest-cov (backend) and Jest --coverage (frontend). Coverage reports are generated locally and will be integrated into CI when the pipeline is implemented.

---

## 6. Testing Strategies

### 6.1 Unit Testing Strategy

- Tests are written alongside code (TDD is encouraged but not enforced)
- All new code must include unit tests
- Dependencies are mocked to isolate the unit under test
- The AAA pattern (Arrange-Act-Assert) is used for test structure

### 6.2 Integration Testing Strategy

- Tests use FastAPI's `TestClient` to call real API endpoints
- A dedicated test database is used (separate from development)
- Test data is seeded before each test
- External APIs are mocked to avoid rate limits and costs

### 6.3 E2E Testing Strategy

- Only critical user journeys are tested (5 flows maximum)
- Tests run in a real browser (Chromium, Firefox, WebKit)
- Tests use a dedicated test user account
- E2E tests run before releases, not on every commit

### 6.4 Performance Testing Strategy

- A baseline was established in Sprint 1 (k6 + Lighthouse)
- Performance tests run weekly or before major releases
- Key metrics: p95 response time <500ms, error rate <1%
- Lighthouse scores are tracked in the performance baseline report

### 6.5 Regression Testing Strategy

- All unit and integration tests run on every code change
- E2E tests run before releases
- Performance tests run periodically (weekly or before releases)
- New features must include tests to prevent regressions

---

## 7. Testing Workflow

### 7.1 Local Testing

Developers run tests locally before committing code:

```bash
npm run test          # Runs all backend tests
npm run test:frontend # Runs frontend tests
npm run test:stock-poller #Runs stock poller test
```

### 7.2 CI Testing

When the CI/CD pipeline is set up, tests will run automatically on:

- All pull requests to `develop` and `main` branches
- All pushes to `main`

If tests fail or coverage drops below the required threshold, the PR cannot be merged.

---

## 8. Test Data Strategy

- **Seeded Data:** Pre-defined data for consistent, repeatable tests
- **Factory Pattern:** Programmatically create test entities
- **Mock External APIs:** Mock external services to avoid rate limits and costs
- **Test Database:** Dedicated database for integration tests

**Principles:**
- Tests do not depend on production data
- Tests are repeatable and deterministic
- Tests clean up after themselves

---

## 9. Defect Management

### 9.1 Bug Tracking

All defects are tracked using **GitHub Issues**.

### 9.2 Bug Severity Levels

| Severity | Description | Example |
|----------|-------------|---------|
| **Critical** | System crash, data loss, security breach | Unable to log in, trade execution fails |
| **High** | Major feature broken, workaround difficult | Portfolio not displaying correctly |
| **Medium** | Feature partially broken, workaround exists | Transaction history not showing all data |
| **Low** | Minor issue, cosmetic, no functionality impact | Colour contrast issue, typo |

### 9.3 Bug Workflow

| Step | Description |
|------|-------------|
| **1. Report** | Issue created with description + steps to reproduce |
| **2. Triage** | Issue prioritised by severity |
| **3. Assign** | Issue assigned to a developer |
| **4. Fix** | Developer creates PR with fix + tests |
| **5. Review** | PR reviewed by another team member |
| **6. Verify** | Tests pass, issue is closed |

---

## 10. Roles and Responsibilities

| Role | Responsibility |
|------|----------------|
| **All Developers** | Write unit and integration tests for their own code; maintain tests when code changes; run tests locally before committing |
| **Testing Coordinator (Dillon)** | Coordinate testing efforts; draft and maintain Testing Policy; set up E2E tests; ensure coverage targets are met |
| **Frontend Developer (Michael)** | Ensure frontend tests (Jest) are maintained |
| **Backend Developers** | Ensure backend tests (pytest) are maintained |
| **Team Lead** | Ensure CI/CD pipeline runs tests; enforce quality gates |

---

## 11. Test Execution and Reporting

### 11.1 Local Commands

| Command | What It Does |
|---------|--------------|
| `npm run test` | Runs all backend tests |
| `npm run test:frontend` | Runs Jest tests |
| `pytest --cov=app` | Runs backend tests with coverage |

### 11.2 Coverage Reporting

| Tool | Command | Output |
|------|---------|--------|
| **pytest-cov** | `pytest --cov=app --cov-report=html` | HTML report in `htmlcov/` |
| **Jest --coverage** | `npm test -- --coverage` | Report in `coverage/` |

### 11.3 Performance Reporting

| Tool | Command | Output |
|------|---------|--------|
| **k6** | `k6 run performance-baseline.js` | Terminal output + JSON summary |
| **Lighthouse** | Via Chrome DevTools or Lighthouse CI | HTML/JSON reports |

---

## 12. Acceptance Criteria

| Test Type | Condition |
|-----------|-----------|
| **Unit Tests** | All assertions pass; coverage >80% |
| **Integration Tests** | All assertions pass; coverage >70% |
| **E2E Tests** | All critical user flows complete successfully |
| **Performance Tests** | p95 response time <500ms; error rate <1% |
| **Accessibility Tests** | Lighthouse score >90; WCAG 2.2 AA compliance |

---

## 13. Planned Improvements

| Area | Planned Enhancement | Sprint |
|------|---------------------|--------|
| **CI/CD** | GitHub Actions pipeline with automated test execution | 4/5 |
| **E2E** | Playwright E2E test suite for critical flows | 4/5 |
| **Coverage** | Coverage reporting in CI (Coveralls/Codecov) | 4/5 |
| **Staging** | Staging environment for pre-production testing | Future |
| **Performance** | Automated performance testing in CI | Future |

---

## 14. References

- [Demo 2 Instructions - COS301_Demo2_Instructions.pdf]
- [Sprint 1 Performance Baseline Report]
- [Project SRS - Software Requirements Specification]
- [Project SAS - Software Architecture Specification]

---

*Document prepared for Demo 2 – July 2026*