# Repository Standards

This document defines the recommended standards, configurations, and maintenance practices for repositories maintained by Ladiclock.

These standards aim to ensure consistency, maintainability, security, and quality across our projects while allowing flexibility for different technologies, project types, and development workflows.

## 1. Repository Identity

Every repository should have a clear identity and provide essential information about its purpose.

- [ ] Repository description is configured.
    - Repository → About → Edit repository details → Description
- [ ] Repository website URL is configured, if applicable.
    - Repository → About → Edit repository details → Website
- [ ] Relevant repository topics are added.
    - Repository → About → Edit repository details → Topics
- [ ] Default branch is configured, preferably `main`.
    - Repository → Settings → General → Default branch
- [ ] Social preview image is configured, if applicable.
    - Repository → Settings → General → Social preview
- [ ] A `README.md` file is present in the repository root.
- [ ] A `LICENSE` file is present in the repository root.
    - Each project must specify its own license. Licensing does not need to be identical across the organization.

## 2. Community and Collaboration

Repositories should provide appropriate ways for users and contributors to interact with maintainers.

- [ ] Issues are enabled.
    - Repository → Settings → General → Features → Issues
- [ ] Discussions are enabled, where appropriate.
    - Repository → Settings → General → Features → Discussions
- [ ] Wiki is enabled, where appropriate.
    - Repository → Settings → General → Features → Wikis
- [ ] Sponsorship information is configured, where applicable.
    - Add `.github/FUNDING.yml`.
    - Organization-wide defaults may be provided through the `.github` repository.
- [ ] Appropriate issue templates are provided, where useful.
    - Add templates under `.github/ISSUE_TEMPLATE/`
- [ ] Pull request templates are configured, where appropriate.
    - Add `.github/PULL_REQUEST_TEMPLATE.md`

## 3. Security

Repositories should follow security best practices to protect users, contributors, and project infrastructure.

- [ ] Private vulnerability reporting is enabled, where available.
    - Repository → Settings → Security → Advanced Security → Private vulnerability reporting
- [ ] A private vulnerability reporting form is configured, where applicable.
    - Add `.github/VULNERABILITY_REPORT.yml`.
    - Organization-wide defaults may be provided through the `.github` repository.
- [ ] Dependabot alerts are enabled, where available.
    - Repository → Settings → Security → Advanced Security → Dependabot alerts
- [ ] Dependabot security updates are enabled, where available.
    - Repository → Settings → Security → Advanced Security → Dependabot security updates
- [ ] Dependabot version updates are configured, if applicable.
    - Add `.github/dependabot.yml`
- [ ] Secret scanning is enabled, where available.
    - Repository → Settings → Security → Advanced Security → Secret scanning
- [ ] Push protection is enabled, where available.
    - Repository → Settings → Security → Advanced Security → Push protection
- [ ] Code scanning is configured, where applicable.
    - Repository → Security → Code scanning → Set up
- [ ] Dependency review is configured, where applicable.
    - Add a Dependency Review GitHub Actions workflow
- [ ] Sensitive information, including passwords, API keys, and access tokens, is never committed to the repository.
- [ ] Dependencies are reviewed and maintained appropriately.

## 4. Branches and Pull Requests

Repositories should use appropriate branch management and review practices to maintain code quality and protect important branches.

- [ ] Default branch is protected through an appropriate repository ruleset.
    - Repository → Settings → Rules → Rulesets
- [ ] Pull requests are required before merging into protected branches, where appropriate.
- [ ] Required status checks are configured when CI workflows are available.
- [ ] Conversation resolution is required before merging, where appropriate.
- [ ] Force pushes to protected branches are restricted.
- [ ] Deletion of protected branches is restricted.
- [ ] Appropriate merge methods are enabled.
    - Repository → Settings → General → Pull Requests → Allow merge methods
- [ ] Automatic deletion of head branches after merging is enabled, where appropriate.
    - Repository → Settings → General → Pull Requests → Automatically delete head branches

Branch protection requirements should reflect the project's size, activity, and development workflow.

## 5. Documentation

Every repository should provide sufficient documentation for users and contributors to understand and work with the project.

- [ ] `README.md` provides a clear project overview.
- [ ] Installation instructions are documented, where applicable.
    - Include them in `README.md` or a dedicated `INSTALLATION.md`.
