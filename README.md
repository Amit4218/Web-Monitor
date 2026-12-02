# Website Tracker

A cross-platform website uptime monitoring application. Monitor multiple websites, track their availability, view uptime and downtime history, and receive notifications when something goes wrong.

> **Status:** Early development — project structure and initial tooling setup.

---

## Overview

Website Tracker is designed to help individuals and teams monitor the availability of their websites and services from one place.

The goal is to provide a central dashboard where users can:

- Add and manage multiple websites.
- Monitor website availability through HTTP checks.
- Configure custom monitoring intervals for each website.
- Enable or disable monitoring for individual websites.
- Organize websites into groups.
- View the latest uptime and downtime information.
- Inspect historical monitoring results.
- Receive notifications when a website becomes unavailable or recovers.
- Manage notification preferences, including email and desktop/mobile notifications.

The application is intended to support multiple platforms:

- **Web:** Access monitoring information through a browser.
- **Desktop:** A native desktop application using the same frontend as the web application.
- **Mobile:** A dedicated mobile application.
- **Backend:** A centralized API and monitoring infrastructure responsible for managing users, websites, checks, and notifications.

## Architecture

Website Tracker uses a monorepo architecture. Applications and shared packages live in one repository while maintaining clear boundaries between their responsibilities.

### Repository structure

```text
web-monitor/
├── apps/
│   ├── web/                    # React + Vite web application
│   ├── server/                 # Express backend API
│   ├── desktop/                # Tauri desktop application
│   │   └── src-tauri/          # Rust application shell
│   └── mobile/                 # Flutter mobile application
│
├── packages/
│   ├── ui/                     # Shared UI components
│   ├── shared/                 # Shared utilities
│   ├── contracts/              # Shared API schemas and types
│   └── typescript-config/      # Shared TypeScript configuration
│
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
├── biome.json
└── README.md
```

### Applications

#### 1. Web — `apps/web`

The main user-facing application.

**Technologies:**

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Base UI

Responsibilities:

- Dashboard and website management.
- Authentication interfaces.
- Monitoring history and status visualization.
- User and notification settings.
- Communication with the backend API.

The web application is also reused by the desktop application, avoiding the need to maintain two separate frontend implementations.

#### 2. Server — `apps/server`

The backend API and central application service.

**Technologies:**

- Node.js
- Express
- TypeScript
- PostgreSQL
- Drizzle ORM

Responsibilities:

- Authentication and user management.
- Website and monitoring configuration.
- Managing monitoring jobs.
- Exposing monitoring results through an API.
- Managing notification preferences.
- Sending email notifications.
- Coordinating with the monitoring worker.

The backend is kept independent of the frontend so that web, desktop, and mobile clients can use the same API.

#### 3. Desktop — `apps/desktop`

A native desktop application powered by Tauri and Rust.

**Technologies:**

- Tauri
- Rust
- React (shared from `apps/web`)

The desktop application uses the existing web frontend rather than maintaining a separate UI.

Tauri provides the native application shell and access to desktop capabilities, such as native notifications.

#### 4. Mobile — `apps/mobile`

The dedicated mobile application.

**Technologies:**

- Flutter
- Dart

The mobile application will communicate with the same backend API as the web and desktop applications.

It will provide mobile-friendly monitoring dashboards and push notifications.

Flutter has its own tooling and dependency management, so it is maintained separately from the pnpm TypeScript workspace.

### Shared packages

#### `packages/ui`

Shared React UI components.

This package contains reusable components generated and maintained using shadcn/ui and Base UI.

Both the web and desktop applications can consume these components.

#### `packages/shared`

Common TypeScript utilities and functionality shared across applications and packages.

#### `packages/contracts`

Shared API contracts, schemas, and types.

The intention is to keep request/response definitions consistent between the frontend and backend.

#### `packages/typescript-config`

Shared TypeScript configuration for the TypeScript projects in the repository.

---

## Monitoring architecture

Monitoring is one of the most important parts of Website Tracker.

The monitoring process should not run inside an API request handler. Instead, the API and monitoring worker should have separate responsibilities.

### How monitoring works

A simplified workflow:

```text
                  User
                   |
                   v
             Web Application
                   |
                   v
              Express API
                   |
          +--------+--------+
          |                 |
          v                 v
       Database         Job Scheduler
          |                 |
          |                 v
          |           Monitoring Queue
          |                 |
          |                 v
          |          Monitoring Worker
          |                 |
          |                 v
          |            HTTP Check
          |                 |
          |                 v
          |          Target Website
          |                 |
          |                 v
          |          Check Result
          |                 |
          +<----------------+
                   |
                   v
             Notifications
                   |
                   v
             User / Client
```

### Example

Suppose a user adds two websites:

- `https://example.com`
- `https://google.com`

The user configures both websites to be checked every 60 seconds.

The expected workflow is:

1. The user adds the websites through the frontend.
2. The API validates and stores their configurations.
3. The scheduler determines when each website needs its next check.
4. A monitoring job is queued.
5. A worker picks up the job and performs an HTTP request.
6. The worker records the result, including status code, response time, and check timestamp.
7. The monitoring status is updated.
8. If a meaningful status transition occurs, the notification system is triggered.
9. The frontend retrieves the latest monitoring information through the API.

The worker should operate independently of incoming API requests. This allows monitoring to continue even when nobody has the dashboard open.

### Important design considerations

- Monitoring jobs should not be duplicated unnecessarily.
- A slow or unavailable website should not block checks for other websites.
- Failed checks should have sensible timeout limits.
- Temporary network errors should be handled appropriately.
- Monitoring results should be persisted.
- Notification delivery should be separated from the HTTP checking process.
- The system should be able to scale its workers independently of the API.

