# Contributing to FUTMINNA Campus Transit OSS

Thank you for your interest in contributing to the FUTMINNA Campus Transit project. This project is an open-source campus shuttle tracking API and mobile client intended to help students and other authorised campus users find shuttle information more easily.

Everyone is welcome to contribute, whether by reporting bugs, improving documentation, suggesting features, testing the application, or writing code.

## 1. Before You Contribute

- Read this guide and the project's `CODE_OF_CONDUCT.md`.
- Check existing issues and pull requests to avoid duplicating work.
- For a major change, open an issue first and discuss the proposed solution with the maintainers.
- Do not include passwords, API keys, private student information, vehicle-owner information, or other confidential data in issues or commits.

## 2. How to Report an Issue

Use the GitHub issue templates:
- **Bug report** for an error or unexpected behaviour.
- **Feature request** for a proposed improvement.

Include enough information for another person to understand and reproduce the problem. Remove personal or sensitive information from screenshots and logs.

## 3. Branch Naming

Create a separate branch for each task. Use one of these prefixes:

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/shuttle-location-map` |
| `fix/` | Bug fixes | `fix/location-refresh-error` |
| `docs/` | Documentation changes | `docs/update-installation-guide` |
| `test/` | Tests | `test/shuttle-api-tests` |
| `refactor/` | Code restructuring without changing behaviour | `refactor/location-service` |
| `chore/` | Maintenance tasks | `chore/update-dependencies` |

Use short, descriptive, lowercase branch names with hyphens.

## 4. Commit Message Rules

Use the Conventional Commits format:

`<type>(optional scope): <short description>`

Common types include:
- `feat`: add a feature.
- `fix`: correct a bug.
- `docs`: documentation-only change.
- `test`: add or update tests.
- `refactor`: improve code structure without changing behaviour.
- `chore`: maintenance work.
- `build`: build-system or dependency changes.
- `ci`: continuous-integration changes.

Examples:

```text
feat: add shuttle location endpoint
fix: handle unavailable GPS coordinates
docs: explain local development setup
test: add tests for route search
```

Write the description in the imperative mood where practical, keep it concise, and do not combine unrelated changes in one commit.

## 5. Pull Request (PR) Guidelines

1. Fork the repository if you do not have direct write access.
2. Create a branch using the naming rules above.
3. Make a focused change and add or update tests where appropriate.
4. Update documentation when the change affects setup, usage, API behaviour, or configuration.
5. Run the relevant tests and checks before submitting.
6. Push your branch and open a pull request against the default branch.
7. Complete the pull-request description, explaining the problem, the solution, and how the change was tested.
8. Link any related issue using wording such as `Closes #12`.
9. Add screenshots for user-interface changes, ensuring they contain no private information.

A pull request should address one main task. Do not submit unrelated changes together.

## 6. Acceptance Requirements

A contribution may be accepted when it:
- Solves the issue or clearly provides the proposed improvement.
- Follows the project's coding style and existing architecture.
- Includes suitable tests for changed functionality where practical.
- Does not introduce known security, privacy, or data-protection problems.
- Does not expose secrets or confidential information.
- Includes necessary documentation updates.
- Passes the project's required automated checks.

## 7. Code Review and Approval

- A maintainer will review each pull request.
- Reviewers may request changes, explanations, tests, or documentation.
- Contributors should respond respectfully and make requested updates.
- At least one maintainer approval is required before merging.
- Required automated checks must pass before merging.
- Maintainers may close contributions that are out of scope, unsafe, inactive for an extended period, or inconsistent with project standards. A reason should be provided where practical.

No contributor should merge their own pull request without the required review and approval.

## 8. Security and Privacy

The project may handle location and transport information. Contributions must follow privacy and security principles:
- Collect only information necessary for the service.
- Do not publish real-time personal movement data or private user details.
- Never commit credentials, tokens, or production configuration.
- Report suspected security vulnerabilities privately to the maintainers rather than publishing exploit details in a public issue. The maintainers should provide a private reporting contact in the repository when one is established.

## 9. Questions

If you are unsure how to contribute, open a discussion or a general issue and explain what you need help with. Thank you for helping improve campus transportation through open collaboration.
