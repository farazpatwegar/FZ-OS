# DEVELOPER_OS_024

### A Developer-Focused Linux Distribution Built on Ubuntu

**DEVELOPER_OS_024** is a customized Ubuntu-based Linux distribution designed to provide developers with a clean desktop experience and a ready-to-use development environment.

The project aims to reduce the time spent configuring a new Linux installation by bringing together essential programming languages, development tools, editors, API testing applications, terminal customization, and project creation utilities in one operating system.

Built on Ubuntu 24.04.5 LTS, the distribution uses the GNOME desktop environment with a customized WhiteSur-inspired appearance and Nord-themed terminal.

> **Current development target:** ARM64 (AArch64)  
> **Base operating system:** Ubuntu 24.04.5 LTS  
> **Ubuntu release codename:** Noble Numbat  
> **Desktop environment:** GNOME  
> **ISO name:** `developer-os-0.2.iso`  
> **Project version:** 0.2 – Development Build

---

## 1. Project Vision

The primary objective is to create a Linux distribution specifically for software developers, full-stack engineers, mobile application developers, and programmers.

A traditional Linux installation often requires developers to install and configure multiple tools manually, including:

- Programming language runtimes.
- Package managers.
- Development frameworks.
- Code editors.
- Database tools.
- Git and version control utilities.
- API testing applications.
- Terminal configurations.
- Project directory structures.

DEVELOPER_OS_024 brings these development essentials together into a single environment.

### Core objectives

1. Provide a clean and professional developer-oriented desktop.
2. Include commonly used programming languages and development tools.
3. Provide a consistent terminal and development experience.
4. Simplify the creation of new software projects.
5. Reduce repetitive environment configuration.
6. Keep optional heavyweight tools and AI models installable on demand.
7. Maintain Ubuntu compatibility wherever possible.

---

## 2. System Architecture

| Component | Technology |
|---|---|
| Base distribution | Ubuntu 24.04.5 LTS |
| Linux architecture | ARM64 / AArch64 |
| Kernel | Ubuntu Linux kernel |
| Desktop environment | GNOME |
| Display system | Ubuntu-supported display stack |
| Desktop customization | GNOME themes and extensions |
| Terminal | GNOME Terminal |
| Terminal color scheme | Nord |
| Terminal font | JetBrains Mono |
| ISO customization | Cubic |
| ISO generation | xorriso |
| Virtual machine testing | QEMU / UTM |
| Package management | APT and Ubuntu package repositories |
| Application packaging | Ubuntu-supported package formats |

### Ubuntu compatibility

The distribution retains Ubuntu's underlying system identity and release compatibility:

- Distribution ID: `ubuntu`
- Version ID: `24.04`
- Codename: `noble`

The custom DEVELOPER_OS_024 branding is applied without unnecessarily replacing Ubuntu's underlying package-management and system infrastructure.

This allows the system to continue benefiting from Ubuntu repositories, package updates, and compatible software.

---

## 3. Desktop Environment and UI Customization

The desktop experience is based on GNOME, customized to provide a modern, minimal, developer-friendly interface.

### 3.1 GNOME Desktop

GNOME provides the primary graphical environment.

It is responsible for:

- Desktop and window management.
- Application launching.
- System settings.
- Notifications.
- Workspace management.
- File management.
- Desktop integration.

The objective is to maintain a familiar Linux desktop while improving its appearance and usability for development work.

### 3.2 WhiteSur-Inspired Appearance

The desktop uses a WhiteSur-inspired visual direction.

Customization includes:

- GTK-compatible desktop themes.
- Consistent application appearance.
- Modern window styling.
- Desktop visual assets.
- Customized GNOME defaults.

The implementation prioritizes GNOME-compatible themes rather than installing themes designed exclusively for KDE Plasma.

### 3.3 Nord Terminal Theme

The terminal has a customized Nord-inspired profile.

| Setting | Configuration |
|---|---|
| Color scheme | Nord |
| Font | JetBrains Mono |
| Font size | 11 |
| Scrollback | Unlimited |
| Terminal bell | Disabled |
| Cursor | I-beam |

