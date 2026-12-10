# SWE301 Assignment 3 — System Models and Software Architecture

**Smart Study Planner · Group D**  

**Team members:** Loulwah Alsahali, Malak Alenezi, and Rifal Meshari Alkhudhair

Smart Study Planner helps university students record deadlines, generate weekly study plans, and update them when tasks change. The **Student** uses the planner. The **Administrator** maintains user accounts and the simulated course catalogue and loads demonstration data. Students enter deadlines manually. Microsoft Teams integration remains an optional investigation outside the three core workflows. Assignment 1 defines the actors and FR-01–FR-08. Assignment 2 carries those requirements into Sprint 1 issues #2–#5, which inform the semester setup, scheduling, reminder and domain models below.

Each section includes the diagram, its editable Mermaid source, and PNG and SVG exports.

## 1. System context

```mermaid

flowchart LR

    Student["Student"]

    Admin["Administrator"]

    Planner["Smart Study Planner"]

    Email["Test Email Service"]

    Student -->|"Sign-in, courses, tasks and planning preferences"| Planner

    Planner -->|"Dashboard, study plan, progress and in-app reminders"| Student

    Admin -->|"Sign-in, accounts, course catalogue and demo data"| Planner

    Planner -->|"Maintenance results"| Admin

    Planner -->|"Reminder email requests"| Email

    Email -->|"Delivery status"| Planner

```

[Mermaid source](diagrams/mermaid/01-system-context.mmd) · [PNG image](diagrams/images/01-system-context.png) · [SVG image](diagrams/images/01-system-context.svg)

The boundary treats Smart Study Planner as one system. Students send course selections, tasks, availability and session changes and receive dashboard data, plans, progress and in-app reminders. Administrators send account and catalogue changes and demonstration data. The Test Email Service accepts reminder requests and supplies delivery outcomes. This view covers W1–W3 and FR-01 through FR-08. The prototype assumes a simulated email destination.

## 2. Use-case diagram

```mermaid

flowchart LR

    Student["Student<br/>Actor"]

    Admin["Administrator<br/>Actor"]

    Email["Test Email Service<br/>Supporting actor"]

    subgraph Planner["Smart Study Planner"]

        Login(["Sign in to the planner"])

        subgraph W1["W1 · Set up my semester"]

            Courses(["Manage my courses"])

            Tasks(["Manage assignments and exams"])

            Dashboard(["View deadline dashboard"])

        end

        subgraph W2["W2 · Weekly study planning"]

            Plan(["Generate weekly study plan"])

            Progress(["Adjust sessions and track progress"])

        end

        subgraph W3["W3 · Reminders and updates"]

            Configure(["Configure reminder lead times"])

            Receive(["Receive deadline reminders"])

            Update(["Keep my study plan up to date"])

        end

        subgraph Maintenance["Administration"]

            Accounts(["Manage user accounts"])

            Catalogue(["Maintain the course catalogue"])

            Demo(["Load simulated demo data"])

        end

    end

    Student --- Login

    Student --- Courses

    Student --- Tasks

    Student --- Dashboard

    Student --- Plan

    Student --- Progress

    Student --- Configure

    Student --- Receive

    Student --- Update

    Admin --- Login

    Admin --- Accounts

    Admin --- Catalogue

    Admin --- Demo

    Email --- Receive

```

[Mermaid source](diagrams/mermaid/02-use-case.mmd) · [PNG image](diagrams/images/02-use-case.png) · [SVG image](diagrams/images/02-use-case.svg)

In the Mermaid use-case view, rounded nodes are user goals and lines connect each goal to its actors. Student goals cover course and task management and deadline viewing (W1, FR-02–FR-04), weekly planning and progress (W2, FR-05–FR-06), and reminder preferences, delivery and plan updates (W3, FR-07–FR-08). Both human actors access role-appropriate tools through FR-01. The three administration goals come from the proposal's project scope. The Test Email Service supports reminder delivery. The plan update is triggered by a student changing a task.

## 3. W1 sequence — Set up my semester

