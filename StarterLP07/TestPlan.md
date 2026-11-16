# Test Plan: North Vacation Booking Application

## Purpose of This Test Plan

This test plan outlines the strategy, scope, resources, schedule, risk controls, and quality gates required to validate the upcoming release of the North Vacation Booking application. Its goal is to align the development, QA, and product stakeholders on what will be tested, how defects will be identified and tracked, and what criteria must be met before the release is approved for deployment.

---

## 1. Test Context

| Section | Description |
| --- | --- |
| **Test Objectives** | 1. Verify that end users can accurately select a rental, configure valid check-in & check-out dates and guest counts, create bookings, and view their saved bookings without functional or state errors.<br>2. Confirm that input validation, boundary conditions, and interactive value controls increment, decrement, and reset prevent invalid reservations and handle edge cases gracefully. |
| **In Scope** | - Rental selection interface and listing details<br>- Check-in and check-out date selection and date-range validation<br>- Guest count input and increment (`+`), decrement (`-`), and reset controls<br>- Booking creation workflow and confirmation feedback<br>- Viewing the list/summary of created bookings<br>- UI state updates and client-side error messaging |
| **Out of Scope** | - Online payment processing, invoicing, and refund workflows<br>- User account registration, authentication, and password recovery<br>- Property host/admin management portal<br>- Third-party calendar synchronization <br>- Large-scale load, stress, or penetration testing |
| **Test Basis** | - North Vacation Booking functional requirements and user stories<br>- Application UI wireframes/specifications and acceptance criteria<br>- Frontend/backend source code and component specifications |
| **Assumptions & Constraints** | - **Constraint:** All test design, execution, defect verification, and sign-off must be completed within a 5-business-day (1-week) release window.<br>- **Assumption:** Feature-complete code will be deployed to a stable staging/test environment before Day 2 of the schedule, and developers will be available for rapid defect triage. |

---

## 2. Roles and Responsibilities

| Role | Responsibilities | When Involved | Communication |
| --- | --- | --- | --- |
| **QA Engineer / Tester** | Designs test cases and test data, writes automated component/E2E tests, executes manual exploratory and regression tests, logs and verifies defect fixes, and compiles the Test Completion Report. | Throughout the entire testing lifecycle (Days 1–5), from requirements review through release sign-off. | Communicates daily progress in stand-ups; logs and discusses defects directly with Developers; escalates blockers or scope risks to the Product Owner / Tech Lead. |
| **Frontend / Full-Stack Developer** | Writes and maintains unit/component tests, deploys builds to the staging environment, investigates and resolves reported defects, and supports root-cause analysis. | Before test execution (unit testing & build deployment) and during execution/regression (Days 2–5) for bug fixes. | Receives defect reports via GitHub Issues; collaborates with the QA Engineer to clarify expected behavior and confirm fixes. |
| **Product Owner / Project Lead** | Clarifies requirements and acceptance criteria, prioritizes defects based on business impact, reviews risk mitigations, and provides final go/no-go release sign-off. | During initial planning/requirements review (Day 1), defect triage checkpoints, and final release sign-off (Day 5). | Reviews daily status summaries and the Test Completion Report from the QA Engineer; aligns with Developers on release readiness. |

---

## 3. Test Approach

Testing will combine automated component/integration checks with structured manual functional and exploratory testing across key user flows.

### Test Levels, Types, and Techniques

- **Test Levels:**
  - *Component / Unit Testing:* Verifies isolated UI controls date pickers, guest counters, reset buttons, form validation logic.
  - *Integration Testing:* Verifies state synchronization between the booking form, booking state/store, and the "My Bookings" view.
  - *System / End-to-End (E2E) Testing:* Validates complete user journeys in a browser environment from rental selection to viewing confirmed bookings.
- **Test Types:**
  - *Functional Testing:* Confirms each feature behaves according to user stories and acceptance criteria.
  - *Usability & UI Validation Testing:* Ensures error messages, button states (disabled/enabled), and counter controls are intuitive and responsive across screen sizes.
  - *Regression Testing:* Re-executes core test cases after bug fixes to confirm no unintended side effects were introduced.
