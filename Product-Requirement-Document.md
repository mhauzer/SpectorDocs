## 1. Summary

Spector is a requirement management tool for software delivery teams and stakeholders working with requirement documentation. It acts as the source of truth and makes it easy to store and manage requirement information during their lifecycle including capturing, tracing, analysing and managing changes to information.

## 2. Problem Statement

Requirements often come from and live in different documents with no single source of truth or appropriate tools to manage them as a whole. That makes them hard to trace, analyse, maintain and it makes it hard to manage change. Without a centrally managed repository this leads to increased manual effort, reduced consistency, and difficulty tracking documentation. //Current state hard to trace, no requirements. 

## 3. Primary Stakeholder Groups (User Roles)

| Group | Role | Example roles |
| --- | --- | --- |
| **Authors/Analysts** | Triage requests, translate them into proper requirements, and keep them accurate. Creating, editing, deleting. | BAs, product owner when drafting, domain SMEs writing |
| **Reviewers** | Comment on a drafted requirement and check it's clear, feasible, testable and compliant. Verify history and traceability for audit and compliance. They advise but don't decide. | Developers and QA (feasibility, testability), architects, UX, security, compliance and legal, auditors, compliance readers |
| **Approvers** | Approve, reject or send back; own scope, priority and change. Also control what goes into a release. | Product owner, sponsor, client as decision-maker, project manager, release manager, steering |
| **Implementers** | Take approved requirements from the repo and build, test and ship against them. | Developers, testers, DevOps, tech writers |
| **Administrators** | Set up and maintain the tool: workflows, permissions, templates and integrations. | System admins, tool owners, PMO |

## 4. Requirement Specification writing guidlines
- **Clear** — no jargon, no ambiguity, specific examples provided
- **Complete** — no room for assumptions, all details specified including frequency, accuracy expectations and integration needs
- **Consistent** — requirements don't contradict each other
- **Testable** — defines specific measurable criteria that can be verified. "Reduce costs by 10%" is testable. "Improve performance" is not.
- **Traceable** — can be linked throughout the project lifecycle to design, test cases and implementation
- **Atomic** — each requirement represents a single function only. If you can split it into two requirements, you should.

## 5. Requirements
### Label Grammar

- **(P1)** - requirement definition
- **(P1.1)** - sub requirement definition
- **(P1:S2)** - project stage reference
- **(>P1)** - requirement reference
- **(>?)** - unknown / generic requirement reference

## (REQ1) General Requirements

**(REQ1.1)** The app should have a GUI.

**(REQ1.2)** The Users should be able to access the app from their desktops.

**(REQ1.3)** The Users should be able to access the app regardless of their work context, whether they are employed by the company, working on client projects, freelancing, or managing private projects.

**(REQ1.4)** The app should be easy to use.

**(REQ1.5)** The app should be user-friendly and resilient to mistakes.

**(REQ1.6)** User should be able to recover from mistakes easily.

## (REQ2) Requirement

**(REQ2.1)** A requirement consists of:

- **(REQ2.1.1)** (>REQ2.2) a label
- **(REQ2.1.2)** (>REQ2.3) a description
- **(REQ2.1.3:S2)** a set of relationships to other requirements
- **(REQ2.1.4:S2)** a status

### (REQ2.2) Requirement Label

**(REQ2.2.1)** A Requirement Label uniquely identifies a requirement.

**(REQ2.2.2)** A Requirement Label is composed of:

- **(REQ2.2.2.1)** a prefix
- **(REQ2.2.2.2)** a numeric identifier

*MHA: Label examples: (REQ1), (S2)*  

**(REQ2.2.3)** Requirement label identifier values should be managed automatically.

**(REQ2.2.4)** Users should be able to change the requirement label prefix on demand.

### (REQ2.3) Requirement Description

**(REQ2.3.1)** A Requirement Description is a textual explanation of the requirement.

- **(REQ2.3.1.1)** Maximum length of the requirement description should be limited to a reasonable number of characters to ensure clarity and conciseness.

## (REQ3:S2) Requirements Graph

**(REQ3.1:S2)** Requirements can be connected to each other by relationships.

## (REQ4) Requirements Specification Document

**(REQ4.1)** A Requirement Specification Document contains the following elements:

- **(REQ4.1.1)** document header:
  - **(REQ4.1.1.1)** document title
  - **(REQ4.1.1.2)** document author
  - **(REQ4.1.1.3)** document version
  - **(REQ4.1.1.4)** document creation date
  - **(REQ4.1.1.5)** document last modification date
- **(REQ4.1.2:S2)** change log
- **(REQ4.1.3)** a list of requirements
- **(REQ4.1.4)** document unsaved changes status

**(REQ4.4)** By default, the application should open with no active document.

### (REQ4.2) Displaying a Requirement Specification

**(REQ4.2.1)** The application should display the contents of the opened requirement specification document:

- **(REQ4.2.1.1)** (>REQ4.1.1) document header
- **(REQ4.2.1.2)** (>REQ4.1.3) list of requirements
- **(REQ4.2.1.3)** (>REQ4.1.4) document unsaved changes status

