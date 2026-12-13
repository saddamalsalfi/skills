# 🤝 Contributing to AI Engineering Skills

Thank you for your interest in contributing to the AI Engineering
Skills workspace.

This repository serves as a central catalog for reusable AI agent
skills, development rules, software engineering practices, and
framework-specific implementation guidelines.

We welcome contributions from software engineers, researchers,
maintainers, and developers working with AI-assisted development
environments.

---

## 📑 Table of Contents

- [Contribution Areas](#contribution-areas)
- [Getting Started](#getting-started)
- [Development Standards](#development-standards)
- [Skill Structure](#skill-structure)
- [Documentation Guidelines](#documentation-guidelines)
- [Testing and Validation](#testing-and-validation)
- [Security Requirements](#security-requirements)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Academic and Research Contributions](#academic-and-research-contributions)
- [Licensing](#licensing)

---

## Contribution Areas

Contributions are welcome in the following areas.

| Area | Description |
|---|---|
| AI Agent Skills | Reusable instructions and development workflows |
| Secure Software Design | Secure coding and architecture improvements |
| Laravel | Framework development, packages, and localization |
| WordPress | Plugins, themes, and platform extensions |
| Moodle | LMS plugins, themes, and integrations |
| OJS / PKP | Scholarly publishing plugins and themes |
| Documentation | Tutorials, installation guides, and examples |
| Testing | Validation procedures and reproducibility |
| Accessibility | Inclusive interfaces and accessible documentation |
| Research | Empirical evaluations and engineering methodologies |

Project-specific contributions should be submitted to the
corresponding repository listed in the
[Skills Catalog](README.md).

---

## Getting Started

### 1. Fork the repository

Create a personal fork of the repository you intend to modify.

### 2. Clone your fork

```bash
git clone https://github.com/YOUR-USERNAME/skills.git
cd skills
```

### 3. Configure the upstream repository

```bash
git remote add upstream https://github.com/saddamalsalfi/skills.git
```

### 4. Create a dedicated branch

```bash
git switch -c docs/improve-skill-documentation
```

### Recommended branch naming

| Prefix | Purpose |
|---|---|
| `feat/` | New features and skills |
| `fix/` | Bug fixes |
| `docs/` | Documentation improvements |
| `refactor/` | Structural improvements |
| `test/` | Testing and validation |
| `security/` | Security improvements |
| `chore/` | Maintenance tasks |

---

## Development Standards

Contributors should follow these engineering principles.

- Keep changes focused and maintainable.
- Follow the conventions of the target framework.
- Define prerequisites and supported versions.
- Document compatibility limitations.
- Preserve backward compatibility where practical.
- Avoid unnecessary dependencies.
- Provide reproducible implementation instructions.
- Explain significant architectural decisions.
- Avoid unsupported performance or compatibility claims.

### AI Agent Instructions

When developing AI agent skills:

- Define the purpose and scope of the skill.
- Specify when the skill should be activated.
- Identify required inputs and expected outputs.
- Document environmental assumptions.
- Describe error-handling procedures.
- Include verification steps.
- Identify operations requiring explicit user approval.
- Avoid exposing sensitive information.
- Account for incomplete or ambiguous inputs.

---

## Skill Structure

Individual skill repositories may adopt the following
recommended structure.

```text
skill-name/
├── skills/
│   └── skill-name/
│       └── SKILL.md
├── rules/
│   └── skill-name.mdc
├── references/
├── examples/
├── scripts/
├── tests/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

Directories and files should be included according to the
requirements of the target agent and project.

### Suggested SKILL.md structure

```markdown
---
name: example-skill
description: Describe the skill and when it should be used.
---

# Purpose

# Scope

# Prerequisites

# Implementation Workflow

# Validation

# Error Handling

# Limitations
```

---

## Documentation Guidelines

Documentation should be clear, accurate, and independently
reproducible.

Each skill should document the following where applicable:

- Purpose and intended audience.
- Installation requirements.
- Supported platforms and framework versions.
- Configuration instructions.
- Practical usage examples.
- Expected results.
- Known limitations.
- Troubleshooting procedures.
- References to authoritative documentation.

### Documentation quality

- Use consistent Markdown formatting.
- Verify internal and external links.
- Provide complete code examples.
- Use meaningful file and directory names.
- Clearly distinguish required and optional steps.
- Update documentation when behavior changes.

---

## Testing and Validation

Contributors should validate their changes before submitting
a pull request and report the results.

### Validation checklist

- [ ] Skill metadata is valid.
- [ ] Required files are present.
- [ ] Documentation links resolve correctly.
- [ ] Installation instructions are reproducible.
- [ ] Examples produce the documented results.
- [ ] Supported versions have been checked.
- [ ] Error conditions are handled appropriately.
- [ ] Existing functionality remains operational.
- [ ] No sensitive information is exposed.
- [ ] Known limitations are documented.

### AI agent behavior validation

Evaluate skills using representative development scenarios.

| Test | Expected behavior |
|---|---|
| Valid input | Produces the intended result |
| Missing input | Requests the necessary information |
| Invalid configuration | Reports the configuration problem |
| Unsupported version | Identifies compatibility limitations |
| Repeated execution | Avoids unintended duplicate changes |
| Existing project | Preserves unrelated functionality |
| Sensitive operation | Requests appropriate authorization |

### Reproducibility

When reporting test results, include:

- Operating system.
- Framework and runtime versions.
- AI coding agent and model, where applicable.
- Test scenario.
- Expected behavior.
- Observed behavior.
- Relevant logs with sensitive information removed.

Document any checks that could not be completed.

---

## Security Requirements

All contributions should follow secure software development
practices.

- Never commit passwords or private credentials.
- Never expose API keys or authentication tokens.
- Validate untrusted input.
- Apply the principle of least privilege.
- Preserve authentication and authorization controls.
- Use secure configuration defaults.
- Review third-party dependencies.
- Avoid unnecessary collection of personal information.
- Document security-sensitive operations.
- Require appropriate safeguards for destructive actions.

### Reporting security vulnerabilities

Avoid publishing sensitive vulnerability details in public
issues or pull requests.

Use the repository's private vulnerability reporting feature
when available, or contact the maintainer through an appropriate
private channel.

---

## Commit Guidelines

Use descriptive commit messages following the
[Conventional Commits](https://www.conventionalcommits.org/)
specification.

### Format

```text
<type>(<scope>): <description>
```

### Examples

```text
feat(moodle): add plugin development guidelines
fix(laravel): correct localization configuration
docs(skills): improve installation instructions
test(wordpress): add compatibility checks
refactor(ojs): simplify plugin documentation
chore(catalog): update repository references
```

### Collaborative contributions

When multiple contributors jointly develop a change, acknowledge
their contributions using Git commit trailers.

```text
docs: improve development and validation guidelines

Co-authored-by: Contributor Name <contributor@example.com>
```

Use an email address associated with the contributor's GitHub
account and obtain their consent before publishing attribution.

---

## Pull Request Guidelines

Before submitting a pull request:

1. Synchronize your branch with the upstream repository.
2. Review the proposed changes.
3. Complete the applicable validation checks.
4. Update relevant documentation.
5. Provide a clear explanation of the changes.
6. Link related issues where applicable.

### Pull request template

```markdown
## Summary

Describe the purpose of the proposed changes.

## Changes

- Describe the first change.
- Describe additional changes.

## Type of Change

- [ ] New skill
- [ ] Feature
- [ ] Bug fix
- [ ] Documentation
- [ ] Refactoring
- [ ] Testing
- [ ] Security improvement

## Validation

Describe the checks performed and their results.

## Compatibility

List supported versions and known limitations.

## Related Issues

Reference related issues where applicable.
```

---

## Academic and Research Contributions

Contributions related to empirical software engineering,
AI-assisted development, and academic research are welcome.

Research-oriented contributions should include:

- A clearly defined research objective.
- A description of the methodology.
- Experimental conditions and environment.
- Reproducible evaluation procedures.
- Appropriate performance metrics.
- Limitations and potential threats to validity.
- References and persistent identifiers where available.

When citing archived software releases, use the corresponding
DOI and version-specific citation metadata.

---

## Licensing

Contributions are subject to the license of the target repository.

Please review the applicable [LICENSE](LICENSE) before submitting
your changes.

Ensure that you have the necessary rights to contribute all
submitted code, documentation, and supporting materials.

---

## Maintainer

**Saddam Al-Slfi**

- GitHub: [@saddamalsalfi](https://github.com/saddamalsalfi)
- Project: [AI Engineering Skills](https://github.com/saddamalsalfi/skills)

---

Thank you for contributing to the AI Engineering Skills community.