```mermaid

sequenceDiagram

    actor Student

    participant UI as Web Interface

    participant Identity as Identity Service

    participant Semester as Semester Service

    participant Reminders as Reminder & Update Service

    participant Repo as Repository

    Student->>UI: Sign in with university email and password

    UI->>+Identity: Authenticate and check role

    Identity->>+Repo: Read UserAccount and stored password hash

    Repo-->>-Identity: Account and role

    Identity-->>-UI: Student session or denial

    alt Authentication succeeds

        Student->>UI: Select a catalogue course

        UI->>+Semester: Add course to the planner

        Semester->>+Repo: Save Enrollment

        Repo-->>-Semester: Enrollment saved

        Semester-->>-UI: Confirm course selection

        Student->>UI: Submit assignment or exam details

        UI->>+Semester: Validate task fields and ownership

        alt Task details are valid

            Semester->>+Reminders: Save Task and schedule initial reminders

            Reminders->>+Repo: Save Task and pending ReminderNotification records

            Repo-->>-Reminders: Task and reminders saved

            Reminders-->>-Semester: Confirm task and reminder schedule

            Semester-->>UI: Task created

        else Task details are invalid

            Semester-->>UI: Return field errors

            UI-->>Student: Show errors and keep form entries

        end

        deactivate Semester

        Student->>UI: View or filter deadlines

        UI->>+Semester: Request deadline dashboard

        Semester->>+Repo: Read student deadlines

        Repo-->>-Semester: Student deadlines

        Semester-->>-UI: Sorted deadlines with overdue and 48-hour flags

        UI-->>Student: Display the deadline dashboard

    else Credentials or role are invalid

        UI-->>Student: Show sign-in error or access denial

    end

```

[Mermaid source](diagrams/mermaid/03-sequence-w1.mmd) · [PNG image](diagrams/images/03-sequence-w1.png) · [SVG image](diagrams/images/03-sequence-w1.svg)

The Student signs in through the Identity Service (FR-01), selects a catalogue course (FR-02), and enters an assignment or exam (FR-03). The Semester Service checks the details and asks the Reminder & Update Service to save the Task and its pending ReminderNotification records (FR-07). Invalid credentials block access, and invalid task data returns field errors. The dashboard sorts by due date, filters by course and status, and flags overdue tasks and tasks due within 48 hours (FR-04). Activation bars show when participants execute. Dashed arrows show returned data or confirmation.

**Modeling decisions.** Use Kuwait local time for input and display. Require positive estimated hours and a weight from 0 to 100 percent. For active tasks, mark deadlines earlier than the current time overdue and deadlines from now through the next 48 hours inclusive due soon. Check role and record ownership on protected operations. A student can remove a course once it has no active tasks. The system archives the Enrollment to retain history. These rules represent decisions for issue #2.

## 4. W2 sequence — Generate and follow a weekly study plan

```mermaid

sequenceDiagram

    actor Student

    participant UI as Web Interface

    participant Scheduling as Scheduling Service

    participant Repo as Repository

    Student->>UI: Set availability and a daily study limit

    Note over Student,UI: Daily limit defaults to four study hours

    Student->>UI: Generate a weekly study plan

    UI->>+Scheduling: Generate plan for the selected week

    Scheduling->>+Repo: Read active tasks and completed study effort

    Repo-->>-Scheduling: Planning inputs

    alt All required study time fits

        Scheduling->>+Repo: Save settings and StudySession records

        Repo-->>-Scheduling: Plan and settings saved

        Scheduling-->>UI: Saved plan with break suggestions

    else Workload exceeds capacity

        Scheduling->>+Repo: Save settings and sessions that fit

        Repo-->>-Scheduling: Partial plan saved

        Scheduling-->>UI: Plan, overload warning and unscheduled effort

    end

    deactivate Scheduling

    UI-->>Student: Display the plan and any overload warning

    opt Student adjusts a session (FR-06)

        Student->>UI: Move a session or mark it complete

        UI->>+Scheduling: Validate the requested change

        alt Adjustment is valid

            Scheduling->>+Repo: Save StudySession and read course totals

            Repo-->>-Scheduling: Updated session and totals

            Scheduling-->>UI: Updated plan and course progress

        else Proposed move is invalid

            Scheduling-->>UI: Reject move and explain the reason

        end

        deactivate Scheduling

        UI-->>Student: Show the updated plan or the rejection reason

    end

```

