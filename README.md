1. What ACTS Is

ACTS is the official ticketing and issue-tracking system for Avid College.

It provides a single, auditable, role-based platform to:

Receive student and staff issues

Verify identity for sensitive actions

Resolve issues at the correct level

Escalate when authority is required

Track accountability across departments

Eliminate undocumented calls, messages, and informal handling

ACTS is not just a helpdesk — it is a college-wide governance system.

2. Core Design Principles

Single Identity Source
All users authenticate via Google Workspace SSO.

Google Groups = Source of Truth (Staff)
Staff permissions are derived from Google Workspace Groups, not from ACTS UI role assignment.

Fixed Roles, Fixed Capabilities
Role capabilities are hardcoded in ACTS (simple, predictable, secure).

Frontdesk-First Intake
Reception is the single controlled intake point (Tier-0).

Student Transparency, Staff Privacy
Clear separation between Public and Internal communication.

No Silent Failures
Automation ensures no ticket is ignored or forgotten.

3. Users & Actors
Students

Domain: @student.avidcollege.edu.mv

No Google Groups

Can:

Create tickets

View their own tickets

Comment publicly

Upload attachments

Reopen within allowed window

Cannot reset passwords themselves

Reception (Frontdesk / Tier-0)

First point of contact for all tickets

Verifies identity for sensitive actions

Resolves simple issues

Routes tickets to departments

Handles password reset requests

Communicates progress to students

Department Staff

Handle tickets only after Frontdesk forwards them

Roles:

Member

Coordinator

Head

SMT / EXCO

Oversight role

Handles escalations only

Resolves escalations, not departmental tickets

Admin

System custodians

Configure departments, ticket types, programmes, automation, reports

Do not handle tickets operationally

4. Departments (Final)
Department	Code
Registration	reg
IT	it
Finance	fin
Faculty of Business Management	fbm
Faculty of Education	fe
Faculty of Islamic Studies & Law	fisl
Avid School of Aviation	asa
Centre for Foundation Studies	cfs
Centre for Research & Innovation	cri
5. Google Workspace Groups (Authorization Source)
Global Groups

acts-admin@avidcollege.edu.mv

acts-smt@avidcollege.edu.mv

acts-reception-head@avidcollege.edu.mv

acts-reception-member@avidcollege.edu.mv

Department Role Groups

For each department code:

acts-<dept>-member@avidcollege.edu.mv

acts-<dept>-coordinator@avidcollege.edu.mv

acts-<dept>-head@avidcollege.edu.mv

Important

ACTS checks direct group membership only

Nested groups may exist for email lists, but are ignored for permissions

6. Role Capabilities (Hardcoded)
Student

Create ticket

View own tickets

Public comments & attachments

Reopen ticket (within allowed window)

Reception Member

View Frontdesk queue

Search students (DB → Google Directory)

Create tickets on behalf

Public comments

Resolve simple issues

Forward tickets to departments

Bulk forward tickets

Reception Head

All Reception Member actions

Correct misselected department

Mark invalid / duplicate requests

View frontdesk statistics

Department Member

View department tickets

Public & internal comments

Internal attachments

Department Coordinator

All Member actions

Assign tickets

Edit metadata

Change status:

Processing

Waiting on Student

Manage collaborators

Department Head

All Coordinator actions

Resolve / Reject / Cancel

Mark duplicate

Escalate to SMT

SMT

View all tickets (read-only)

View escalation queue

Internal comments on escalations

Resolve escalations only if assigned handler

SMT never closes department tickets directly

Admin

Manage departments

Manage programmes & ticket types

View reports

Run automation

System configuration

7. Queues & Ownership

ACTS uses three queues only:

Queue	Purpose
Frontdesk	Intake, verification, simple resolution
Department	Departmental handling
SMT	Escalation handling

Controlled by:

current_queue = frontdesk | department | smt


A ticket always belongs to exactly one queue.

8. Ticket Creation & Intake
Student-Created Ticket

Student logs in via Google SSO

Selects department, programme, type

Ticket is created with:

current_queue = frontdesk

status = Open

Student receives confirmation

Public “Account Access Request” (No Login)

Used only when student cannot access email.

Student submits:

Student ID

ID number (or partial)

Contact phone

Generic response shown

Ticket created:

current_queue = frontdesk

student_id = NULL

verification_status = Pending

No account existence is disclosed.

9. Frontdesk Workflow (Tier-0)

Reception may:

Verify identity (for sensitive cases)

Resolve issue directly OR

Forward ticket to selected department

Bulk forward multiple tickets

Departments do not see tickets until forwarded.

Resolving at Frontdesk

Ticket marked Resolved

resolved_by = frontdesk

Student notified

Ticket never reaches department

Forwarding to Department

current_queue = department

forwarded_by, forwarded_at logged

Department notified

10. Ticket Status Lifecycle

Open

Processing

Waiting on Student

Escalated

Resolved

Reopened

Duplicate

Cancelled

Rejected

Status is the single source of truth.

11. Password Reset & Account Access (Critical Workflow)
Core Security Rule

Students never reset passwords themselves.

Intake Methods

Public Account Access Request (no login)

Phone / Viber / Walk-in (Reception creates ticket)

Both enter the same workflow.

Reset Workflow

Reception verifies identity

Reception attempts password reset

Ticket status becomes:

Reset Issued (Pending Confirmation)


Reception calls student with temporary credentials

Outcomes

A. Student logs in successfully

Ticket marked:

Access Confirmed → Resolved


B. Google blocks access (lock / hold)

Reception forwards to IT

IT resolves Workspace-level issue

Ticket resolved by IT

Student notified

All actions are audited.
No passwords are stored.

12. Department Workflow

Department sees tickets only after forwarding.

Action	Role
Comment (public/internal)	Member
Assign / edit metadata	Coordinator
Processing / Waiting	Coordinator
Resolve / Reject	Head
Escalate	Head

Collaborators:

Internal-only visibility

No ownership transfer

13. Escalation to SMT

Department Head escalates

Severity selected

SMT handler assigned

Ticket moves to current_queue = smt

SMT Rules

All SMT can view

Only assigned handler acts

SMT resolves escalation

Ticket returns to department for final closure

14. Reopen Workflow

Student may reopen within allowed window

Ticket returns to Frontdesk

Workflow restarts from intake

15. SLA & Automation
SLA Tracking

First Response SLA

Resolution SLA

Paused during “Waiting on Student”

Nightly Automation

Flags stale tickets

Flags SLA breaches

Sends summaries to:

Department Heads

SMT (for escalations)

No ticket can be ignored.

16. Audit & Compliance

ACTS logs:

Queue changes

Status changes

Assignments

Escalations

Identity verification

Password reset attempts

Visibility changes

Attachments

No hard deletes — only auditable outcomes.

17. Technical Stack

PHP 8.x

MySQL / MariaDB

Google OAuth2 (SSO)

Google Admin SDK (group membership)

AJAX frontend

CRON automation

SMTP / Google Mail

18. System Guarantees

ACTS guarantees:

No unauthenticated password resets

No undocumented actions

No lost tickets

Clear ownership at every stage

Full student transparency

Full staff accountability

19. One-Line Summary

ACTS is the single authoritative system that governs how Avid College receives, verifies, resolves, escalates, and audits institutional issues — securely, transparently, and at scale.
