# PROJECT PROPOSAL

## Japanese Language School
## Management System

Requirements • Architecture • Agile Roadmap • MVP

| Recommended technology stack<br>Next.js (React + TypeScript)  \|  PostgreSQL  \|  Prisma ORM  \|  Agile |
| --- |

Prepared as an initial technical and product planning document

## 1. Executive Summary

The proposed system is a web-based management platform for a Japanese language school. It will provide a centralized environment for administrators, teachers and students to manage school operations and learning activities. The first release will focus on the essential learning management workflow: class setup, assignment creation, homework submission, teacher review, feedback and grades.

The recommended implementation is a full-stack Next.js application. Next.js uses React for the user interface and provides server-side capabilities for backend logic and API endpoints. PostgreSQL will store the application's structured data. This avoids maintaining a separate Node/Express backend in the initial version.

## 2. Project Goals

- Provide separate, role-appropriate experiences for administrators, teachers and students.

- Digitize homework and assignment workflows, reducing manual communication and paper handling.

- Allow teachers to monitor attendance, grades and student learning progress.

- Give students a clear view of tasks, deadlines, feedback and learning history.

- Create a secure, maintainable foundation that can be expanded as the school’s needs grow.

## 3. Users and Roles

| Role | Main responsibilities |
| --- | --- |
| Administrator | Manage users, student enrollment, teachers, courses, classes, schedules and reports. |
| Teacher | Manage assigned classes, create assignments, review submissions, record grades and feedback, monitor students. |
| Student | View enrolled classes, access learning materials, submit homework, view grades, feedback and attendance. |

Use role-based access control (RBAC). A user should only access the records and actions permitted for their role and, where relevant, their assigned classes or enrolled courses.

## 4. Recommended Technology Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend and application framework | Next.js (React) + TypeScript | Pages, layouts, forms, dashboards, routing and server-rendered UI. |
| Backend logic | Next.js Route Handlers / Server Actions | Business rules, server-side operations and API endpoints. |
| Database | PostgreSQL | Persistent relational data for users, classes, assignments and results. |
| Database access | Prisma ORM | Type-safe database queries, schema management and migrations. |
| UI component library | Material UI or shadcn/ui | Consistent, accessible interface components. |
| Authentication | Auth.js or a suitable managed authentication provider | Sign-in, sessions and identity management. |
| Validation | Zod | Validate form input and server-side request data. |
| Testing | Vitest/Jest + Playwright | Unit, integration and end-to-end testing. |
| Version control | Git + GitHub | Source control, branches, reviews and issue tracking. |
| Deployment | Vercel or container-based hosting; managed PostgreSQL | Application hosting, environment configuration and database hosting. |
| File storage | Amazon S3 or compatible object storage | Store homework attachments and learning materials. |

## 5. Application Architecture

Use a modular monolith architecture. The application is deployed as one Next.js system, but its code is separated into clear business modules. This is simpler to build and operate than microservices and is appropriate for an initial school management product.

| PRESENTATION LAYER<br>Next.js App Router • React components • Student / Teacher / Admin portals |
| --- |
| SERVER / BACKEND LAYER<br>Server Actions • Route Handlers • Authentication • Authorization • Business services |
| DATA ACCESS LAYER<br>Prisma ORM • Repositories / data access functions • Validation |
| DATABASE<br>PostgreSQL • Relational tables • Indexes • Constraints • Migrations |
| EXTERNAL SERVICES<br>Object storage for files • Email provider • Monitoring / logging |

### How the request flows

- A user interacts with a Next.js page or React component.

- The browser submits data through a Server Action or calls a Route Handler.

- The server validates the input, checks the user's session and permissions, and applies business rules.

- For timetable changes, server-side business logic checks for overlapping class, teacher and room bookings before saving. These checks must be applied to every create or update operation, not only in the calendar interface.

- For attendance, the server issues a meeting-specific code that expires after one minute, verifies the student's active enrollment and records a valid check-in as pending. Only an authorized teacher can confirm or change the attendance record. The server recalculates attendance percentages and creates low-attendance notifications when the percentage drops below 80%.

- The server accesses PostgreSQL through Prisma.

- The application returns the result and updates the user interface.

