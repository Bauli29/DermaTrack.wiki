# Software Metrics

A dedicated metrics setup enables continuous inspection and comparison of code quality over time.

## 1. Backend Metrics

### 1.1 CK Metrics

**CK metrics** are generated automatically in CI through the `metrics.yml` workflow. The generated reports include class-, method-, variable-, and field-level metrics and are uploaded as GitHub Actions artifacts. These reports provide Java-specific metrics such as:

- Coupling and cohesion
- Inheritance depth
- Method complexity
- and many more (description can be found on https://github.com/mauricioaniche/ck)


### 1.2 SonarCloud Integration

SonarCloud provides centralized visibility into backend code quality, including issues, coverage, and complexity analysis.

## 2. Frontend Metrics

### 2.1 SonarCloud Dashboard

SonarCloud provides a central dashboard for the frontend project, tracking issues, coverage, complexity, and quality gates.

## 3. Project Dashboards

**SonarCloud projects:**

- [Organization dashboard](https://sonarcloud.io/organizations/dermatrack/projects)
- [Backend project](https://sonarcloud.io/project/overview?id=dermatrack_backend)
- [Frontend project](https://sonarcloud.io/project/overview?id=dermatrack_frontend)