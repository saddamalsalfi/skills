# AI Engineering Skills & Rules Workspace 🧠⚙️

[![Skills](https://img.shields.io/badge/Skills-7-00897B?style=for-the-badge)](#-skills-catalog)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![AI Agents](https://img.shields.io/badge/AI-Agents-8A2BE2?style=for-the-badge)](#-overview)
[![Maintainer](https://img.shields.io/badge/Maintainer-Saddam%20Al--Slfi-181717?style=for-the-badge&logo=github)](https://github.com/saddamalsalfi)

## 📖 Overview

A centralized catalog of AI coding agent skills, Cursor rules,
engineering guidelines, and development workflows authored by
**Saddam Al-Slfi**.

This workspace brings together reusable engineering knowledge for
AI-assisted software development, covering secure software design,
framework configuration, multilingual applications, plugin development,
and theme customization.

The catalog includes skills for Laravel, WordPress, Moodle,
Open Journal Systems (OJS), and the Public Knowledge Project (PKP)
ecosystem.

---

## 📑 Table of Contents

- [Skills Catalog](#-skills-catalog)
- [Workspace Structure](#-workspace-structure)
- [Software Security](#-software-security)
- [Laravel Development](#-laravel-development)
- [WordPress Development](#-wordpress-development)
- [Moodle Development](#-moodle-development)
- [OJS and PKP Development](#-ojs-and-pkp-development)
- [Getting Started](#-getting-started)
- [Academic References](#-academic-references)
- [Contributing](#-contributing)
- [License and Ownership](#-license-and-ownership)

---

## 📦 Skills Catalog

| # | Skill | Category | Repository |
|:---:|---|---|---|
| 01 | Secure Software by Design | Application Security | [View Repository](https://github.com/saddamalsalfi/secure-software-by-design) |
| 02 | Laravel 13 Local Development Setup | Environment Setup | [View Repository](https://github.com/saddamalsalfi/laravel-skills-localsetup) |
| 03 | Laravel Multilingual Implementation | Internationalization | [View Repository](https://github.com/saddamalsalfi/laravel-skills-multilingual) |
| 04 | Laravel Packages and Themes | Framework Extensions | [View Repository](https://github.com/saddamalsalfi/laravel-packages-and-themes) |
| 05 | WordPress Plugins and Themes | CMS Development | [View Repository](https://github.com/saddamalsalfi/wordpress-plugins-and-themes) |
| 06 | Moodle Plugins and Themes | LMS Development | [View Repository](https://github.com/saddamalsalfi/moodle-plugins-and-themes) |
| 07 | OJS/PKP Plugins and Themes | Scholarly Publishing | [View Repository](https://github.com/saddamalsalfi/ojs-pkp-plugins-and-themes) |

---

## 📂 Workspace Structure

The following tree represents the logical organization of the
skills catalog. External repositories are maintained independently.

```text
AI Engineering Skills
│
├── Security
│   └── secure-software-by-design
│
├── Laravel
│   ├── laravel-skills-localsetup
│   ├── laravel-skills-multilingual
│   └── laravel-packages-and-themes
│
├── WordPress
│   └── wordpress-plugins-and-themes
│
├── Moodle
│   └── moodle-plugins-and-themes
│
└── OJS / PKP
    └── ojs-pkp-plugins-and-themes
```

---

## 🛡️ Software Security

### 01. Secure Software by Design

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/saddamalsalfi/secure-software-by-design)
[![Category](https://img.shields.io/badge/Category-Application%20Security-critical)](https://github.com/saddamalsalfi/secure-software-by-design)

A security-focused engineering skill for integrating security
considerations throughout the software development lifecycle.

**Focus areas**

- Secure software architecture and design.
- Secure coding practices.
- Authentication and authorization.
- Input validation and data protection.
- Dependency and configuration security.
- Security reviews and remediation guidance.

**Repository**

- [secure-software-by-design](https://github.com/saddamalsalfi/secure-software-by-design)

---

## 🔴 Laravel Development

### 02. Laravel 13 Local Development Setup

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22781072.svg)](https://doi.org/10.5281/zenodo.22781072)
[![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?logo=laravel&logoColor=white)](./laravel-skills-localsetup)

A deterministic, end-to-end local development environment setup
for Laravel 13.x applications.

**Features**

- Host and WSL2 pre-flight detection.
- Livewire Single-File Components (SFC).
- Team support.
- Two-factor authentication (2FA).
- Passkeys and email verification.
- AI coding guidelines.
- Deterministic environment health checks.

**Resources**

- [Project Directory](./laravel-skills-localsetup)
- [Cursor Rule](./laravel-skills-localsetup/rules/laravel-skills-localsetup.mdc)
- [Agent Skill](./laravel-skills-localsetup/skills/laravel-skills-localsetup/SKILL.md)
- [Zenodo Record](https://doi.org/10.5281/zenodo.22781072)

---

### 03. Laravel Multilingual Implementation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22781033.svg)](https://doi.org/10.5281/zenodo.22781033)
[![Laravel](https://img.shields.io/badge/Laravel-Localization-FF2D20?logo=laravel&logoColor=white)](./laravel-skills-multilingual)

A comprehensive approach to internationalization (i18n) and
localization (L10n) in Laravel applications.

**Features**

- Multilingual application architecture.
- Public website locale routing.
- SEO-friendly canonical redirects.
- Filament administration panel isolation.
- JSON-backed Eloquent translations.
- Queue worker locale reset safety.
- Integration with `mcamara/laravel-localization`.
- Integration with `spatie/laravel-translatable`.

**Resources**

- [Project Directory](./laravel-skills-multilingual)
- [Cursor Rule](./laravel-skills-multilingual/rules/laravel-multilingual.mdc)
- [Agent Skill](./laravel-skills-multilingual/skills/laravel-multilingual/SKILL.md)
- [Zenodo Record](https://doi.org/10.5281/zenodo.22781033)

---

### 04. Laravel Packages and Themes

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/saddamalsalfi/laravel-packages-and-themes)
[![Laravel](https://img.shields.io/badge/Laravel-Packages%20%26%20Themes-FF2D20?logo=laravel&logoColor=white)](https://github.com/saddamalsalfi/laravel-packages-and-themes)

Development guidance for creating reusable Laravel packages,
modular extensions, and customizable themes.

**Focus areas**

- Laravel package architecture.
- Composer package organization.
- Service providers and dependency injection.
- Configuration and resource publishing.
- Blade components and theme customization.
- Package testing and maintainability.

**Repository**

- [laravel-packages-and-themes](https://github.com/saddamalsalfi/laravel-packages-and-themes)

---

## 🔵 WordPress Development

### 05. WordPress Plugins and Themes

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/saddamalsalfi/wordpress-plugins-and-themes)
[![WordPress](https://img.shields.io/badge/WordPress-Plugins%20%26%20Themes-21759B?logo=wordpress&logoColor=white)](https://github.com/saddamalsalfi/wordpress-plugins-and-themes)

Engineering guidance for developing and maintaining WordPress
plugins, themes, and platform extensions.

**Focus areas**

- Plugin architecture and lifecycle management.
- WordPress hooks, actions, and filters.
- Theme development and customization.
- REST API integration.
- Internationalization and localization.
- WordPress coding standards.
- Security and compatibility considerations.

**Repository**

- [wordpress-plugins-and-themes](https://github.com/saddamalsalfi/wordpress-plugins-and-themes)

---

## 🎓 Moodle Development

### 06. Moodle Plugins and Themes

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/saddamalsalfi/moodle-plugins-and-themes)
[![Moodle](https://img.shields.io/badge/Moodle-Plugins%20%26%20Themes-F98012?logo=moodle&logoColor=white)](https://github.com/saddamalsalfi/moodle-plugins-and-themes)

Development guidance for extending Moodle Learning Management
System (LMS) functionality through plugins and themes.

**Focus areas**

- Moodle plugin architecture and conventions.
- Plugin installation and upgrade workflows.
- Moodle core APIs.
- Roles, capabilities, and access control.
- Database access and data management.
- Scheduled and ad hoc tasks.
- Backup and restore integration.
- Theme development and customization.
- Performance and compatibility considerations.

**Repository**

- [moodle-plugins-and-themes](https://github.com/saddamalsalfi/moodle-plugins-and-themes)

---

## 📚 OJS and PKP Development

### 07. OJS/PKP Plugins and Themes

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/saddamalsalfi/ojs-pkp-plugins-and-themes)
[![OJS](https://img.shields.io/badge/OJS-PKP-006D77)](https://github.com/saddamalsalfi/ojs-pkp-plugins-and-themes)

Engineering guidance for extending Open Journal Systems (OJS)
and applications within the Public Knowledge Project (PKP)
ecosystem.

**Focus areas**

- OJS and PKP plugin architecture.
- Scholarly publishing workflows.
- Plugin hooks and platform extensions.
- Journal theme development.
- Metadata handling and interoperability.
- Multilingual publishing support.
- Upgrade and compatibility considerations.

**Repository**

- [ojs-pkp-plugins-and-themes](https://github.com/saddamalsalfi/ojs-pkp-plugins-and-themes)

---

## 🚀 Getting Started

### Clone the central workspace
#### Laravel 13 Local Development Setup

```bash
git clone https://github.com/saddamalsalfi/laravel-skills-localsetup.git
```

#### Laravel Multilingual Implementation

```bash
git clone https://github.com/saddamalsalfi/laravel-skills-multilingual.git
```

```bash
git clone https://github.com/saddamalsalfi/skills.git
cd skills
```

### Clone individual repositories

#### Secure Software by Design

```bash
git clone https://github.com/saddamalsalfi/secure-software-by-design.git
```

#### Laravel Packages and Themes

```bash
git clone https://github.com/saddamalsalfi/laravel-packages-and-themes.git
```

#### WordPress Plugins and Themes

```bash
git clone https://github.com/saddamalsalfi/wordpress-plugins-and-themes.git
```

#### Moodle Plugins and Themes

```bash
git clone https://github.com/saddamalsalfi/moodle-plugins-and-themes.git
```

#### OJS/PKP Plugins and Themes

```bash
git clone https://github.com/saddamalsalfi/ojs-pkp-plugins-and-themes.git
```

### Using a skill

1. Select the skill relevant to your development task.
2. Review its repository documentation and prerequisites.
3. Locate the applicable `SKILL.md` or rule files.
4. Follow the installation instructions for your AI coding agent.
5. Review generated changes and run the appropriate tests.

Installation requirements may vary between repositories and agents.

---

## 🔬 Academic References

The following projects have persistent Digital Object Identifiers
(DOIs) archived through Zenodo.

| Project | DOI |
|---|---|
| Laravel 13 Local Development Setup | [10.5281/zenodo.22781072](https://doi.org/10.5281/zenodo.22781072) |
| Laravel Multilingual Implementation | [10.5281/zenodo.22781033](https://doi.org/10.5281/zenodo.22781033) |

When referencing these projects in academic publications,
please use the citation metadata available in the corresponding
Zenodo records.

---

## 🤝 Contributing

Before submitting a contribution, please review our
[Contribution Guidelines](CONTRIBUTING.md).

The guide covers:

- AI agent skill development standards.
- Recommended repository structures.
- Documentation requirements.
- Testing and validation procedures.
- Secure software development practices.
- Commit conventions and collaborative authorship.
- Pull request submission requirements.
- Academic and research contributions.

Contributions that improve documentation, engineering practices,
compatibility, and maintainability are welcome.

1. Fork the relevant repository.
2. Create a dedicated feature branch.
3. Implement and document your changes.
4. Validate the changes against the applicable requirements.
5. Submit a pull request with a clear description.

For project-specific issues and feature requests, please use the
issue tracker of the corresponding repository.

---

## 👨‍💻 Author and Maintainer

**Saddam Al-Slfi**

Software Engineering · AI-Assisted Development · Application Security  
Learning Management Systems · Scholarly Publishing Systems

[![GitHub](https://img.shields.io/badge/GitHub-saddamalsalfi-181717?style=for-the-badge&logo=github)](https://github.com/saddamalsalfi)

---

## 📄 License and Ownership

This workspace is licensed under the [MIT License](LICENSE),
including its Special Grant for Artificial Intelligence (AI)
Agents and Automated Systems.

Individual repositories are governed by their respective
license files.

Copyright © 2026 Saddam Al-Slfi.