- Important: Server Actions and Route Handlers are backend entry points, not a replacement for security design. Every operation must validate input and verify authorization on the server. Never expose database credentials or privileged secrets to browser-side code.

## 6. Main Functional Modules

6.1 Authentication and user management

Login, logout and password reset.

User profiles and account status.

Role and permission management.

Secure session handling.

6.2 Student management

Student registration and student number.

Contact and enrollment information.

Course and class enrollment history.

Student status and profile management.

6.3 Teacher management

Teacher profiles and account management.

Assign teachers to classes.

View teaching assignments and class rosters.

6.4 Course and class management

Create courses and Japanese proficiency levels (for example JLPT N5–N1).

Create classes, assign teachers and set schedules.

Enroll students in classes.

Upload or link course materials.

Add calendar showing daily timetables and school holidays.

### Timetable and room scheduling

Provide an Outlook-style day and week calendar. Administrators configure the school periods for each academic term, including their labels, start and end times, and whether each period is for a class or a break. Period lengths and times must be configurable by the school. For example:

| Period | Example time | Type |
| --- | --- | --- |
| 1st period | 08:00–10:00 | Class |
| 2nd period | 10:00–12:00 | Class |
| Lunch interval | 12:00–13:00 | Break |
| 3rd period | 13:00–14:00 | Class |

Create a schedule entry for each class meeting, recording its class, teacher, room, day and time. Meetings can repeat weekly during a defined date range, and authorized staff can make a one-time change when needed. Show a selected class's weekly timetable and provide a school-wide calendar view to compare classes and room use.

Before saving or changing a meeting, the server checks that the class, teacher and room are available for the full time slot. Reject conflicting bookings and explain the conflict to the user. When applicable, also check that enrolled students are not scheduled for two classes at once. Keep previous timetable configurations and meetings so schedule changes do not alter historical records.

When a student is promoted, end their enrollment in the previous class and create a new enrollment in the next class with its start date. Use the student's active enrollment to show their current timetable, while keeping past attendance and grades associated with the class where they were earned.

6.5 Assignment and homework management

Teachers create assignments with instructions and deadlines.

Attach reference files or learning materials.

Students view assignments and upload their work.

Teachers review submissions and provide feedback and grades.

Track late, missing and resubmitted work.

6.6 Attendance management

For each scheduled class meeting, the teacher starts attendance by generating a temporary code. The code is valid for one minute and is tied to that meeting. All enrolled students in the meeting can submit the same shared code once during that minute; each student's check-in is recorded separately as pending confirmation. Store only a secure hash of the code, expire it automatically, and limit incorrect attempts.

On the teacher's attendance page, show submitted check-ins as pending. The teacher manually confirms each student's attendance and can mark the student present, late, absent or excused according to school policy. The teacher can also record attendance for students who did not submit the code. Keep who confirmed or changed each record and when it happened.

Calculate each student's attendance percentage from the class meetings they were expected to attend during their enrollment dates. Define the school's policy for how late and excused records affect the percentage. Recalculate the percentage when an attendance record or enrollment changes.

Show attendance percentages and detailed records according to role: administrators can view school-wide attendance; teachers can view their assigned classes and students; students can view their own percentage and history.

When a student's percentage falls below 80%, notify the student and the teachers responsible for the student's current class. Avoid sending duplicate alerts for the same drop; send another alert only after the percentage has recovered to 80% or more and later falls below it again.

6.7 Learning progress and assessment

Record test results and grades.

Track assignment completion and performance.

Show student progress over time.

Allow teachers to add learning comments.

6.8 Notifications and reports

Notify students about new assignments and deadlines.

Notify students when feedback or grades are available.

Provide administrative summaries and downloadable reports.

## 7. Initial Database Design

Design the relational database before implementing the main workflows. The following is a starting entity list; the final schema should be refined after requirements and relationships are confirmed.

