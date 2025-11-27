# Contributing Guide

Thank you for helping improve Meta Momentum. This document explains how to set up a development environment, run and test the project, and submit changes. It is written for the Meta Momentum repository targeting .NET 10 and Umbraco 14+.

## Prerequisites

- .NET 10 SDK
- Node.js 22+ and npm
- Git
- Visual Studio 2022 / VS Code or Rider
- An Umbraco 17 test site for manual testing

## Forking & cloning

1. Fork the repository on GitHub.
2. Clone your fork:

```
git clone https://github.com/YOUR-USERNAME/MetaMomentum.git
cd MetaMomentum
``` 

3. Add upstream remote:

```
git remote add upstream https://github.com/DigitalMomentum/MetaMomentum.git
git fetch upstream
```

## Build the solution

Restore and build the .NET project and install client dependencies:

```
dotnet restore
dotnet build
cd MetaMomentum/Client
npm install
npm run build
```

Notes:
- The client contains the Umbraco backoffice property editor (TypeScript/Lit) used by the package.
- Use `npm run dev` in `Client` for local development with watch mode (if available).

## Local test site

Create a local Umbraco site for integration testing, or reference the project from an existing test site by adding a `ProjectReference` to the test site's `.csproj`.

## Branching & commits

- Branch from `V17/main` using a descriptive name:
  - `feature/<short-desc>`
  - `fix/<short-desc>`
  - `docs/<short-desc>`

- Commit messages should follow Conventional Commits:

```
<type>(<scope>): <short summary>

Detailed description (optional)

Closes #<issue-number>
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.

## Coding conventions

C#:
- Follow `.editorconfig` in the repo.
- Use `PascalCase` for public members and `camelCase` for locals.
- Prefer expression-bodied members where appropriate.

TypeScript / Lit:
- Use decorators (`@property`, `@state`) consistently.
- Use `#` for private fields, `_` prefix for state properties.
- Keep indentation consistent with the repo (tabs).

Observables:
- Unsubscribe in `disconnectedCallback()` to avoid leaks. Store subscriptions in an array and call `.unsubscribe()` when disconnected.

## Tests and manual verification

There are no automated UI tests included. Manual test steps:

1. Build and run a local Umbraco site with Meta Momentum referenced.
2. Create Data Type and Document Type using the Meta Momentum editor.
3. Create content and verify: search preview, social preview, fallback behaviour, and tag helpers rendering in page source.
4. Use social debuggers for external verification:
   - Facebook Sharing Debugger
   - Twitter Card Validator
   - LinkedIn Post Inspector

## Linting & formatting

- Run TypeScript linting and format tools if present (`npm run lint`).
- Keep code style consistent with existing files.

## Submitting a Pull Request

1. Push your branch to your fork:

```
git push origin <branch>
```

2. Open a Pull Request against `DigitalMomentum/MetaMomentum` `main` branch.
3. In the PR description include:
   - Summary of changes
   - How to test
   - Any migration steps
   - Related issue numbers

A maintainer will review and request changes if needed.

## Release and versioning

We follow Semantic Versioning. Releases are automated via GitHub Actions. Maintainers will bump versions and publish NuGet packages.

## Code of Conduct

Contributors are expected to follow a respectful and collaborative code of conduct. Abusive or discriminatory behaviour is not tolerated.

## Need help?

Open an issue on the repository with details (Umbraco version, Meta Momentum version, steps to reproduce).

Thank you for contributing!