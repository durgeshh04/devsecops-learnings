# Chapter One: Branching Strategy

## DevOps Environments

### The five critical environments used in a professional DevOps lifecycle

- Dev (Development): The lowest environment where newly developed features are first deployed and tested for basic functionality.

- QA (Quality Assurance): Dedicated to bug finding and executing testing scenarios (e.g., using Selenium, Cypress).

- PPD (Pre-Production): Configured identically to the production environment to test how the application behaves before going live.

- Prod (Production): The live environment accessible to the actual audience or general public. It must be bug-free.

- DR (Disaster Recovery): A backup environment with the same configuration as Prod. It is used to redirect traffic if the production environment crashes.

### Branching Strategies

---
There are two main branching strategies:

- General/Standard Strategy: Each environment has a dedicated branch (Dev, QA, PPD, Main/Prod, DR). Features are developed in feature branches, merged to Dev, then promoted sequentially through the stages after testing.

- Optimized Strategy (Used in Practice): To reduce costs and management complexity, some companies use fewer clusters (e.g., one cluster for Dev/QA/PPD and another for Prod). It uses Release Candidates (RC1, RC2, etc.) to iterate and fix bugs before merging to the main branch.

### GitHub Organization & RBAC

---
How to manage access using Role-Based Access Control (RBAC):

- Teams/Groups: Creating specific teams like Developers, Reviewers, and DevOps.

- Roles: Set role of member in the teams.

- Write: For developers to push code and create branches.

- Triage: For reviewers to manage and approve pull requests without full admin access.

- Admin: Full control over repository settings.

- Read: For auditors or viewers.

- Organization Setup: Creating a GitHub Organization, setting "Base Permissions" (e.g., read-only by default), and inviting members.

- Branch Protection Rules
Essential for protecting critical branches like main or release:

- Restrict Deletions: Prevents accidental deletion of major branches.

- Require Pull Requests: Ensures no direct pushes to main. All changes must go through a PR and require at least one approval.

- Lock Branch: Used for archiving projects where no further contributions are allowed.

- Conversation Resolution: Requires all comments in a PR to be resolved before merging.

- Practical Hands-on Steps
Organization Creation: Step-by-step guide to setting up a free GitHub organization.

- Repository Management: Creating a private repository and assigning team permissions.

- Code Migration: Cloning a repository using a Personal Access Token (PAT) and pushing local source code to the new organization repo.