| Entity / table | Example fields or purpose |
| --- | --- |
| users | id, email, password_hash or auth_provider_id, role, status, created_at |
| students | id, user_id, student_number, profile and enrollment details |
| teachers | id, user_id, staff_number, department or profile details |
| courses | id, course_name, level, description |
| classes | id, course_id, class_name, level, academic_term, status |
| rooms | id, room_name, capacity, status |
| timetable_periods | id, academic_term, label, start_time, end_time, type (class or break), effective_from, effective_to |
| class_meetings | id, class_id, teacher_id, room_id, period_id (optional), schedule_type (weekly or one-time), weekday (weekly), meeting_date (one-time), start_time, end_time, effective_from, effective_to |
| enrollments | id, student_id, class_id, start_date, end_date, status |
| assignments | id, class_id, title, instructions, due_at, created_by |
| submissions | id, assignment_id, student_id, file_key, submitted_at, status |
| feedback | id, submission_id, teacher_id, grade, comments, reviewed_at |
| attendance_sessions | id, class_meeting_id, meeting_date, code_hash, code_expires_at, status |
| attendance | id, attendance_session_id, student_id, status (pending, present, late, absent, excused), code_submitted_at, confirmed_by, confirmed_at, updated_at |
| assessments | id, class_id, title, assessment_date, maximum_score |
| assessment_results | id, assessment_id, student_id, score, comments |
| notifications | id, user_id, type (including low_attendance), message, read_at, created_at |

Recommended relationships: users have one role-specific student or teacher profile where applicable; students and classes are connected through dated enrollments; classes have scheduled meetings linked to teachers and rooms; each scheduled occurrence has an attendance session, with at most one attendance record per student per session; classes contain assignments; assignments have student submissions; submissions can have teacher feedback. Use foreign keys, unique constraints and indexes to protect data integrity. Check teacher, room and class time overlaps in server-side business logic, and retain dated enrollment, schedule and attendance records for history. Recalculate attendance percentages from session records rather than storing a value that can become stale, and create notifications for both the student and responsible teachers when the percentage drops below 80%.

## 8. Agile Development Methodology

Agile is recommended because requirements can evolve after administrators, teachers and students try the system. Use a lightweight Scrum/Kanban hybrid with two-week iterations. Maintain a prioritized product backlog, plan a small set of sprint goals, demonstrate completed work and collect feedback.

| Agile activity | How to apply it |
| --- | --- |
| Product backlog | Maintain prioritized user stories, bugs and technical tasks. |
| Sprint planning | Select achievable work for a two-week sprint and define a sprint goal. |
| Daily check-in | Briefly share progress, next steps and blockers; useful even for a solo developer. |
| Sprint review | Demonstrate working features to school stakeholders and gather feedback. |
| Retrospective | Identify what went well and one or two improvements for the next sprint. |
| Definition of Done | Code reviewed, tested, documented where needed and integrated without breaking existing workflows. |

## 9. Proposed Development Roadmap

| Sprint | Focus | Expected outcome |
| --- | --- | --- |
| Sprint 0 | Discovery and setup | Confirm requirements, user roles, repository, Next.js setup, PostgreSQL and initial design. |
| Sprint 1 | Authentication and layout | Secure login, role-aware navigation and initial portal layouts. |
| Sprint 2 | User and student management | Admin can create and manage student and teacher accounts. |
| Sprint 3 | Courses and classes | Create courses/classes, assign teachers and enroll students. |
| Sprint 4 | Assignments | Teachers can create assignments and students can view them. |
| Sprint 5 | Homework submissions | Students can upload work and teachers can review submissions. |
| Sprint 6 | Feedback and grades | Teachers can provide feedback and grades; students can view results. |
| Sprint 7 | Attendance and progress | Attendance records and basic progress summaries. |
| Sprint 8 | Quality and release | Security review, end-to-end testing, user acceptance testing and deployment. |

This is an indicative roadmap, not a fixed promise. Sprint duration and scope should be adjusted based on team size, stakeholder availability and complexity discovered during implementation.

## 10. MVP: First End-to-End Workflow

- The first release should prove one complete, useful workflow rather than attempting every feature at once. The recommended MVP is the assignment-to-feedback process:

- Administrator creates teacher and student accounts.

- Administrator creates a course/class and assigns a teacher.

- Students are enrolled in the class.

- Teacher creates an assignment and sets a deadline.

- Student views the assignment and uploads a PDF or image.

- Teacher opens the submission, reviews it and enters a grade and comments.

- Student sees the grade and teacher feedback.

