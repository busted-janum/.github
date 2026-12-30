# Busted-Janum GitHub Configuration

Shared GitHub configuration and reusable workflows for the
Busted-Janum organization.

## Structure

- `.github/` - Shared GitHub configuration and automation.
- `.github/workflows/` - Reusable GitHub Actions workflows.
- `profile/` - Public GitHub organization profile.

## Principles

- Centralize shared configuration and automation.
- Keep application-specific configuration in individual repositories.
- Separate build and deployment responsibilities.
- Use version-controlled and reusable workflows.
- Follow least-privilege security principles.
- Avoid duplication across repositories.

## Usage

Repositories can reference shared workflows using:

`busted-janum/.github/.github/workflows/<workflow>.yaml@<ref>`

Use versioned references for stable production workflows.