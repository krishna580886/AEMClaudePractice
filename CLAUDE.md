# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AEM WKND Sites Project (`aem-guides-wknd`) — a full-stack Adobe Experience Manager implementation for a fictitious lifestyle brand. Serves as both a reference implementation and demo site. Supports AEM as a Cloud Service (default) and AEM 6.5 LTS (via `-Pclassic` profile).

**Key versions:** AEM SDK 2025.6, Core Components 2.29.0, Java 21, Node 16.17.0, Maven 3.9.4+

## Build Commands

```bash
# Full build + deploy to local AEM Cloud Service SDK (author on localhost:4502)
mvn clean install -PautoInstallSinglePackage

# Build for AEM 6.5
mvn clean install -PautoInstallSinglePackage -Pclassic

# Deploy only the OSGi bundle (core module changes)
mvn clean install -PautoInstallBundle -pl core

# Deploy to publish instance (localhost:4503)
mvn clean install -PautoInstallSinglePackagePublish

# Build without deploying
mvn clean install
```

## Testing

```bash
# Unit tests (core module, runs automatically with build)
mvn test -pl core

# Single test class
mvn test -pl core -Dtest=BylineImplTest

# Integration tests against local AEM instances
mvn verify -pl it.tests -Plocal

# UI/E2E tests (Cypress, requires Docker)
# From ui.tests/: npm run test
```

- **Unit tests:** JUnit 5 + wcm.io AEM Mocks + Mockito. Located in `core/src/test/java/`.
- **Integration tests:** JUnit 4 + AEM Testing Clients. Located in `it.tests/src/main/java/`. Run with maven-failsafe-plugin (`*IT.java` naming convention).
- **UI tests:** Cypress 13. Located in `ui.tests/test-module/specs/`. Dockerized for Cloud Manager pipelines.

## Architecture

This is a standard AEM Project Archetype multi-module structure:

| Module | Purpose |
|--------|---------|
| `core` | OSGi bundle — Sling Models (Java backend logic) |
| `ui.frontend` | Webpack-based frontend (SCSS/TypeScript → AEM clientlibs) |
| `ui.apps` | AEM components (proxy components extending Core Components), clientlibs, i18n |
| `ui.apps.structure` | Repository structure package (defines /apps, /libs paths) |
| `ui.config` | OSGi configurations split by run mode |
| `ui.content` | Mutable content (templates, policies, editable config) |
| `ui.content.sample` | Pre-authored sample site content |
| `all` | Container package embedding all sub-packages for single deploy |
| `dispatcher` | Apache/Dispatcher configuration for AEM Cloud Service |
| `it.tests` | Server-side integration tests |
| `ui.tests` | Cypress E2E tests |

### Key Patterns

- **Proxy Components:** All components in `ui.apps/src/main/content/jcr_root/apps/wknd/components/` extend AEM Core Components. Custom behavior is added via Sling Models in `core`.
- **Sling Models:** Interface/impl separation pattern — interfaces in `core/src/main/java/.../models/`, implementations in `.../models/impl/`.
- **OSGi Config by Run Mode:** `ui.config/src/main/content/jcr_root/apps/wknd/osgiconfig/` with subfolders `config`, `config.author`, `config.publish`, `config.prod`, `config.stage`, etc.
- **Frontend Pipeline:** Webpack compiles `ui.frontend/src/` → outputs to `ui.apps` as clientlibs (clientlib-base, clientlib-site, clientlib-dependencies).
- **Dispatcher Immutable Files:** The dispatcher module enforces checksums on files that must not be modified (validated by maven-enforcer-plugin).

## Frontend Development (ui.frontend)

```bash
cd ui.frontend
npm run dev       # Development build with clientlib generation
npm run prod      # Production build
npm run start     # Webpack dev server with proxy to AEM
npm run storybook # Component preview on port 6006
```

## Dispatcher

Configuration lives in `dispatcher/src/`. Custom rules go in:
- `conf.d/available_vhosts/wknd.vhost` — Virtual host with CORS config
- `conf.d/variables/custom.vars` — Content folder name, error pages
- `conf.dispatcher.d/filters/filters.any` — URL filter rules (GraphQL, selectors, etc.)

The `CONTENT_FOLDER_NAME` variable (set to `wknd`) drives dispatcher routing.

## Content Paths

- Site root: `/content/wknd`
- Components: `/apps/wknd/components`
- Templates: `/conf/wknd/settings/wcm/templates`
- Clientlibs: `/apps/wknd/clientlibs`
- OSGi config: `/apps/wknd/osgiconfig`
