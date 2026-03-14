# 🎓 Smart-Attend: Student Attendance App

## SDLC Assignment — "The Release Manager" Roleplay

**Course:** SDLC & DevOps Fundamentals  
**Project:** The Smart-Attend Mobile App  
**Author:** Rajat  
**Date:** 14-03-2026

---

## 📖 Project Overview

**Smart-Attend** is a Student Attendance App for a university that uses **Geo-fencing** to mark attendance automatically when a student enters the classroom.

### The Pivot
Halfway through development, a new requirement was introduced: **Biometric (Face ID) Verification** must be integrated to prevent "proxy" attendance. This assignment analyzes how different SDLC models handle this mid-project change.

---

## 📁 Repository Structure

```
SDLC/
├── README.md                              ← You are here
├── Task1_Waterfall_Failure_Analysis.md     ← Waterfall failure analysis
├── Task2_Agile_Pivot_Scrum_Framework.md    ← Agile/Scrum pivot strategy
├── Task3_Sprint_Backlog.md                 ← Sprint Backlog documentation
├── Sprint1_Backlog.csv                     ← Sprint 1 Backlog (spreadsheet format)
├── images/
│   ├── waterfall_failure.png               ← Waterfall model diagram
│   ├── agile_scrum_framework.png           ← Scrum framework diagram
│   ├── waterfall_vs_agile.png              ← Comparison infographic
│   ├── sprint_backlog.png                  ← Sprint backlog visual
│   └── cicd_pipeline.png                   ← CI/CD pipeline diagram
└── SDLC Assignment - 1.pdf                 ← Original assignment brief
```

---

## ✅ Assignment Tasks

| Task | Title | Status |
|------|-------|--------|
| Task 1 | [Waterfall Failure Analysis](Task1_Waterfall_Failure_Analysis.md) | ✅ Complete |
| Task 2 | [Agile Pivot — Scrum Framework](Task2_Agile_Pivot_Scrum_Framework.md) | ✅ Complete |
| Task 3 | [Sprint Backlog — Sprint 1](Task3_Sprint_Backlog.md) | ✅ Complete |

---

## 🚀 Why CI/CD for Smart-Attend?

### What is CI/CD?

**CI/CD** stands for **Continuous Integration / Continuous Deployment** — a set of practices that automate the process of building, testing, and deploying software.

![CI/CD Pipeline for Smart-Attend](images/cicd_pipeline.png)

### CI — Continuous Integration

**Continuous Integration** means every developer's code changes are **automatically merged, built, and tested** multiple times a day.

```
Developer pushes code → Auto Build → Auto Test → ✅ or ❌
```

**How this helps Smart-Attend:**
- When a developer finishes the Geo-fencing module, they push their code
- The CI system **automatically runs all tests** (unit tests, integration tests)
- If the tests pass ✅ → the code is merged into the main branch
- If tests fail ❌ → the developer is notified immediately and fixes the issue
- **No waiting until the end** — bugs are caught in minutes, not months

### CD — Continuous Deployment

**Continuous Deployment** means every successful code change is **automatically deployed** to a staging or production environment.

```
Tests pass ✅ → Auto Deploy to Staging → Auto Deploy to App Store
```

**How this helps Smart-Attend:**
- After Sprint 1 is complete, the MVP is **automatically deployed** to a staging server
- Students and teachers can **immediately access the updated app** without waiting
- After Sprint 2 adds Face ID, the update is **pushed to students automatically**
- No manual deployment steps — reduces human error and speeds up delivery

---

### 🔄 CI/CD in the Sprint Workflow

Here's how CI/CD integrates with our Scrum Sprints:

| Sprint Phase | CI/CD Action | Benefit |
|---|---|---|
| **Sprint 1 Development** | Every code commit triggers auto-build + auto-test | Bugs caught immediately |
| **Sprint 1 Review** | Auto-deploy to staging for the Dean's review | Instant demo-ready app |
| **Sprint 2 Development** | Face ID code auto-tested against existing Geo-fencing module | Integration issues caught early |
| **Sprint 2 Deployment** | Auto-deploy update to all student devices | Students get Face ID instantly |

### Example CI/CD Pipeline for Smart-Attend:

```yaml
# .github/workflows/smart-attend.yml (GitHub Actions)

name: Smart-Attend CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Install Dependencies
        run: npm install

      - name: Run Unit Tests
        run: npm test

      - name: Run Integration Tests
        run: npm run test:integration

      - name: Build Application
        run: npm run build

  deploy-staging:
    needs: build-and-test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Staging
        run: echo "Deploying to staging server..."
        # Deploy to staging for Sprint Review demo

  deploy-production:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Production
        run: echo "Deploying to production..."
        # Push Sprint updates to students automatically
```

---

### 🎯 Why CI/CD is Essential for This Project

| Without CI/CD ❌ | With CI/CD ✅ |
|---|---|
| Manual builds — error prone | Automated builds — consistent |
| Tests run only at end | Tests run on every commit |
| Deployment takes hours/days | Deployment takes minutes |
| Students wait weeks for updates | Students get updates instantly |
| Integration bugs found late | Integration bugs found immediately |

---

### Summary

**CI/CD would be used to push Sprint updates to students automatically** because:

1. **Continuous Integration** ensures that every code change (Geo-fencing, Face ID, Dashboard) is automatically tested before merging — catching bugs early, not at the end of the 6-month cycle
2. **Continuous Deployment** automatically pushes the Sprint increments (MVP in Sprint 1, Face ID in Sprint 2) to a staging server and eventually to the students' devices — eliminating manual deployment delays
3. **Combined with Scrum**, CI/CD creates a feedback loop where the Dean and students can see updates after every Sprint — ensuring the app meets requirements before final release

> **🎯 Result:** Students receive app updates within minutes of a successful Sprint, not weeks. The Dean can review progress continuously. The team catches integration issues (Geo-fencing + Face ID) early and often.

---

## 🛠️ Technologies Used (Planned)

| Component | Technology |
|---|---|
| **Mobile App** | React Native / Flutter |
| **Backend** | Node.js + Express |
| **Database** | MongoDB / PostgreSQL |
| **Geo-fencing** | Google Geofencing API |
| **Face ID** | Apple FaceID SDK / Google ML Kit |
| **Push Notifications** | Firebase Cloud Messaging (FCM) |
| **CI/CD** | GitHub Actions |
| **Version Control** | Git + GitHub |

---

## 📝 License

This project is created for academic purposes as part of the SDLC & DevOps Fundamentals course.
