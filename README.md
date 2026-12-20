# Two-Factor Authentication Simulator

A software engineering design for a two-factor authentication system, written for a CSE262 Software Engineering team project (3 members). This repository holds the design and the report, not a running program: the project specified, modelled and planned the system but did not build it.

## What it is

The design for a login flow that asks for a second factor after the password. The user submits a username and password, the server validates them, generates a one-time verification code, and the user has to enter that code before access is granted. Sending the code by email or SMS is simulated rather than real.

The report's own framing: passwords alone fall to phishing, brute force and leaked credentials, and a second, short-lived code closes most of that gap without asking the user to carry a second device.

## What the design covers

- **Functional requirements:** credential entry, validation against stored users, generation of a unique code, simulated delivery, code entry and verification, and rejection of bad logins or expired codes.
- **Non-functional requirements:** no plain-text secrets, a simple interface, correct rejection of invalid attempts, sub-2-second authentication in the simulated environment, and room for concurrent sessions.
- **Architecture:** a client that shows the login and code forms, an application server that holds the authentication logic and generates codes, and a database for credentials and temporary codes.
- **UML:** an activity diagram of the flow, a sequence diagram across client, server and database, and a deployment diagram for the simulator.
- **Planned stack:** HTML/CSS/JavaScript on the front end; Python with Flask or Node.js on the server; MySQL or SQLite for storage; bcrypt or hashlib for password hashing; Flask-Login for sessions.
- **Design approach:** MVC, with the model owning data and code storage, the view owning the forms, and the controller owning login and verification, developed iteratively.
- **Testing plan:** five cases - correct credentials, wrong password, correct credentials with a wrong code, correct credentials with a valid code, and an expired code - with the expected result for each.

## Files

```
docs/CSE262-two-factor-authentication-report.pdf   Project report: requirements, architecture, UML, plan, testing strategy
```

There is no source code here because none was written: the report is a design and planning document, and the README says what it proposed rather than describing code that does not exist.

## How to use it

Read the report as a design document. The test table in section 5.2 is the checklist an implementation would be measured against, and the future-work list names what a real build would need: real delivery APIs, code expiry with re-send, database encryption and a responsive interface.

## Result

The project delivered the design and the report: requirements, three UML views, an MVC structure, a planned stack and a test plan. No implementation was completed, which the report states plainly.

## Status

Coursework from CSE262 Software Engineering, a team project of 3 members.
