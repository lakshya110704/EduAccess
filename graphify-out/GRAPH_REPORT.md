# Graph Report - EduAccess  (2026-11-06)

## Corpus Check
- 44 files · ~303,527 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 14 file(s) not represented in the graph (top: (none) 7, .example 2, .css 2)

## Summary
- 633 nodes · 1087 edges · 53 communities (24 shown, 29 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 76 edges (avg confidence: 0.9)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `b9a5f97c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- views.py
- biome.json
- Frontend Templates & Flows
- CustomUser
- SignupTests
- script.js
- PageTests
- django_db
- App Config
- Brand Logo
- BaseTestCase
- Background Image
- signup.js
- deploy.sh
- package.json
- CabinGateTests
- entrypoint.sh
- SignupForm
- OpenTime
- role-switch.js
- StatusNoteTests
- .as_user
- AppointmentSerializer
- ProfessorViewSet
- permissions.py
- tests.py
- go.js
- models.py
- Appointment
- django_conf
- OpenTimeViewSet
- CustomUserAdmin
- login_view
- .setUp
- AppointmentAccessTests
- OpenTimeTests
- CabinApiTests
- DirectionsTests
- IsProfessor
- 0007_appointment_slots.py
- 0009_structured_cabin.py
- 0001_initial.py
- NotificationSerializer
- AppointmentViewSet
- DashboardLayoutTests

## God Nodes (most connected - your core abstractions)
1. `BaseTestCase` - 24 edges
2. `CustomUser` - 21 edges
3. `api()` - 17 edges
4. `StatusNoteTests` - 16 edges
5. `PageTests` - 15 edges
6. `SignupForm` - 14 edges
7. `CabinGateTests` - 14 edges
8. `SignupApiTests` - 14 edges
9. `el()` - 14 edges
10. `loadAppointments()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `Manage Appointments table (Student, Time, Action columns; empty)` --shares_data_with--> `Appointment`  [INFERRED]
  frontend/static/assets/professor.png → api/models.py
- `Layout` --references--> `SignupForm`  [INFERRED]
  CLAUDE.md → api/forms.py
- `Layout` --references--> `CustomUser`  [INFERRED]
  CLAUDE.md → api/models.py
- `Layout` --references--> `role_required()`  [INFERRED]
  CLAUDE.md → api/permissions.py
- `Layout` --references--> `api()`  [INFERRED]
  CLAUDE.md → frontend/static/script.js

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Student Dashboard Features** — frontend_templates_student_dashboard_availability_section, frontend_templates_student_dashboard_locator_section, frontend_templates_student_dashboard_appointment_section, frontend_templates_student_dashboard_notifications_section [EXTRACTED 1.00]
- **Role-Based UI Templates** — frontend_templates_login, frontend_templates_student_dashboard, frontend_templates_professor_dashboard [INFERRED 0.85]

## Communities (53 total, 29 thin omitted)

### Community 0 - "views.py"
Cohesion: 0.10
Nodes (8): role_required(), decorator(), _cabin_form(), logout_view(), professor_cabin(), professor_dashboard(), signup_done(), student_dashboard()

### Community 1 - "biome.json"
Cohesion: 0.12
Nodes (15): files, includes, formatter, enabled, indentStyle, indentWidth, lineWidth, quoteStyle (+7 more)

### Community 2 - "Frontend Templates & Flows"
Cohesion: 0.11
Nodes (22): Login Page, Login Form (username, password, role), Professor Dashboard Page, Manage Appointments Table, Update Availability Section, Student Dashboard Page, Book Appointment Section, Professor Availability Table (+14 more)

### Community 3 - "CustomUser"
Cohesion: 0.05
Nodes (22): CustomUser, Meta, format_cabin(), MyProfessor, Meta, parse_cabin(), go_view(), Accounts and sign-up (+14 more)

### Community 5 - "script.js"
Cohesion: 0.13
Nodes (45): Student Dashboard screenshot (Welcome, Student) with frosted-glass cards over blurred campus building background, Book Appointment form (professor select, time slot datetime, Submit), Cabin Locator section (professor name input + Find Cabin button), Notifications section (empty), Professor Availability table (Professor Ashish: Free), actionButton(), addOpenTime(), api() (+37 more)

### Community 6 - "PageTests"
Cohesion: 0.10
Nodes (3): make_user(), PageTests, SignupApiTests

### Community 7 - "django_db"
Cohesion: 0.15
Nodes (5): Migration, Migration, Migration, Migration, Migration

### Community 10 - "BaseTestCase"
Cohesion: 0.11
Nodes (3): AppointmentReasonTests, BookingRuleTests, BookingTests

### Community 15 - "signup.js"
Cohesion: 0.40
Nodes (3): collegeId, email, form

### Community 17 - "package.json"
Cohesion: 0.20
Nodes (9): description, devDependencies, @biomejs/biome, name, private, scripts, format, lint (+1 more)

### Community 22 - "SignupForm"
Cohesion: 0.06
Nodes (12): CabinForm, SignupForm, Meta, MeSerializer, Meta, _form_data(), _form_errors(), MeView (+4 more)

### Community 23 - "OpenTime"
Cohesion: 0.12
Nodes (7): OpenTime, Meta, AppointmentUpdateSerializer, Meta, _check_quarter_hour(), FacultyBlockOptionSerializer, Meta

### Community 24 - "role-switch.js"
Cohesion: 0.33
Nodes (3): ICONS, radios, serverChoseRole

### Community 26 - ".as_user"
Cohesion: 0.16
Nodes (3): MeTests, MyProfessorTests, ProfessorDirectoryTests

### Community 28 - "ProfessorViewSet"
Cohesion: 0.13
Nodes (5): ProfessorSerializer, Meta, status_note_data(), professor_search(), ProfessorViewSet

### Community 30 - "tests.py"
Cohesion: 0.12
Nodes (5): AdminSeparationTests, BaseTestCase, CabinLocationTests, NotificationTests, ThemeAndSwitchTests

### Community 33 - "Appointment"
Cohesion: 0.25
Nodes (4): Appointment, Notification, IsAppointmentParticipant, Layout

### Community 34 - "django_conf"
Cohesion: 0.14
Nodes (6): Command, Migration, Migration, Migration, Migration, Migration

### Community 35 - "OpenTimeViewSet"
Cohesion: 0.29
Nodes (3): OpenTimeSerializer, Meta, OpenTimeViewSet

### Community 36 - "CustomUserAdmin"
Cohesion: 0.12
Nodes (6): AcademicBlockAdmin, AppointmentAdmin, CustomUserAdmin, FacultyBlockInline, FacultyBlock, Meta

### Community 37 - "login_view"
Cohesion: 0.15
Nodes (10): CsrfForAnonymous, login_view(), fail(), _wrong_role_message(), Username and Password fields with icons, EduAccess logo and title branding, Frosted-glass login card over blurred campus background, Teal Login button (+2 more)

### Community 44 - "IsProfessor"
Cohesion: 0.29
Nodes (4): IsProfessor, CampusBlockSerializer, Meta, CampusBlocksView

### Community 48 - "NotificationSerializer"
Cohesion: 0.50
Nodes (3): NotificationSerializer, Meta, NotificationViewSet

### Community 49 - "AppointmentViewSet"
Cohesion: 0.26
Nodes (4): AppointmentViewSet, _name(), _reason(), _when()

## Knowledge Gaps
- **11 isolated node(s):** `@biomejs/biome`, `Neoclassical university building with golden dome, palm-lined lawn, blue sky`, `Campus Background Photo (domed administrative building)`, `Django`, `gunicorn + whitenoise (deployment)` (+6 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 247 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **29 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Layout` connect `Appointment` to `views.py`, `CustomUser`, `script.js`, `SignupForm`?**
  _High betweenness centrality (0.199) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `CustomUser` (e.g. with `CustomUserAdmin` and `Command`) actually correct?**
  _`CustomUser` has 6 INFERRED edges - model-reasoned connections that need verification._
- **What connects `@biomejs/biome`, `Neoclassical university building with golden dome, palm-lined lawn, blue sky`, `Campus Background Photo (domed administrative building)` to the rest of the system?**
  _11 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `views.py` be split into smaller, more focused modules?**
  _Cohesion score 0.10256410256410256 - nodes in this community are weakly interconnected._
- **Why does `api()` connect `script.js` to `Appointment`?**
  _High betweenness centrality (0.179) - this node is a cross-community bridge._
- **Should `biome.json` be split into smaller, more focused modules?**
  _Cohesion score 0.125 - nodes in this community are weakly interconnected._
- **Why does `CustomUser` connect `CustomUser` to `models.py`, `views.py`, `django_conf`, `Appointment`, `CustomUserAdmin`, `OpenTime`, `tests.py`?**
  _High betweenness centrality (0.130) - this node is a cross-community bridge._