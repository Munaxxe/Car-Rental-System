<div align="center">

<h1>CAR RENTAL SYSTEM</h1>

<p><b>A desktop application for managing vehicle rental operations.</b></p>

![Platform](https://img.shields.io/badge/Platform-Windows-89CFF0?style=for-the-badge&logo=windows&logoColor=white&labelColor=0d1117)
![Application](https://img.shields.io/badge/Application-Desktop-89CFF0?style=for-the-badge&labelColor=0d1117)
![Distribution](https://img.shields.io/badge/Distribution-Executable-89CFF0?style=for-the-badge&labelColor=0d1117)
![Developer](https://img.shields.io/badge/Developer-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)

[Overview](#-overview) · [Features](#-features) · [Quick Start](#-quick-start) · [Workflow](#-workflow) · [Structure](#-repository-structure) · [Requirements](#-system-requirements) · [Roadmap](#-roadmap) · [Author](#-author)

</div>

---

## // OVERVIEW

The **Car Rental System** is a Windows desktop application built to bring car rental operations onto a computer. It opens to a login screen and runs as a standalone executable, so there is nothing to compile or install.

The repository contains the compiled application and a sample credentials file for demonstration.

| CATEGORY | DETAILS |
|---|---|
| Project | Car Rental System |
| Type | Desktop application |
| Industry | Vehicle rental |
| Platform | Microsoft Windows |
| Distribution | Compiled executable |
| Entry point | `CarRental System.exe` |
| Developer | Munashe Walter Jojo |

---

## // FEATURES

| FEATURE | DESCRIPTION |
|---|---|
| **Secure login** | Login screen controls access to the application. |
| **Rental management** | Dedicated desktop environment for car rental operations. |
| **Graphical interface** | Point-and-click interface, no command line needed. |
| **Standalone executable** | Launch directly on Windows, no compiling or setup. |
| **Demo credentials** | Sample login included for testing. |

---

## // QUICK START

**1. Clone the repository**

```bash
git clone https://github.com/Munaxxe/Car-Rental-System.git
cd Car-Rental-System
```

No Git? Use **Code → Download ZIP** on GitHub and extract the archive.

**2. Launch the application**

Double-click `CarRental System.exe`.

**3. Log in**

Use the demo details from the sample credentials file in the repository.

> **Note:** The credentials are for demonstration only. Do not use them in a real deployment.

---

## // WORKFLOW

```mermaid
flowchart TD
    A([Launch CarRental System.exe]) --> B[Login screen]
    B --> C[Enter credentials]
    C --> D{Valid?}
    D -->|Yes| E[Use the rental system]
    D -->|No| C
    E --> F([End session])
```

---

## // REPOSITORY STRUCTURE

```text
Car-Rental-System/
├── CarRental System.exe        # main application
├── Sample Login Credentials    # demo login details
└── README.md                   # documentation
```

---

## // SYSTEM REQUIREMENTS

| REQUIREMENT | DETAILS |
|---|---|
| Operating system | Windows |
| Format | Windows executable (`.exe`) |
| Permissions | Permission to run the application |
| Git | Only needed to clone the repository |

---

## // TECHNICAL NOTES

This repository ships the **compiled build only**. The source code is not included, so the language, framework and database are not documented here.

---

## // ROADMAP

Planned ideas, not existing functionality:

- [ ] Vehicle inventory and availability
- [ ] Customer registration and profiles
- [ ] Booking and reservations
- [ ] Rental duration and cost calculation
- [ ] Vehicle collection and return
- [ ] Rental history and transaction records
- [ ] Admin reporting
- [ ] Database integration and backups

---

## // AUTHOR

**Munashe Walter Jojo**
Industrial Electronics Engineer | Software Development | Embedded Systems
Harare, Zimbabwe

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Munaxxe-89CFF0?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/Munaxxe)
[![Portfolio](https://img.shields.io/badge/Portfolio-munaxxe.co.zw-89CFF0?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0d1117)](https://munaxxe.co.zw)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Munashe_Walter_Jojo-89CFF0?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://linkedin.com/in/munashe-walter-jojo)

</div>

---

<div align="center">

Released as a software development project by **MUNAXXE**.
If you find it useful, consider giving the repository a star.

<img src="https://capsule-render.vercel.app/api?type=rect&color=89CFF0&height=3&section=footer" width="100%" />

<br/>

**MUNASHE WALTER JOJO**

<sub>© 2026 MUNAXXE · ALL RIGHTS RESERVED</sub>

</div>