- Once this workflow is stable, expand into attendance, tests, progress dashboards, notifications and administrative reports.

## 11. Suggested Next.js Project Structure

school-management-system/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   └── login/
│   │   ├── (admin)/
│   │   │   └── admin/
│   │   ├── (teacher)/
│   │   │   └── teacher/
│   │   ├── (student)/
│   │   │   └── student/
│   │   └── api/
│   │       └── ...                 # Route Handlers when needed
│   ├── components/                 # Shared React UI components
│   ├── features/
│   │   ├── students/
│   │   ├── teachers/
│   │   ├── courses/
│   │   ├── classes/
│   │   ├── assignments/
│   │   ├── submissions/
│   │   ├── attendance/
│   │   └── reports/
│   ├── lib/
│   │   ├── auth/
│   │   ├── db.ts                   # Prisma client
│   │   ├── permissions/
│   │   └── validation/
│   ├── server/
│   │   ├── services/
│   │   └── repositories/
│   └── types/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/
├── tests/
├── .env.example
├── package.json
└── README.md

Keep server-only code in server-side modules. Client Components should be used only where browser interactivity is required. Prefer Server Components for data-driven pages when practical, and use Server Actions or Route Handlers for mutations and external API access. Do not put database access inside client components.

## 12. Quality, Security and Operational Practices

- Authentication and authorization: enforce permissions on the server for every protected action.

- Input validation: validate all incoming data on the server (for example with Zod).

- Password and session security: use a trusted authentication solution; never store plain-text passwords.

- File uploads: validate file type and size, use private object storage and authorize file access.

- Database safety: use migrations, foreign keys, constraints, backups and least-privilege credentials.

- Privacy: collect only necessary student information and define access, retention and deletion rules.

- Testing: test business logic, database workflows, permissions and the complete student/teacher journey.

- Monitoring: capture server errors and operational events without logging passwords, tokens or sensitive content.

- Accessibility and responsive design: support desktop, tablet and mobile use.

## 13. Key Design Decisions and Recommendations

| Decision | Recommendation | Reason |
| --- | --- | --- |
| Backend approach | Next.js full-stack | One codebase for React UI and server-side application logic. |
| Architecture | Modular monolith | Clear module boundaries without microservice overhead. |
| Database | PostgreSQL | Reliable relational data model and strong transaction support. |
| ORM | Prisma | Type-safe database access and migration workflow. |
| Development method | Agile, two-week iterations | Frequent demonstrations and feedback. |
| File handling | Object storage + database metadata | Avoid storing uploaded files as database blobs. |
| Deployment | Managed hosting initially | Reduce infrastructure work while validating the product. |

## 14. Immediate Next Steps

- Interview the school administrator and at least one teacher to confirm the real workflow.

- Agree on the initial user roles, permissions and MVP scope.

- Write user stories and acceptance criteria for the assignment-to-feedback workflow.

- Create the first ER diagram and confirm the PostgreSQL data model.

- Prepare wireframes for the student, teacher and administrator dashboards.

- Set up the Next.js TypeScript project, PostgreSQL database, Prisma and Git repository.

- Build and test the MVP in small Agile iterations.

## 15. Example User Stories

| User story | Acceptance criteria (examples) |
| --- | --- |
| As a teacher, I want to create an assignment for my class so that students can complete it. | Only an authorized teacher can create assignments for an assigned class; title and due date are validated; enrolled students can see it. |
| As a student, I want to submit homework so that my teacher can review it. | The student must be enrolled in the class; accepted file types and size are enforced; submission time and status are recorded. |
| As a teacher, I want to provide feedback and a grade so that students understand their results. | Only the assigned teacher or authorized staff can review; grade rules are validated; feedback is visible to the correct student. |
| As an administrator, I want to enroll students in a class so that they can access its learning activities. | Only authorized administrators can manage enrollment; duplicate active enrollment is prevented; class rosters update correctly. |

## Conclusion

A full-stack Next.js application with PostgreSQL is a suitable and practical choice for this Japanese language school management system. React provides the user interface, while Next.js provides the server-side capabilities needed for backend logic and APIs. PostgreSQL provides the relational data foundation. A modular monolith, strong authorization, and Agile delivery will help keep the initial product manageable while leaving room for future expansion.