**(REQ4.2.2)** Every (>REQ2) requirement should be displayed with its:

- **(REQ4.2.2.1)** (>REQ2.2) label
  - **(REQ4.2.2.1.1)** (>REQ2.2) labels should be displayed in parentheses.
  - **(REQ4.2.2.1.2)** (>REQ2.2) labels should be displayed with bold text.
- **(REQ4.2.2.2)** (>REQ2.3) description

**(REQ4.2.3)** Requirements should be stored and displayed in label order. Any change to their displayed order should also update the document order and saved file order.

### (REQ4.3) Creating a New Requirement Specification

**(REQ4.3.1)** The User should be able to create a new requirement specification document.

**(REQ4.3.2)** The file name should be specified by the User in the moment of the first (>REQ4.4) save operation.

**(REQ4.3.3)** A new document should be treated as having unsaved changes.

### (REQ4.4) Saving the Current Requirement Specification Document to a File

**(REQ4.4.1)** The User should be able to save the current requirement specification document.

**(REQ4.4.2)** The User should be able to specify the file name and location when saving the requirement specification document for the first time.

**(REQ4.4.3)** If the requirement specification document is saved for the first time, the application should automatically set the following header fields:

- **(REQ4.4.3.1)** document last modification date

**(REQ4.4.4)** If the requirement specification document is saved after (>REQ4.4.3) the first time, the application should automatically update the document last modification date header field.

**(REQ4.4.5)** After the document is saved, the unsaved changes status should be set to false.

### (REQ4.5) Opening an Existing Requirement Specification from a File

**(REQ4.5.1)** The User should be able to open an existing requirement specification document from a file.

### (REQ4.6) Closing a Requirement Specification Document

**(REQ4.6.1)** The User should be able to close the current requirement specification document.

**(REQ4.6.2)** If there are unsaved changes, the application should prompt the User to save the document before closing it.

### (REQ4.7) Editing Requirement Specification

**(REQ4.7.1)** The User should be able to modify the following parts of the header:
  
- **(REQ4.7.1.1)** document title
- **(REQ4.7.1.2)** document author
- **(REQ4.7.1.3)** document version

**(REQ4.7.2)** The User should be able to do the following operations on requirements within the requirement specification document:

- **(REQ4.7.2.1)** add requirements
  - **(REQ4.7.2.1.1)** If a requirement is selected, the new requirement is inserted immediately after it in the displayed order, using its prefix and next number. Following labels with the same number as the selected requirement retain their prefixes and are increased by one to preserve the insertion order. Subsequent labels retain their prefixes and are increased by one only while their numbers are consecutive with the selected requirement; renumbering stops at the first numbering gap. Labels before the insertion point remain unchanged. If none is selected, the new requirement is appended.
- **(REQ4.7.2.2)** edit requirements
- **(REQ4.7.2.3)** remove requirements
- **(REQ4.7.2.4:S2)** reorder requirements
  - When a requirement is moved, close the contiguous numeric sequence at its source and shift the contiguous numeric sequence at its destination. Stop at the first numeric gap and preserve each requirement's label prefix.

## (REQ5) Undo and Redo

**(REQ5.1)** The User should be able to undo the most recent operations performed on the requirement specification document.

**(REQ5.2)** The list of operations that can be undone:

- **(REQ5.2.1)** add requirement
- **(REQ5.2.2)** edit requirement's description
- **(REQ5.2.3)** edit requirement's label prefix
- **(REQ5.2.4)** remove requirement
- **(REQ5.2.5)** reorder requirement
- **(REQ5.2.6:S2)** edit document title
- **(REQ5.2.7:S2)** edit document author
- **(REQ5.2.8:S2)** edit document version
- **(REQ5.2.9:S2)** edit default requirement's label prefix defined in the document header
- **(REQ5.2.10:S2)** update requirements prefixes

**(REQ5.3)** The User should be able to undo multiple operations in sequence, up to the point where no more operations can be undone.

**(REQ5.3.1)** The maximum number of operations that can be undone is 10.

**(REQ5.3.1:S2)** The maximum number of operations that can be undone is 100.

**(REQ5.4)** The application should provide a way for the User to view the list of operations that can be undone.

**(REQ5.5)** The list of operations that can be undone should be stored in the same file as the requirement specification document.

**(REQ5.5:S2)** The application should provide a way for the User to redo operations that have been undone.

**(REQ5.6:S2)** The application should provide a way for the User to view the list of operations that can be redone.

## Keyboard shortcuts
<details>
<summary>shortcut list</summary>

| Action | Shortcut |
| ------ | -------- |
| New Specification | CTRL+N |
| Open Specification | CTRL+O |
| Save Specification | CTRL+S |
| Close Specification | CTRL+W |
| Exit | CTRL+Q |
| Add Requirement | CTRL+SHIFT+A |
| Delete Requirement | CTRL+SHIFT+R |
| Edit Requirement | CTRL+SHIFT+E |
| View Requirement | CTRL+SHIFT+V |
| Accept the Requirement Details dialog | CTRL+ENTER or CTRL+RETURN |.

</details>
