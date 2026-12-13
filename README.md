# Liberu Control Panel — Laravel Go

> Laravel control panel for hosting, infrastructure, and operations.

Liberu Control Panel is the deployable application for managing hosting and infrastructure operations. It combines independently released capability, API, Filament, Livewire, and theme packages while keeping application bootstrapping, environment configuration, panel composition, and cross-package tests in one place.

[Laravel Filament reference](https://github.com/liberusoftware/project-control-panel-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the Go implementation track for Liberu Control Panel. It follows Liberu's Laravel-style modular application architecture while using a compiled Go backend. The Go application owns domain rules, persistence, authentication, tenancy, authorization, jobs, and web delivery.

The planned runtime is Go with context-aware HTTP handlers, a modular service composition model, and the Inertia.js v3 server protocol. The existing Inertia React and Vue frontend specifications remain the presentation layer; this repository does not introduce a separate frontend architecture.

## Planned product scope

The following capabilities summarize the Laravel Filament reference application and describe the intended scope for this implementation:

- Jetstream authentication, profiles, sessions, two-factor authentication, passkeys, and social login
- Filament admin and account panels assembled from optional presentation modules
- Organisations, teams, roles, permissions, audit trails, settings, and feature flags
- Messaging, notifications, localisation, search, files, webhooks, integrations, analytics, and import/export foundations
- Queue, scheduler, Horizon, Pulse, Telescope, Octane, Reverb, backup, and observability support
- Independently versioned modules installed into tracked `/modules` directories
- Independently versioned themes installed into tracked `/themes` directories with inheritance and safe fallback
- Architecture tests for manifests, dependency direction, package ownership, and presentation boundaries
- Control Core for nodes, capabilities, credentials, inventory, desired state, and safe operation coordination
- Hosting operations for web services, DNS, mail, databases, files, backups, security, monitoring, containers, and Kubernetes

## Module architecture

Product capabilities are intended to live in independent `module-*-laravel-go` packages. The project repository composes those modules and owns host-specific configuration, application shell, migrations, and cross-module integration. Modules should depend on public contracts rather than on the host application.

## Repository status

This is a public project skeleton. The README records the product scope and intended runtime direction; application code, migrations, frontend assets, tests, and CI have not yet been added. The scope above is a plan, not a claim of implemented feature parity.

## References

- [Laravel Filament product reference](https://github.com/liberusoftware/project-control-panel-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
