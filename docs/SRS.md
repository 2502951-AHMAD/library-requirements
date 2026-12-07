# Software Requirements Specification (SRS)
## Online Library System

### 1. Introduction

The Online Library System is designed to help library members search for books, borrow and return books, manage their accounts, and reserve books. Librarians can manage book records and monitor library activities. The system will also provide email notifications and book recommendations.

### 2. Version History

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| 0.1 | 03-Jan | Your Name | | Initial draft |
| 1.0 | 20-Jan | Your Name | Library Director | Baseline approved |

### 3. Requirements

| ID | Requirement | MoSCoW | Source | Acceptance Criteria | Status |
|---|---|---|---|---|---|
| REQ-001 | The system shall allow visitors to register using their name, member ID, and email address. | Must | Librarian interview | Duplicate member IDs are rejected and a confirmation email is sent. | Approved |
| REQ-002 | The system shall allow registered members to log in using their email and password. | Must | Student survey | After 3 failed login attempts, the account is locked for 15 minutes. | Approved |
| REQ-003 | The system shall allow users to search the catalogue by title, author, or ISBN. | Must | Student survey | Partial title searches return matching books; no matches display "No results found". | Approved |
| REQ-004 | The system shall allow a registered member to borrow up to 5 books at a time. | Must | Librarian interview | A request to borrow a 6th book is refused with a message. | Approved |
| REQ-005 | The system shall allow librarians to record returned books and update their availability. | Must | Issue-desk observation | A returned book appears as Available in search results. | Approved |
| REQ-006 | The system shall provide a 14-day loan period and display the due date. | Must | Library policy document | The due date is the borrow date plus 14 days and appears in the confirmation. | Approved |
| REQ-007 | The system shall calculate overdue fines at Rs.20 per day after a 3-day grace period. | Should | Workshop | Fine = Rs.20 multiplied by days late beyond the grace period; 5 days late results in Rs.40. | Approved |
| REQ-008 | The system shall send an email reminder 2 days before a book's due date. | Should | Student survey | A reminder email is sent 48 hours before the due date. | Approved |
| REQ-009 | The system shall allow members to reserve a book that is currently on loan. | Should | Student survey | The member is notified when the book is returned, and the reservation is held for 2 days. | Approved |
| REQ-010 | The system shall allow librarians to add, edit, and remove catalogue records. | Must | Librarian interview | A new catalogue record appears in search results immediately after saving. | Approved |
| REQ-011 | The system shall return search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Should | Workshop with IT team | A load test shows 95th percentile response time of 3 seconds or less. | Approved |
| REQ-012 | The system shall recommend up to 5 books based on a member's borrowing history. | Could | Workshop | Recommendations exclude books the member has already borrowed. | Approved |
| REQ-013 | The system shall provide a native mobile application. | Won't (this release) | Student survey | Not applicable; deferred to a later release. | Deferred |

### 4. Priority Explanation

- **Must:** Essential requirements for the system.
- **Should:** Important requirements, but not essential for the first release.
- **Could:** Useful features that may be added if resources allow.
- **Won't (this release):** Requirements deferred to a future release.

### 5. Baseline Information

Version 1.0 is the approved requirements baseline. It contains 12 approved requirements. REQ-013 is deferred to a future release. Any changes to approved baseline requirements must follow the change control process.