The scheduler, queue, and worker implementation will be developed as part of the monitoring infrastructure.

---

## Technology stack

| Area                | Technology          |
| ------------------- | ------------------- |
| Monorepo            | pnpm workspaces     |
| Build orchestration | Turborepo           |
| Web frontend        | React + Vite        |
| Language            | TypeScript          |
| Styling             | Tailwind CSS        |
| Components          | shadcn/ui + Base UI |
| Backend             | Express             |
| Database            | PostgreSQL          |
| ORM                 | Drizzle ORM         |
| Desktop             | Tauri + Rust        |
| Mobile              | Flutter + Dart      |
| Formatting          | Biome               |
| Linting             | Oxlint              |
| Type checking       | TypeScript          |

---

## Getting started

### Prerequisites

Install the following tools before starting development.

| Tool           | Purpose                   |
| -------------- | ------------------------- |
| Node.js        | JavaScript runtime        |
| pnpm           | Package manager           |
| Git            | Version control           |
| Rust toolchain | Tauri desktop development |
| Flutter SDK    | Mobile development        |
| PostgreSQL     | Application database      |

For desktop development, also install the platform-specific dependencies required by Tauri.

### 1. Clone the repository

```bash
git clone <repository-url>
cd web-monitor
```

### 2. Install dependencies

Install the dependencies for all pnpm workspace projects:

```bash
pnpm install
```

Flutter dependencies are managed separately:

```bash
cd apps/mobile
flutter pub get
cd ../..
```

### 3. Environment variables

Create the required environment files for the applications.

For example:

```text
apps/
├── server/
│   └── .env
└── web/
    └── .env
```

Typical backend configuration will include:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/website_tracker
PORT=3000
```

Typical frontend configuration:

```env
VITE_API_URL=http://localhost:3000
```

These are example variables. Check each application's implementation for the actual required variable names.

**Important:** Never commit environment files containing secrets. Add them to `.gitignore` and provide an `.env.example` for required configuration.

### 4. Start the web application

From the repository root:

```bash
pnpm --filter @workspace/web dev
```

Vite will display the local development URL, typically:

```text
http://localhost:5173
```

### 5. Start the backend

From the repository root:

```bash
pnpm --dir apps/server dev
```

This assumes the server package defines a `dev` script.

### 6. Start the desktop application

The desktop application uses the web frontend.

From the repository root:

```bash
pnpm --dir apps/desktop tauri dev
```

This assumes the desktop package has a Tauri development script configured.

### 7. Start the mobile application

```bash
cd apps/mobile
flutter run
```

Choose an available emulator or connected device.

---

## Development commands

The following commands are useful during development.

### Workspace commands

```bash
# Install dependencies
pnpm install

# List workspace packages
pnpm ls -r --depth -1

# Run the web application
pnpm --filter @workspace/web dev

# Type-check the web application
pnpm --filter @workspace/web typecheck
```

### Code quality

If the corresponding root scripts are configured:

```bash
# Lint
pnpm lint

# Format
pnpm format

# Check formatting
pnpm format:check

# Type-check workspace projects
pnpm typecheck
```

### Mobile

```bash
cd apps/mobile

flutter pub get
flutter analyze
flutter test
```

### Desktop

```bash
cd apps/desktop

cargo check --manifest-path src-tauri/Cargo.toml
```

---

## Project conventions

### Package management

- Use pnpm for JavaScript and TypeScript dependencies.
- Use workspace dependencies for internal packages.
- Avoid duplicating shared functionality between applications.
- Keep application-specific dependencies inside their respective packages.

### Shared code

- Reusable UI components belong in `packages/ui`.
- Common utilities belong in `packages/shared`.
- API contracts belong in `packages/contracts`.
- Avoid importing application-specific code into shared packages.

### TypeScript

- Use TypeScript for the web and backend applications.
- Share API types through `packages/contracts`.
- Run type checking before committing changes.

### Code quality

- Use Biome for formatting.
- Use Oxlint for linting.
- Use TypeScript for type checking.

### Git commits

Prefer descriptive commit messages.

Examples:

```text
feat(web): add website dashboard
feat(server): add website management API
feat(monitor): implement HTTP monitoring worker
fix(web): resolve dashboard loading state
refactor(ui): extract shared button component
docs: update project README
```

---

## Development roadmap

The following is the intended development direction, not a claim that all features are already implemented.

- [ ] Establish the monorepo structure.
- [ ] Configure shared UI components.
- [ ] Configure shared TypeScript packages.
- [ ] Set up the Express backend.
- [ ] Configure PostgreSQL and Drizzle ORM.
- [ ] Implement email authentication.
- [ ] Implement website management APIs.
- [ ] Build the monitoring scheduler and worker.
- [ ] Implement HTTP monitoring and result persistence.
- [ ] Build the web dashboard.
- [ ] Implement uptime and downtime history.
- [ ] Implement email notifications.
- [ ] Add desktop notifications.
- [ ] Develop the Tauri desktop application.
- [ ] Develop the Flutter mobile application.
- [ ] Add deployment and Docker configurations.
- [ ] Improve monitoring reliability and scalability.

---

## Deployment

The long-term goal is to support multiple deployment options:

- Docker and Docker Compose.
- VPS deployments.
- Managed application hosting platforms.
- Separate deployment of the API and monitoring workers.

The monitoring infrastructure should be deployable independently from the frontend and API, allowing worker capacity to scale based on monitoring workload.

---

## Contributing

Contributions and suggestions are welcome.

Before submitting changes:

1. Make sure dependencies are installed.
2. Run the relevant type checks.
3. Run linting and formatting checks.
4. Test the affected application.
5. Keep changes scoped to the appropriate application or shared package.

---

## License

This project is licensed under the MIT licence