The terminal configuration is designed for readability during long development sessions.

### 3.4 Icons, Cursors and Fonts

The desktop customization includes:

- Papirus-inspired icon styling.
- Customized cursor assets.
- JetBrains Mono typography.
- Consistent visual styling across the desktop.

### 3.5 Desktop Layout

The intended desktop experience includes:

- GNOME application launcher.
- Application dock and panel customization.
- Developer-oriented application shortcuts.
- Consistent desktop menus.
- Customized wallpaper and branding.

---

## 4. Developer Toolchain

DEVELOPER_OS_024 is designed to support multiple development ecosystems from one installation.

### 4.1 Git and GitHub

**Technologies:** Git, GitHub CLI (`gh`)

Git provides distributed version control.

GitHub CLI enables developers to interact with GitHub from the terminal.

Common workflows include:

- Initialize repositories.
- Clone remote repositories.
- Create commits.
- Manage branches.
- Push and pull changes.
- Work with GitHub repositories and pull requests.

Example:

```bash
git init
git add .
git commit -m "Initial commit"
```

### 4.2 JavaScript and Node.js Development

**Technologies:** Node.js, npm, pnpm

Node.js provides a JavaScript runtime for backend development, command-line utilities, and JavaScript-based development tooling.

Included ecosystem:

- Node.js – JavaScript runtime.
- npm – Default Node.js package manager.
- pnpm – Efficient package manager with content-addressable storage.

Useful for:

- Node.js backend development.
- React applications.
- React Native applications.
- Expo projects.
- JavaScript tooling.
- REST API development.

Example:

```bash
node --version
npm --version
pnpm --version
```

### 4.3 Python Development

**Technologies:** Python 3, pip, venv

Python support is intended for scripting, backend development, automation, and AI-related development.

Features:

- Python interpreter.
- pip package management.
- Virtual environment support.
- Isolated project dependencies.

