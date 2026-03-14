# 📋 Task 2: The "Agile" Pivot — The Scrum Framework

## 🎯 Project: Smart-Attend Mobile App

**Decision:** After analyzing the failure of the Waterfall approach (Task 1), the team pivots to the **Scrum Framework** to handle the Dean's new Biometric (Face ID) requirement efficiently.

---

## 🔄 Why Scrum?

Scrum is an **Agile framework** that delivers work in short, iterative cycles called **Sprints**. It is perfectly suited for this project because:

| Scrum Advantage | How It Helps Smart-Attend |
|---|---|
| **Iterative Development** | Build the app in small increments, not all at once |
| **Embraces Change** | New requirements (Face ID) can be added to the next Sprint |
| **Continuous Testing** | Integration issues are caught early, not at the end |
| **Stakeholder Feedback** | The Dean can review progress after each Sprint |

![Waterfall vs Agile Comparison](file:///d:/PEP_online/SDLC/images/waterfall_vs_agile.png)

---

## 🏗️ Scrum Framework Overview

![Agile Scrum Framework for Smart-Attend](file:///d:/PEP_online/SDLC/images/agile_scrum_framework.png)

### Key Scrum Roles

| Role | Person | Responsibility |
|---|---|---|
| **Product Owner** | The Dean / Department Head | Defines what features are most important (priorities) |
| **Scrum Master** | Junior Project Manager (You) | Facilitates Scrum ceremonies, removes blockers |
| **Development Team** | 4-5 Developers + 1 Designer | Builds, tests, and delivers the software |

### Key Scrum Artifacts

| Artifact | Description |
|---|---|
| **Product Backlog** | Master list of ALL features the app needs (Geo-fencing, Face ID, Dashboard, etc.) |
| **Sprint Backlog** | Subset of Product Backlog items selected for the current Sprint |
| **Increment** | The working product delivered at the end of each Sprint |

### Key Scrum Ceremonies

| Ceremony | When | Duration | Purpose |
|---|---|---|---|
| **Sprint Planning** | Start of Sprint | 2-4 hours | Select items from Product Backlog for the Sprint |
| **Daily Standup** | Every day | 15 minutes | Quick sync — What did I do? What will I do? Any blockers? |
| **Sprint Review** | End of Sprint | 1-2 hours | Demo the working product to stakeholders |
| **Sprint Retrospective** | End of Sprint | 1 hour | What went well? What to improve? |

---

## 🚀 Sprint Breakdown for Smart-Attend App

The project is divided into **two 2-week Sprints**:

---

### 🟢 Sprint 1: MVP (Minimum Viable Product)

**Duration:** 2 Weeks (Week 1 - Week 2)

**Sprint Goal:** *Deliver a working app with basic UI, user login, and core Geo-fencing attendance marking.*

| Day | Activity | Details |
|---|---|---|
| **Day 1** | Sprint Planning | Team selects User Stories from Product Backlog; estimates effort |
| **Day 2-3** | UI Development | Build the login screen, dashboard, and attendance view |
| **Day 4-5** | Backend: Login System | University ID authentication, session management, role-based access |
| **Day 6-8** | Core: Geo-fencing Logic | GPS integration, classroom boundary setup (10m radius), auto-detection |
| **Day 9** | Integration Testing | Test login + geo-fencing flow end-to-end |
| **Day 10** | Sprint Review & Retrospective | Demo MVP to the Dean; collect feedback; reflect on process |

#### Sprint 1 Deliverables:
```
✅ Student Login Screen (University ID)
✅ Teacher Dashboard (View present students)
✅ Geo-fencing Engine (10m radius detection)
✅ Attendance Notification System
✅ Admin Override Panel
```

![Sprint 1 Backlog — MVP](file:///d:/PEP_online/SDLC/images/sprint_backlog.png)

#### What the Dean Sees at Sprint 1 Review:
- A **working app** where students can log in and get attendance marked when they enter the classroom
- A **teacher dashboard** showing real-time attendance
- Early feedback opportunity — **this is where the Dean can confirm the Face ID requirement**

---

### 🔵 Sprint 2: The Update (Face ID + Dashboard Refinement)

**Duration:** 2 Weeks (Week 3 - Week 4)

**Sprint Goal:** *Integrate Biometric (Face ID) verification to prevent proxy attendance, and refine the reporting dashboard based on Sprint 1 feedback.*

| Day | Activity | Details |
|---|---|---|
| **Day 1** | Sprint Planning | Prioritize Face ID integration; add dashboard improvements from feedback |
| **Day 2-3** | Face ID SDK Integration | Integrate camera-based facial recognition; enroll student faces |
| **Day 4-5** | Dual Verification Flow | Combine Geo-fencing + Face ID: student enters classroom → GPS triggers → Face ID verifies |
| **Day 6-7** | Dashboard Refinement | Add attendance reports, analytics, export features based on Dean's feedback |
| **Day 8-9** | Security & Testing | Biometric data encryption, edge case handling, full integration testing |
| **Day 10** | Sprint Review & Retrospective | Final demo to Dean; deploy to staging for pilot testing |

#### Sprint 2 Deliverables:
```
✅ Face ID Enrollment System
✅ Dual Verification: Geo-fence trigger → Face ID confirmation
✅ Anti-Proxy Mechanism (Spoofing detection)
✅ Enhanced Reporting Dashboard (Analytics, Export)
✅ Privacy & Security Compliance (Biometric data encryption)
```

#### What the Dean Sees at Sprint 2 Review:
- The **complete app** with both Geo-fencing AND Face ID
- A refined dashboard with **attendance reports and analytics**
- A **pilot-ready** version that can be tested in real classrooms

---

## 📊 Sprint 1 vs Sprint 2 Comparison

| Aspect | Sprint 1 (MVP) | Sprint 2 (Update) |
|---|---|---|
| **Duration** | 2 Weeks | 2 Weeks |
| **Focus** | Core Functionality | Enhancement + New Feature |
| **Key Feature** | Geo-fencing | Face ID Biometric |
| **Testing** | Unit + Integration | Full System + Security |
| **Stakeholder Input** | Initial Demo | Final Demo + Pilot |
| **Risk Level** | Low (proven tech) | Medium (new biometric tech) |

---

## 🔄 How Scrum Handles the Dean's Change

![Waterfall SDLC Model — Where It Failed](file:///d:/PEP_online/SDLC/images/waterfall_failure.png)

```
                    WATERFALL ❌                      SCRUM ✅
                    ──────────                       ────────
Month 1-4 work ──→ WASTED                Sprint 1 ──→ MVP DELIVERED ✅
New Requirement ──→ CRISIS                Sprint 2 ──→ Face ID ADDED ✅
Timeline        ──→ BLOWN                 Timeline  ──→ ON TRACK ✅
Budget          ──→ DOUBLED               Budget    ──→ CONTROLLED ✅
Testing         ──→ TOO LATE              Testing   ──→ EVERY SPRINT ✅
```

---

## ✅ Conclusion

By pivoting to the **Scrum Framework**:

1. **Sprint 1** delivers a working MVP with Geo-fencing — the Dean can see progress immediately
2. **Sprint 2** seamlessly integrates the new Face ID requirement without disrupting existing work
3. **Continuous feedback** ensures the Dean's vision is captured accurately
4. **Testing happens every Sprint**, so integration issues are caught early — not at the end

> **🎯 Next Step:** Create the detailed **Sprint Backlog** for Sprint 1 (covered in **Task 3**).