- [ ] Usage instructions and examples are provided, where applicable.
    - Include them in `README.md` or a `docs/` directory.
- [ ] Development instructions are documented.
    - Include them in `CONTRIBUTING.md` or `README.md`.
- [ ] Testing instructions are documented, where applicable.
- [ ] `CHANGELOG.md` is maintained, where appropriate.
- [ ] `ARCHITECTURE.md` or equivalent architecture documentation is provided, where useful.
- [ ] `CITATION.cff` is provided, where applicable.
- [ ] `CODEOWNERS` is configured, where appropriate.
    - Add the file under `.github/` or in the repository root.
- [ ] `GOVERNANCE.md` is provided, where appropriate.

Documentation should remain accurate and updated as the project evolves.

## 6. Code Quality and Development Practices

Repositories should maintain reasonable code quality and follow established development practices appropriate to their technologies.

- [ ] Existing coding conventions are documented or clearly established.
- [ ] Appropriate formatting and linting tools are configured, where applicable.
- [ ] Automated tests are provided, where applicable.
- [ ] Tests are run before changes are merged, where appropriate.
- [ ] Continuous Integration (CI) workflows are configured, where applicable.
    - Add workflows under `.github/workflows/`.
- [ ] Unnecessary dependencies and unused code are avoided.
- [ ] Dependencies are kept reasonably up to date.
- [ ] Error handling and input validation are implemented where necessary.
- [ ] Accessibility and usability are considered for user-facing applications, where applicable.

Projects should prioritize readable, maintainable, and reliable code over unnecessary complexity.

## 7. Releases and Distribution

Repositories that distribute software, packages, or other versioned deliverables should follow a consistent release process.

- [ ] Release process is documented, where applicable.
    - Include instructions in `CONTRIBUTING.md` or a dedicated `RELEASING.md`.
- [ ] Git tags follow a consistent naming convention.
    - Semantic versioning is recommended where appropriate, such as `v1.0.0`.
- [ ] GitHub Releases are used, where applicable.
    - Repository → Releases → Create a new release
- [ ] Release notes are provided for published releases.
- [ ] Package registry is configured, where applicable.
    - Repository → Settings → Packages
- [ ] Documentation is published, where applicable.
    - Repository → Settings → Pages

Release practices should reflect the project's distribution model and versioning requirements.

## 8. Organization-Wide Standards

All repositories maintained under the Ladiclock organization should follow shared organization-level standards whenever applicable.

The organization-wide community health files and contribution guidelines are maintained in the [`.github` repository](https://github.com/ladiclock/.github).

These shared resources include:

- `CONTRIBUTING.md` — General contribution guidelines.
- `CODE_OF_CONDUCT.md` — Community behavior and expectations.
- `SECURITY.md` — Security vulnerability reporting policy.
- `VULNERABILITY_REPORT.yml` — Private vulnerability reporting form.
- `SUPPORT.md` — Support and assistance information.
- `FUNDING.yml` — Sponsorship and funding configuration.
- `PULL_REQUEST_TEMPLATE.md` — Pull request submission guidelines.

GitHub may automatically use these files as defaults for repositories that do not provide their own versions.

Individual repositories may provide their own versions or additional documentation when project-specific requirements justify it.

However, the following requirements apply to every repository:

- A `README.md` file must be present in the repository root.
- A `LICENSE` file must be present in the repository root.
- The repository must specify its applicable licensing terms.
- Contributors must be able to identify the appropriate contribution and support instructions.

## 9. Maintenance and Compliance

Repository owners and maintainers are responsible for keeping their repositories reasonably aligned with these standards.

- Review repository configurations periodically.
- Keep documentation accurate and up to date.
- Address relevant security alerts and dependency vulnerabilities.
- Remove obsolete files, workflows, and configurations.
- Review repository permissions and access when necessary.
- Update standards-related configurations as GitHub and project requirements evolve.

Items that are not applicable to a particular project should be marked as such rather than treated as incomplete.

Ladiclock may use automated checks, GitHub Actions, and other tools to monitor repository configurations and identify missing or outdated requirements.

Exceptions to these standards are acceptable when justified by the project's purpose, technical requirements, or development workflow.

---

**Last reviewed:** 2026-11-26

**Standards version:** 1.1.0