Example:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install requests
```

### 4.4 Java Development

**Technologies:** OpenJDK 21, Maven, Gradle

Java provides support for enterprise applications, backend systems, and Android-related development workflows.

Components:

- Java Development Kit 21.
- Maven build automation.
- Gradle build automation.

Useful for:

- Spring Boot applications.
- Java REST APIs.
- Enterprise backend systems.
- Build automation.

Example:

```bash
java --version
mvn --version
gradle --version
```

### 4.5 PHP Development

**Technologies:** PHP, Composer, Laravel

PHP support provides a development environment for web applications and backend services.

Components:

- PHP runtime.
- Composer dependency manager.
- Laravel development ecosystem.

Useful for:

- PHP applications.
- Laravel APIs.
- Web backend development.
- Database-driven applications.

Example:

```bash
php --version
composer --version
```

### 4.6 C and C++ Development

**Technologies:** GCC, G++, CMake

The C/C++ development environment supports native application development and compilation.

Components:

- GCC compiler.
- G++ compiler.
- CMake build system.

Useful for:

- Native applications.
- System programming.
- CLI applications.
- Performance-oriented software.
- Open-source development.

Example:

```bash
gcc --version
g++ --version
cmake --version
```

### 4.7 Rust Development

**Technology:** Rust

Rust is included in the planned development toolchain for systems programming and performance-focused applications.

Typical use cases:

- CLI tools.
- Systems programming.
- High-performance applications.
- Memory-safe software.

### 4.8 Database Development

**Technologies:** SQLite, PostgreSQL

Database support provides the foundation for local development and backend application development.

**SQLite**

- Lightweight relational database.
- File-based storage.
- Useful for local applications and testing.

**PostgreSQL**

- Relational database server.
- Advanced SQL functionality.
- Suitable for backend and enterprise applications.

---

## 5. Development Applications

### 5.1 Visual Studio Code

**Application:** Visual Studio Code

VS Code is the primary graphical code editor.

It provides:

- Source-code editing.
- Syntax highlighting.
- Extensions.
- Integrated terminal.
- Debugging support.
- Git integration.
- Language-specific development workflows.

The distribution includes VS Code with selected developer extensions.

### 5.2 Bruno API Client

**Application:** Bruno

Bruno is used for API development and testing.

Features include:

- REST API requests.
- HTTP methods.
- Request headers.
- Query parameters.
- Request bodies.
- Authentication testing.
- API response inspection.
- Collection-based API organization.

It provides a local-first alternative to browser-dependent API testing workflows.

### 5.3 Gitg

**Application:** Gitg

Gitg provides a graphical interface for Git repositories.

It helps developers:

- Inspect commit history.
- Browse branches.
- Review repository changes.
- Understand Git history visually.

### 5.4 GNOME System Monitor

**Application:** GNOME System Monitor

Used to inspect system resource utilization.

It helps monitor:

- CPU usage.
- Memory usage.
- Running processes.
- System resource consumption.

### 5.5 Web Browser

The distribution retains browser access for:

- Developer documentation.
- Package downloads.
- GitHub.
- Online development tools.
- Technical research.

---

## 6. Custom Developer Utilities

The project is intended to provide custom command-line utilities that simplify common developer tasks.

### 6.1 Developer Project Generator

**Command:** `dev-project`

**Location:** `/usr/local/bin/dev-project`

This utility provides a common interface for generating new software projects.

Supported project types in the current implementation:

| Project type | Purpose |
|---|---|
| Node.js | JavaScript backend and CLI projects |
| Python | Python applications and scripts |
| PHP | PHP applications |
| Java | Java applications |
| React Native / Expo | Cross-platform mobile applications |

Example:

```bash
dev-project
```

The utility displays available project types and their usage.

Example project creation:

```bash
dev-project node
dev-project python
dev-project php
dev-project java
dev-project react-native
```

The exact project templates depend on the implementation of each generator.

#### Project generator capabilities

The generator is designed to:

- Create project directories.
- Initialize language-specific starter structures.
- Generate a README file.
- Initialize a Git repository.
- Organize new projects under the user's Projects directory.

React Native and Expo project creation requires an internet connection to retrieve the necessary packages and templates.

### 6.2 Default Projects Directory

New users receive a standard Projects directory through the system skeleton configuration.

```text
~/Projects/
```

This provides a consistent location for organizing development work.

### 6.3 Developer Welcome Guide

A developer welcome guide is provided through the default user environment.

It introduces:

- The DEVELOPER_OS_024 environment.
- Desktop customization.
- Programming languages.
- Developer applications.
- Terminal tools.
- Project organization.

---

## 7. AI Development Assistant — Future Module

An integrated AI coding assistant is part of the long-term project roadmap.

The intended design is to support both local and cloud-based AI providers.

Planned capabilities:

- Code explanation.
- Code generation.
- Debugging assistance.
- Error analysis.
- Documentation generation.
- Project-level assistance.
- Development workflow support.

The architecture is intended to support configurable AI providers rather than depend on a single service.

**Status:** Planned. Not represented as a completed, working application in the current ISO.

Heavy local AI models will remain optional because they require substantial storage and memory.

---

## 8. Planned Developer Dashboard

A centralized developer dashboard is planned to provide quick access to common development activities.

Potential modules:

- Installed developer tools.
- Programming language versions.
- Project shortcuts.
- Git repository shortcuts.
- Environment setup.
- Development utilities.
- AI assistant integration.

**Status:** Future development.

---

## 9. Planned Dependency and Environment Manager

The long-term goal is to simplify installation and configuration of development dependencies.

Planned features:

- Install development toolchains.
- Set up language-specific environments.
- Configure common frameworks.
- Install additional packages.
- Check missing dependencies.
- Simplify environment preparation.

This is intended to complement APT and the existing language-specific package managers, not replace them.

**Status:** Future development.

---

## 10. Project Directory Structure

The expected developer workspace is:

```text
/home/<username>/
│
├── Projects/
│   ├── node-project/
│   ├── python-project/
│   ├── php-project/
│   ├── java-project/
│   └── react-native-project/
│
├── Downloads/
├── Documents/
├── Pictures/
└── Videos/
```

### Cubic ISO project structure

The current ISO customization project uses Cubic.

```text
DEVOS/
│
├── backup-live/
├── backup-root/
│
├── source-disk/
│
├── custom-root/
│   ├── etc/
│   ├── usr/
│   ├── opt/
│   └── boot/
│
├── custom-live/
├── custom-disk/
│
├── partition-1.img
├── partition-2.img
│
├── cubic.conf
│
└── developer-os-0.2.iso
```

**Important directories:**

- `source-disk/` – Extracted source Ubuntu ISO contents.
- `custom-root/` – Customized Linux root filesystem.
- `custom-live/` – Live environment customization.
- `custom-disk/` – Generated customized ISO filesystem.
- `backup-root/` and `backup-live/` – Project backup directories.
- `partition-1.img` and `partition-2.img` – Boot-related partition image files.
- `developer-os-0.2.iso` – Generated distribution image.

---

## 11. Building the Distribution

### Requirements

The current build process uses:

- Ubuntu 24.04-compatible build environment.
- ARM64 Ubuntu Desktop source ISO.
- Cubic ISO Creator.
- Sufficient disk space.
- Internet connection for package installation.
- QEMU for virtual-machine testing.

### Source ISO

The current distribution is based on:

**Ubuntu 24.04.5 LTS Desktop ARM64**

The ARM64 image must be used for the current ARM64 build.

An AMD64 build should be created separately using an AMD64 Ubuntu source ISO.

### Build workflow

1. Install Cubic in the Ubuntu build environment.
2. Create a new Cubic project.
3. Select the Ubuntu ARM64 source ISO.
4. Extract the source filesystem.
5. Customize the Linux root filesystem.
6. Install development tools and applications.
7. Configure the GNOME desktop.
8. Add custom utilities and branding.
9. Configure the live environment.
10. Generate the customized ISO.
11. Validate the resulting ISO.
12. Test booting in a virtual machine.

### ISO generation

The generated image is:

```text
developer-os-0.2.iso
```

The ISO volume label is:

```text
DEVELOPER_OS_024
```

The image is approximately 6.5 GB in the current development build.

---

## 12. Testing and Virtualization

### QEMU

QEMU is used to test ARM64 boot functionality.

The test environment uses:

- `qemu-system-aarch64`
- AAVMF UEFI firmware.
- ARM virtual machine hardware.
- Virtio graphics.
- Ubuntu ARM64 ISO media.

### UTM

UTM is the planned macOS testing environment.

The ARM64 ISO can be transferred to an Apple Silicon Mac and tested in an ARM64 UTM virtual machine.

### Current validation status

| Test | Status |
|---|---|
| ISO file generated | Completed |
| ISO filesystem readable | Completed |
| ISO volume label verified | Completed |
| EFI boot metadata detected | Completed |
| QEMU ARM64 environment installed | Completed |
| UEFI boot menu displayed in QEMU | Completed |
| Live desktop loading | Pending confirmation |
| Application functionality testing | Pending |
| UTM testing on macOS | Pending |
| Fresh installation testing | Pending |

The appearance of the boot menu confirms that the ISO starts its boot process. It does not yet prove that every desktop component or installed application works correctly.

---

## 13. Platform Compatibility

### Current target: ARM64

The current release targets ARM64 systems.

Examples:

- Apple Silicon virtualization environments.
- ARM64 development machines.
- ARM64-compatible virtual machines.

### Future target: AMD64

A separate AMD64 release is planned for conventional x86-64 computers.

It will require a separate build and validation process.

### iOS Development Limitation

The distribution can support cross-platform mobile development using React Native and Expo.

However, native iOS compilation, signing, and App Store distribution require macOS and Apple's Xcode toolchain.

DEVELOPER_OS_024 does not replace those Apple-specific requirements.

---

## 14. Security and Package Management

The distribution retains Ubuntu's underlying package management infrastructure.

Developers can use:

```bash
sudo apt update
sudo apt upgrade
```

Language-specific package managers remain available for their respective ecosystems:

```bash
npm
pnpm
pip
composer
maven
gradle
```

Development dependencies should be installed through trusted package repositories and official project sources.

The custom distribution should preserve Ubuntu security updates and avoid unnecessary modifications to core operating-system identity and package infrastructure.

---

## 15. Development Roadmap

### Phase 1 — Ubuntu Foundation

- [x] Ubuntu 24.04.5 LTS ARM64 base.
- [x] Cubic project setup.
- [x] ARM64 filesystem customization.
- [x] Initial custom ISO generation.

### Phase 2 — Developer Toolchain

- [x] Developer toolchain preparation.
- [x] VS Code integration.
- [x] Bruno API client.
- [x] Git and developer utilities.
- [x] Default developer workspace.

### Phase 3 — Desktop Customization

- [x] GNOME desktop customization.
- [x] WhiteSur-inspired visual direction.
- [x] Nord terminal profile.
- [x] JetBrains Mono terminal font.
- [x] Desktop visual assets.

### Phase 4 — Developer Utilities

- [x] Initial `dev-project` utility.
- [x] Node.js project generation support.
- [x] Python project generation support.
- [x] PHP project generation support.
- [x] Java project generation support.
- [x] React Native / Expo project generation support.
- [x] Default Projects directory.
- [x] Developer welcome guide.

### Phase 5 — ISO Validation

- [x] Generate ARM64 ISO.
- [x] Inspect ISO filesystem.
- [x] Verify EFI boot metadata.
- [x] Install QEMU ARM64 testing tools.
- [x] Reach QEMU UEFI boot menu.
- [ ] Confirm live desktop starts.
- [ ] Test bundled applications.
- [ ] Test on macOS using UTM.
- [ ] Investigate Cubic's final 99.9% generation error.

### Phase 6 — Advanced Developer Experience

- [ ] Integrated AI coding assistant.
- [ ] Local and cloud AI provider configuration.
- [ ] Developer dashboard.
- [ ] Dependency and environment manager.
- [ ] Improved first-login experience.
- [ ] One-click development environment setup.
- [ ] Additional project templates.

### Phase 7 — Release Engineering

- [ ] Complete ARM64 validation.
- [ ] ISO size optimization.
- [ ] Fresh installation testing.
- [ ] Release documentation.
- [ ] Versioned release process.
- [ ] Separate AMD64 distribution build.

---

## 16. Known Limitations

1. The current release is ARM64-specific.
2. AMD64 requires a separate build.
3. The live desktop and application functionality still require validation.
4. React Native and Expo project generation requires internet access.
5. Local AI models are not included in the current ISO.
6. Native iOS builds require macOS and Xcode.
7. The AI assistant, developer dashboard, and advanced dependency manager are roadmap features.
8. A successful UEFI boot-menu display does not guarantee a successful installation or complete live desktop.

---

## 17. Project Goals

DEVELOPER_OS_024 is intended to become more than a customized Ubuntu desktop.

The long-term goal is a developer-oriented operating system that provides:

- A ready-to-use programming environment.
- Multiple language ecosystems.
- Integrated development applications.
- Automated project creation.
- Centralized development utilities.
- AI-assisted programming.
- A consistent desktop experience.
- A simplified development setup process.

The focus is on reducing repetitive setup work so developers can spend more time building software.

---

## 18. Project Information

| Property | Value |
|---|---|
| Project | DEVELOPER_OS_024 |
| Type | Custom Linux distribution |
| Base | Ubuntu 24.04.5 LTS |
| Architecture | ARM64 / AArch64 |
| Desktop | GNOME |
| Theme direction | WhiteSur + Nord |
| Terminal font | JetBrains Mono |
| ISO customization | Cubic |
| ISO generation | xorriso |
| Current image | `developer-os-0.2.iso` |
| Development status | Active development |

---

**DEVELOPER_OS_024 — One Operating System. Multiple Development Ecosystems. A Better Starting Point for Building Software.**
