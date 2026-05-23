# Engineering Git Workflow Guidelines

## Purpose

This document defines the standard Git workflow and collaboration practices for all development projects within the company.

The objective is to:
- maintain code quality
- ensure production stability
- support future team scaling
- reduce deployment risks
- create consistent development practices across all projects

This workflow applies to all developers contributing to company repositories.

---

# Core Principles

## 1. Main Branch Stability

The `main` branch represents the latest stable and production-ready version of the system.

At all times:
- the project must be buildable
- the system must remain deployable
- existing functionality must not be broken
- incomplete or experimental code must not be merged directly

The `main` branch is considered the single source of truth for production code.

---

## 2. No Direct Push to `main`

Direct pushes to the `main` branch are strictly prohibited.

All changes must go through:
1. feature branch development
2. Pull Request review
3. validation and approval process

Branch protection rules must be enabled on all repositories.

---

# Branch Strategy

## Main Branch

```txt
main