[Mermaid source](diagrams/mermaid/04-sequence-w2.mmd) · [PNG image](diagrams/images/04-sequence-w2.png) · [SVG image](diagrams/images/04-sequence-w2.svg)

The authenticated student sets availability and a daily study limit. The Scheduling Service places sessions using upcoming deadlines, weights and remaining estimated effort (FR-05). It saves the plan with break suggestions and returns an overload warning and unscheduled effort when the available hours are insufficient. The adjustable daily limit defaults to four hours. The **Should** behavior (FR-06) lets a student mark a study session complete or move it to a valid slot. Moves that overlap, exceed the availability or daily limit, or finish after the deadline are rejected.

**Modeling decisions.** Plan the selected calendar week in local time. Rank active tasks by due date, then by higher weight, then by Task ID. Calculate remaining effort as estimated hours minus completed study time, with zero as the minimum. Show overdue work on the dashboard and warn if its remaining effort cannot be placed before the deadline. Breaks occupy availability, and only study minutes count toward the daily limit. Course progress is the percentage of sessions completed in that course and week. Show an empty state when no sessions exist. These choices address issue #3.

## 5. W3 sequence — Respond to a reminder and keep the plan up to date

```mermaid

sequenceDiagram

    actor Student

    participant UI as Web Interface

    participant Reminders as Reminder & Update Service

    participant Scheduling as Scheduling Service

    participant Repo as Repository

    participant Email as Test Email Service

    activate Reminders

    Reminders->>Reminders: Internal scheduler ticks

    Reminders->>+Repo: Claim a due ReminderNotification for an active Task

    Repo-->>-Reminders: Due ReminderNotification and Task

    Reminders->>Repo: Record in-app delivery status

    Reminders-->>UI: Publish in-app reminder

    UI-->>Student: Display in-app reminder

    Reminders->>+Email: Submit test email using the notification ID

    alt Email is delivered

        Email-->>Student: Deliver email reminder

        Email-->>Reminders: Return delivery outcome

        Reminders->>Repo: Record successful email delivery

    else Email delivery fails

        Email-->>Reminders: Return failure status

        Reminders->>Repo: Record failure for retry on the same notification

    end

    deactivate Email

    deactivate Reminders

    Student->>UI: Change deadline, cancel, mark done or delete

    UI->>+Reminders: Apply authorized Task change

    alt Deadline changes

        Reminders->>+Scheduling: Recalculate affected future StudySessions

        Scheduling->>+Repo: Read Task and future StudySessions

        Repo-->>-Scheduling: Tasks and scheduled sessions

        Scheduling-->>-Reminders: Replacement sessions and any warning

        Reminders->>+Repo: Save Task, revised ReminderNotifications and sessions

        Repo-->>-Reminders: New deadline and linked updates saved

    else Task is cancelled, done or deleted

        Reminders->>+Repo: Save Task change and remove pending notifications and future sessions

        Repo-->>-Reminders: Task change and linked updates saved

    end

    Reminders-->>-UI: Updated plan, task status and course progress

    UI-->>Student: Display the updated dashboard and study plan

```

[Mermaid source](diagrams/mermaid/05-sequence-w3.mmd) · [PNG image](diagrams/images/05-sequence-w3.png) · [SVG image](diagrams/images/05-sequence-w3.svg)