- **Test Techniques:**
  - *Equivalence Partitioning (EP):* Groups valid and invalid inputs valid future date ranges vs. past dates; valid guest counts within property capacity vs. zero/negative/excessive guests.
  - *Boundary Value Analysis (BVA):* Tests edge values such as 1-night minimum stays, same-day check-in & check-out, minimum guest count (1), maximum property guest capacity, and resetting counters from boundary states.
  - *State Transition Testing:* Verifies transitions across initial form state, modified inputs, reset actions, submitted booking state, and updated bookings list.

### Test Matrix & Deliverables

| Test Area | Test Level / Type | Technique | Manual or Automated | Deliverable |
| --- | --- | --- | --- | --- |
| Guest counter & value controls (`+`, `-`, Reset) | Component / Functional | Boundary Value Analysis & State Transition | Automated (Jest / Testing Library) | Automated component test suite & coverage report |
| Check-in & checkout date validation | Component & System / Functional | Equivalence Partitioning & Boundary Value Analysis | Automated + Manual | Test cases, automated unit tests, and defect reports |
| Rental selection & booking creation flow | System / End-to-End Functional | State Transition & Scenario Testing | Manual + Automated E2E | Executed test case log and test execution results |
| Viewing created bookings & list accuracy | Integration & System / Functional | Equivalence Partitioning | Manual | Test execution results and defect reports |
| Cross-browser layout & error handling | System / Usability & Regression | Exploratory & Checklist-based Testing | Manual | Defect reports and final Test Completion Report |

---

## 4. Test Requirements

| Category | Requirement Details |
| --- | --- |
| **Test Environment** | Dedicated Staging / QA web environment hosting the latest release candidate build with isolated test storage/database reset capability between test runs. |
| **Browsers & Devices** | - Desktop: Google Chrome (latest), Mozilla Firefox (latest), Microsoft Edge or Safari (latest) at 1920×1080 and 1366×768 resolutions.<br>- Mobile Viewport: Responsive emulation for iOS Safari / Android Chrome (375×812 and 414×896). |
| **Testing Tools** | - **Test Runner & Assertions:** Jest and React Testing Library (for automated component/unit tests).<br>- **E2E / Browser DevTools:** Browser Developer Tools (network/console/storage inspection) and Playwright/Cypress (if automated E2E is run).<br>- **Tracking & Documentation:** GitHub Issues (defect tracking), GitHub Repository (test plan, test cases, and test scripts), and Markdown/CSV test logs. |
| **Test Data** | - **Rentals:** At least 3 sample properties with distinct maximum guest capacities and availability rules.<br>- **Dates:** Valid future check-in & check-out pairs such as 1-night, multi-night, cross-month, boundary dates today, checkout equal to check-in, and invalid past dates.<br>- **Guest Counts:** Valid counts (`1`, `max`), boundary counts (`0`, `max + 1`), and rapid increment/decrement/reset sequences. |
| **Access, Accounts & Permissions** | - Read/write access to the North Vacation Booking GitHub repository.<br>- URL access to the staging environment without VPN/firewall blocks.<br>- Permissions to create, label, and assign issues in GitHub Issues. |
| **People & Training** | - 1 QA Engineer familiar with Jest, BVA/EP test design, and web debugging.<br>- 1 Developer on call for build deployments and bug fixes.<br>- Brief 15-minute walkthrough of new UI components and validation rules on Day 1 (no specialized external training required). |

---

## 5. Risk Register

| ID | Risk Description | Type | Likelihood | Impact | Mitigation Strategy |
| --- | --- | --- | --- | --- | --- |
| **R-01** | Users can submit a booking with invalid dates. | Product Risk | Medium | High | Prioritize boundary value and equivalence partitioning tests on date pickers early in Day 2; verify both UI constraints and submission handlers. |
| **R-02** | Increment, decrement, or reset controls allow guest counts below `1` or above the selected rental's maximum capacity, or fail to reset cleanly. | Product Risk | Medium | High | Write automated component tests covering rapid clicks, min/max limits, switching rentals after setting guests, and full form resets. |
| **R-03** | Newly created bookings fail to appear immediately or display stale data in the "View Bookings" list. | Product Risk | Low | High | Execute end-to-end state transition tests creating multiple sequential bookings and refreshing the view to confirm data persistence. |
| **R-04** | Late delivery of the release candidate build or staging environment downtime compresses the 5-day testing window. | Project Risk | Medium | High | Verify staging environment access on Day 1; prepare test cases and automated test scripts in advance so execution can begin immediately upon deployment. |
| **R-05** | Ambiguous requirements around reset behavior. | Project Risk | Low | Medium | Confirm exact reset behavior with the Product Owner during the Day 1 requirements review before finalizing test cases. |

