# Patrick Mahloy
### Senior Frontend Engineer

I'm a frontend engineer, and most of my days are spent in React and Node (TypeScript). I don't stop at the browser, though. I like to write the API a feature needs, optimize data fetching, and get it all deployed when a project needs it. I like owning a feature end to end; from the interface's design all the way to the database.

What I care about most is the stuff people don't notice when it's working: state that stays predictable, interfaces that fail gracefully or at least behave when the network doesn't, and tests that catch regressions before the SME of 10+ years does. The areas of interest I keep coming back to for further education are distributed systems, deployment automation, and developer tooling.

## What I work with

- **Languages:** JavaScript, TypeScript, Python, Rust
- **Frontend:** React, Next.js, Vue
- **Backend:** Node.js, FastAPI, Axum, REST, PostgreSQL
- **Infrastructure:** AWS, Docker, Kubernetes, Terraform, CI/CD
- **Testing:** Vitest, Playwright, pytest, TDD

## Things I've built

### Data Labeler
A cloud-native image annotation platform, built end to end. A React and TypeScript frontend talks to a FastAPI service backed by PostgreSQL, and the whole thing runs on AWS and Kubernetes with Terraform. The interesting problems were concurrency control, distributing work across workers, and keeping database state consistent.

### Live Doc
A real-time collaborative document editor built with Next.js, WebSockets, and Yjs for CRDT-based syncing. The hard parts were resolving conflicts when people edit the same text and making sure edits survive while offline. I used property-based tests to check the merge behavior.

### Bloodhound
A networking platform for touring musicians and people in the music industry, written in TypeScript with React and Node.js. It's the most product-focused of the projects here.

### Smolfeed
An app that pulls social feeds into one place and helps you manage screen time. It's built with TypeScript and Next.js around a set of third-party integrations. One feed to help you break the habit of scrolling.

## Writing

I write now and then about my project work, engineering habits, and what it's actually like to adopt a new tool.

[Engineering Blog](https://www.patrickmahloy.dev/blog) · [Portfolio](https://www.patrickmahloy.dev)
