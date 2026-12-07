# Software Risk Tracker

A web application for **tracking and managing software project risks**. It is written in modern C++ (C++20) on top of the [Wt](https://www.webtoolkit.eu/wt) web framework and stores its data in SQLite. It was built as a team project with a formal process: pull-request templates, two-reviewer code review, enforced code style, and unit, UI and system verification tests.

## Features

- **Authentication and role-based access.** Users log in, admins create accounts, and permissions depend on each user's role.
- **Project management.** Users create projects and move between them.
- **Risk register.** Users add, edit and review risk items, each with a likelihood and an impact.
- **Risk matrix view.** Risks are plotted on a likelihood × impact grid, with configurable scale labels.
- **CSV export.** A project's risk register can be exported to a CSV file.
- **Audit log.** Changes are recorded so the history of every risk can be traced.

## Architecture

The code follows a **Model–View** split:

| Layer | Location | Responsibilities |
|---|---|---|
| Models | `src/model/` | Users, roles, access control, projects, risk items, scale labels, audit log, database and session management (Wt::Dbo + SQLite) |
| Views | `src/view/` | Login, user creation, navigation, project navigation, risk list, add and edit forms, risk matrix, export, confirmation dialogs |
| App | `src/riskTrackerApp.*` | Application entry point and routing |

## Tech stack

C++20 · Wt (Witty) · Wt::Dbo ORM · SQLite · BSD make · clang-format

## Build and run

Wt is included as a git submodule under `src/libs/witty`. Build and install it first, then:

```bash
git clone --recurse-submodules https://github.com/MeghanathReddy13/Software_Risk-Tracker.git
cd Software_Risk-Tracker/src
make          # builds ./app (the Makefile uses BSD make syntax; on Linux use `bmake`)
make start    # serves on http://localhost:8086
make stop
```

## Testing

The `tests/` directory has unit tests for each model (database, users, roles, projects, risk items, audit log, auth, scale labels), UI tests for login and navigation, and documented system-verification and qualification test plans.

## Repository Structure

### Folders

* src       - Source code and Makefile(s)
* src/model - model code
* src/view  - view code
* src/libs  - Software dependencies (libraries)
* tests     - Test code
* sdl       - Software development library
* .gitea    - Issue and Pull Request Templates

### Files

* .gitattributes - Configuration of file type settings
* .gitignore     - List of files to ignore on commits

Other top-level files are described below.

## Software Peer Review Process

When a pull request (PR) is created the team member creating the PR will complete the pull request template. This template ensures that every PR contains all the information needed to support an effective and efficient software review.

Every PR must be reviewed and approved by at least two other team members. The reviewers must verify the PR's source code meets the project's software quality standards. To streamline the review process, reviewers shall use the included [pull request review template](pull_request_review_template.md) document. 

## Code Style Verification

The included `.clang-format` file is the configuration file for the `clang-format` tool. This tool may be used to enforce a C++ source code style. The file included here is based on the Mozilla coding style for C++. For instructions on how you may automatically check and/or format your source code, see the [code style](code_style.md) document.