---

## 6. Entry Criteria

Test execution cannot formally begin until all of the following conditions are verified as **Met**:

1. **Code & Build Availability:** All in-scope features for the release are code-complete, merged into the release branch, and deployed to the staging/test environment.
2. **Smoke Verification:** The application loads cleanly in the test environment with zero critical startup or console errors, and basic navigation between the booking form and bookings view works.
3. **Unit / Component Baseline:** Developer unit tests pass with no blocking failures in CI.
4. **Test Artifacts Ready:** Test cases covering all user stories, boundary values, and risk areas have been written, reviewed, and approved.
5. **Environment & Data Ready:** Required browsers, testing tools, and test data sets, are configured and accessible.

---

## 7. Exit Criteria

Testing is complete and the release can be recommended for deployment only when all of the following measurable criteria are **Met**:

1. **Test Execution Coverage:** **100%** of planned high-priority (P1) test cases and at least **95%** of all planned test cases have been executed.
2. **Requirements Coverage:** **100%** of in-scope functional requirements: rental selection, date entry, guest counts, booking creation, viewing bookings, and value increment/decrement/reset, have at least one passing test case.
3. **Defect Thresholds:** **0 open Critical or High-severity defects** remain unresolved; any remaining Low-severity defects are documented, triaged, and accepted by the Product Owner as known issues.
4. **Regression Completion:** **100%** of defect fixes have been retested and verified, and a full regression pass on core booking flows has completed with zero new failures.
5. **Reporting & Sign-Off:** The Test Completion Report has been delivered to the team and formally approved by the Product Owner / Project Lead before the Day 5 release deadline.

---

## 8. Test Schedule

| Activity | Responsible Role | Timeframe | Dependency |
| --- | --- | --- | --- |
| 1. Review requirements, user stories, and risk areas | QA Engineer & Product Owner | Day 1 (Morning) | Requirements and user stories are available |
| 2. Confirm staging environment access and prepare test data | QA Engineer & Developer | Day 1 (Afternoon) | Release branch and staging URL are provisioned |
| 3. Design manual test cases and write automated component tests | QA Engineer | Day 2 | Requirements review (Activity 1) is complete |
| 4. Verify entry criteria and execute functional & boundary tests | QA Engineer | Day 3 | Test cases ready (Activity 3) & build deployed |
| 5. Log defects, implement fixes, and perform fix verification | QA Engineer & Developer | Day 4 | Initial test execution (Activity 4) identifies defects |
| 6. Run full regression suite, cross-browser checks, and compile Test Completion Report | QA Engineer | Day 5 (Morning) | All Critical/High defects are resolved (Activity 5) |
| 7. Review exit criteria and complete final release sign-off | Product Owner, Developer & QA | Day 5 (Afternoon) | Test Completion Report (Activity 6) is published |

---

## 9. Communication Plan

| Information | Audience | Method | Frequency |
| --- | --- | --- | --- |
| **Test Plan & Entry Criteria Readiness** | Product Owner, Developers, QA | GitHub repository pull request / Slack message | Once prior to test execution (Day 2) |
| **Daily Test Execution Progress & Blockers** | Project Team (PO, Developers, QA) | Daily stand-up meeting & brief Slack summary | Daily (Days 1–5) |
| **Defect Reports & Retest Updates** | Assigned Developer & QA Engineer | GitHub Issues (with steps to reproduce, expected vs. actual results, and severity labels) | Immediately upon defect discovery or verification |
| **Critical / Release-Blocking Escalations** | Product Owner & Tech Lead | Direct Slack message / ad-hoc triage call | Immediately when a Critical/High risk or blocker occurs |
| **Test Completion Report & Go/No-Go Recommendation** | All Project Stakeholders | Markdown report committed to GitHub & shared via Slack/email | End of test cycle (Day 5) |