The internal scheduler starts reminder delivery. The Reminder & Update Service claims due ReminderNotification records for active Tasks and delivers them in-app and by test email (FR-07). The Student starts the task-update portion by acting on a reminder. The default lead times are three days and one day, and students can change them. A student can change the deadline, cancel, mark the task done or delete it. After a date or time change, the Scheduling Service recalculates affected future StudySession records. The Reminder & Update Service saves the Task, the replacement sessions and the revised ReminderNotification records together. Cancellation, completion and deletion remove pending reminders and future sessions (FR-08 and issues #4, #8 and #12). The student sees the updated dashboard, schedule and course progress. Moving or completing a study session from a reminder uses the FR-06 adjustment shown in W2.

**Modeling decisions.** Keep completed study sessions and hide deleted Tasks using `deletedAt`. Skip reminder times that have already passed. The Repository stores one ReminderNotification per Task and scheduled occurrence. A delivery claim and separate channel statuses prevent a repeat scheduler run from creating another in-app alert. Retry a failed email against the same notification record while keeping the in-app alert available. These choices describe the prototype design for issues #4, #8 and #12.

## 6. Domain model

```mermaid

classDiagram

    class UserAccount {

        accountId

        universityEmail

        passwordHash

        role

        dailyStudyLimitHours

    }

    class Enrollment {

        enrollmentId

        studentId

        courseId

        archivedAt

    }

    class Course {

        courseId

        code

        title

        semester

        instructorName

    }

    class Task {

        taskId

        title

        type

        dueAt

        weight

        estimatedHours

        status

        deletedAt

    }

    class AvailabilitySlot {

        slotId

        dayOfWeek

        startTime

        endTime

    }

    class StudySession {

        sessionId

        startAt

        durationMinutes

        status

    }

    class ReminderSettings {

        settingsId

        studentId

        leadDays

    }

    class ReminderNotification {

        notificationId

        scheduledAt

        leadDays

        inAppStatus

        emailStatus

        readAt

    }

    UserAccount "1" -- "0..*" Enrollment : selects

    Enrollment "0..*" -- "1" Course : references

    Enrollment "1" -- "0..*" Task : contains

    UserAccount "1" -- "0..*" AvailabilitySlot : sets

    UserAccount "1" -- "0..1" ReminderSettings : configures

    Task "1" -- "0..*" StudySession : has sessions

    Task "1" -- "0..*" ReminderNotification : schedules

```

[Mermaid source](diagrams/mermaid/06-domain-model.mmd) · [PNG image](diagrams/images/06-domain-model.png) · [SVG image](diagrams/images/06-domain-model.svg)

The eight concepts support W1–W3 and FR-01–FR-08. A UserAccount has the Student or Administrator role and a salted password hash. Each Enrollment links one student account to one catalogue Course and owns its Tasks. A Task represents either an assignment or an exam and can have multiple StudySessions and ReminderNotifications. AvailabilitySlot stores planning windows. ReminderSettings stores the student's lead-time preferences.

**Modeling decisions.** Student-only links apply to enrollments, availability and reminder settings. Saved StudySession records represent the weekly plan. Each ReminderNotification represents one scheduled occurrence, with separate in-app and email delivery statuses. The prototype uses the default lead times when there is no ReminderSettings record. Optional `archivedAt` and `deletedAt` timestamps keep enrolment and study history accessible.

## 7. Architecture and decision

```mermaid

flowchart TB

    Users["Student and Administrator"]

    Email["Test Email Service"]

    subgraph System["Smart Study Planner boundary"]

        subgraph Presentation["Presentation layer"]

            UI["Web Interface"]

        end

        subgraph Application["Application layer"]

            Identity["Identity Service<br/>W1 authentication and roles"]

            Semester["Semester Service<br/>W1 courses, tasks and dashboard"]

            Scheduling["Scheduling Service<br/>W2 plan and progress"]

            Reminders["Reminder & Update Service<br/>W3 delivery and Task changes"]

        end

        subgraph Data["Data layer"]

            Repo["Repository"]

            DB[("Project database")]

        end

    end

    Users -->|"HTTPS"| UI

    UI -->|"Authenticate"| Identity

    UI -->|"Manage semester"| Semester

    UI -->|"Plan or adjust sessions"| Scheduling

    UI -->|"Manage reminders or update Task"| Reminders

    Semester -->|"Schedule ReminderNotification"| Reminders

    Reminders -->|"Recalculate future sessions"| Scheduling

    Identity --> Repo

    Semester --> Repo

    Scheduling --> Repo

    Reminders --> Repo

    Repo -->|"Read and write planner data"| DB

    Reminders -->|"Send test email and record outcome"| Email

```

[Mermaid source](diagrams/mermaid/07-architecture.mmd) · [PNG image](diagrams/images/07-architecture.png) · [SVG image](diagrams/images/07-architecture.svg)

**Primary pattern: layered architecture.** The presentation layer is the Web Interface. The application layer contains the Identity Service for authentication and roles, the Semester Service for W1, the Scheduling Service for W2 and replanning, and the Reminder & Update Service to schedule, deliver and revise ReminderNotification records for W1 and W3. Scheduling and reminder rules live in the application services. The data layer provides persistence through the Repository and project database. The boundary encloses all three layers. Labeled arrows show how the services collaborate across workflows. The scheduler runs inside the application layer and sends mail through the external Test Email Service. These layers fit a small web application whose workflows share tasks, schedules and reminders.

**Benefit.** The team can test scheduling and reminder rules independently of the web screens. **Limitation.** A task change crosses application services and the data layer, so the services must coordinate writes to keep the dashboard, future sessions and reminders consistent. The design assumes one application deployment and one shared database, with the related changes committed together.

## Workflow coverage

| Workflow | Related use cases | Sequence diagram | Main architecture component |

| --- | --- | --- | --- |

| W1 — Set up my semester (FR-01–FR-04) | Sign in to the planner, Manage my courses, Manage assignments and exams, View deadline dashboard | [W1 sequence](#3-w1-sequence--set-up-my-semester) | **Semester Service**, with Identity Service for authentication |

| W2 — Generate and follow a weekly study plan (FR-05–FR-06) | Generate weekly study plan, Adjust sessions and track progress | [W2 sequence](#4-w2-sequence--generate-and-follow-a-weekly-study-plan) | **Scheduling Service** |

| W3 — Respond to a reminder and keep the plan up to date (FR-07–FR-08) | Configure reminder lead times, Receive deadline reminders, Keep my study plan up to date | [W3 sequence](#5-w3-sequence--respond-to-a-reminder-and-keep-the-plan-up-to-date) | **Reminder & Update Service**, with Scheduling Service for replanning |

**Sprint 1 traceability.** Issue [#2](https://github.com/Loulwah-M/Smart-Study-Planner/issues/2) informs W1, [#3](https://github.com/Loulwah-M/Smart-Study-Planner/issues/3) informs W2, and [#4](https://github.com/Loulwah-M/Smart-Study-Planner/issues/4) informs W3. Issue [#5](https://github.com/Loulwah-M/Smart-Study-Planner/issues/5) informs the domain model and role and ownership checks across all three workflows.

The models also carry forward the proposal's non-functional requirements. NFR-01 sets targets for the dashboard, weekly scheduling, reminder delivery and automatic updates. NFR-02 informs the use of simulated data, salted password hashes and authorization checks. NFR-03 applies to W1 usability and the accessibility of the dashboard, task form and schedule. These are design and acceptance targets for the prototype.

## Sources and AI assistance

- SWE301 Assignment 3, *System Models and Software Architecture*, v1.1, pp. 1–2 and 8–9.

- SWE301 handouts: Day 13, system boundaries, use cases and class models; Day 14, architectural representations; Day 15, layered architecture; and Day 16, sequence models and activation bars.

- [Group D Assignment 1 proposal](PROJECT_PROPOSAL.md), [Sprint 1 plan](SPRINT_1_PLAN.md), and [GitHub Project board](https://github.com/users/Loulwah-M/projects/1).

- GitHub backlog for [setup (#2)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/2), [scheduling (#3)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/3), [reminders and updates (#4)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/4), [domain and access controls (#5)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/5), [identity and access controls (#6)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/6), [task management (#8)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/8), [progress (#11)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/11) and [reminder implementation (#12)](https://github.com/Loulwah-M/Smart-Study-Planner/issues/12).

**AI assistance.** ChatGPT helped analyze the assignment briefs and repository, generate the editable Mermaid diagrams and image exports, and draft the explanations and coverage table. The models use the project proposal and linked sprint issues as their requirements sources. The explanatory notes identify modeling decisions for issues that remain open.
Define and review semester setup requirements · Issue #2 · Loulwah-M/Smart-Study-Planner
Required outcome A reviewed, testable specification for semester setup and the deadline dashboard. Acceptance criteria ☐ Describe Student and Administrator permissions and the complete W1 flow: log...
 
