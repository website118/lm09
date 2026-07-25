<!--
SYNC IMPACT REPORT:
- Version Change: 0.0.0 -> 1.0.0 (Initial ratification of the LM09 Project Constitution)
- Added Principles:
  - I. Modular Architecture (6 Core LMS Modules)
  - II. Progress-Aware & Responsive UI
  - III. Strict Role-Based Access Control (RBAC)
  - IV. Robust Assessment & Automated Certification
  - V. E-Learning Standards Compliance (SCORM & SCORM Players)
- Modified Principles: None
- Removed Principles: None
-->
# LM09 Constitution

## Core Principles

### I. Modular Architecture (6 Core LMS Modules)
Every feature must fit cleanly into one of the 6 core modules: User & Access Management, Course & Content Management, Learning Delivery & Player, Assessment, Evaluation & Certification, Tracking & Reporting, and Communication & Interaction. Modules must maintain clean boundaries, communicating through well-defined APIs to facilitate independent maintenance and scaling.

### II. Progress-Aware & Responsive UI
The learner interface is the core of the system. All course players and UI elements must support dynamic responsiveness (desktop, tablet, mobile) and incorporate robust auto-saving for learning progress (Progress Auto-Save). Learning state must never be lost due to network or session interruptions.

### III. Strict Role-Based Access Control (RBAC)
Data and actions must be strictly guarded based on user roles: Learner (access course and submit tasks), Instructor (create courses, grade assignments, view analytics), and Admin (global system control). RBAC must be enforced on both the client (UI visibility) and server (API authorization).

### IV. Robust Assessment & Automated Certification
Quizzes (with random pooling and shuffling) and assignment submissions must have high integrity. Certification generation must use precise dynamic placeholders (name, course, date, score) and produce verified PDF outputs accompanied by secure QR code or reference ID tracking.

### V. E-Learning Standards Compliance (SCORM & SCORM Players)
Interoperability is non-negotiable. Standard content types (MP4, PDF, MP3) and SCORM packages must be supported natively, ensuring accurate recording of progress, scores, and completion states from external authoring tools.

## Technical & Security Constraints

All security-sensitive actions (such as grading, certificate generation, or user importing) must have full audit trails. External SCORM player integrations must run in isolated contexts (sandboxed iframes) to prevent cross-site scripting (XSS) or session hijacking. Data schemas for student grades and system configurations must remain backward-compatible to avoid disruption of ongoing student tracking.

## Quality Gates & Workflow Standards

Every pull request must be verified against compliance checks. Feature branches must provide comprehensive unit and integration test coverage—especially around progress-saving mechanics, role-based API endpoints, and PDF template compiling. No code may be merged without peer review from at least one core developer and passing CI workflows.

## Governance

This constitution serves as the ultimate authority on architectural design and coding standards for the LM09 project. Any deviation from these principles must be justified in writing, reviewed by the lead architect, and approved by the core engineering team. Principles can only be amended or updated using semantic versioning via PR review. Development guidelines in the repository must align with this document.

**Version**: 1.0.0 | **Ratified**: 2026-07-25 | **Last Amended**: 2026-07-25
