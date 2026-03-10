# 🚀 PyScriptStack.md

## 🛠 Tech Stack & Dependencies

### 1. Project Root (Orchestration & Tooling)

* **`concurrently`**: Runs the FastAPI server and Vite dev server in a single terminal with prefixed logs.
* **`ruff`**: The ultra-fast Rust-based linter and formatter for Python.
* **`makefile`**: The "Easy Button" for setup, migrations, and seeding.
* **`docker-compose`**: For containerized local development and deployment parity.

### 2. Client (Frontend)

* **Core**: Vite + React + TypeScript + React-Router.
* **State & Data**: `tanstack/react-query` (Caching/Sync) + `axios` (Fetcher).
* **UI & Components**: `shadcn/ui` (Radix UI) + `lucide-react` (Icons).
* **Tables**: `tanstack/react-table` (Headless logic for the Leads table).
* **Forms & Validation**: `tanstack/react-form` + `zod` (Validation schemas).
* **Generation**: `@hey-api/openapi-ts` (Generates Zod schemas and TS clients from the server).
* **Styling**: Tailwind CSS + `clsx` + `tailwind-merge` (The `cn()` utility).
* **Testing**: Vitest.

### 3. Server (Backend)

* **Core**: FastAPI + Pydantic v2.
* **Database**: SQLModel (SQLAlchemy + Pydantic hybrid) + SQLite.
* **Migrations**: Alembic.
* **Security**: `pyjwt` (Tokens) + `argon2-cffi` (Modern password hashing) + `cryptography`.
* **Config & Logs**: `pydantic-settings` (.env management) + `loguru` (Structured logging).
* **Static Serving**: `fastapi.staticfiles` (Serves the `dist/` folder).
* **Testing**: Pytest.

---

## 📂 Project Tree

```text
PyScriptStack/                       # Project Root (Monorepo)
├── main.py                          # ENTRY: Boots FastAPI & mounts dist/
├── .env                             # Shared Secrets (JWT, DB_URL)
├── Makefile                         # 'make dev', 'make migrate', 'make setup'
├── package.json                     # Root: Orchestration (concurrently)
├── pyproject.toml                   # Root: Config (Ruff, Pytest)
├── .venv/                           # Python Virtual Environment
├── node_modules/                    # Frontend Dependencies
├── dist/                            # PRODUCTION: Vite build output (Git ignored)
│
├── client/                          # FRONTEND
│   ├── api/                         # GENERATED: Client & Zod schemas
│   ├── components/
│   │   ├── ui/                      # Shadcn primitives (table.tsx, button.tsx)
│   │   └── LeadTable.tsx            # TanStack Table + Shadcn UI
│   ├── configs/                     # NEW: Client-side constants & dev configs
│   ├── context/                     # AuthContext.tsx
│   ├── layout/                      # Navbar.tsx, DashboardLayout.tsx
│   ├── models/                      # TS Entity Mirrors (Interfaces)
│   ├── pages/                       # Login.tsx, Dashboard.tsx
│   ├── styles/                      # tailwind.css, index.css
│   ├── utils/                       # cn.ts (clsx + tailwind-merge)
│   ├── App.tsx                      # Router & Providers
│   ├── main.tsx                     # Entry
│   └── vite.config.ts               # build.outDir: "../dist"
│
├── server/                          # BACKEND
│   ├── api/                         # leads.py, auth.py, users.py (Routers)
│   ├── configs/                     # db.py, settings.py
│   ├── core/                        # security.py (Argon2), jwt.py
│   ├── models/                      # user.py, lead.py (SQLModel)
│   ├── utils/                       # logger.py, helpers.py
│   ├── app.py                       # FastAPI Instance Factory
│   └── alembic/                     # DB Migration history
│
├── tests/                           # CENTRALIZED TESTS
│   ├── client/                      # Vitest spec files
│   └── server/                      # Pytest files
│
├── database/                        # Local SQLite storage (pyscript.db)
└── data/                            # mocks/ and seed_data.py

```

---

## 🏗 Key Architectural Decisions

* **The Build Bridge**: Vite is configured to build directly into the root `dist/` folder. `main.py` serves this folder on the root path while prefixing the API with `/api`.
* **The Single Source of Truth**: Database models are defined in `server/models/`. The `@hey-api` generator then "mirrors" these as Zod schemas and TypeScript types in `client/api/`.
* **Hybrid Root Strategy**: All configuration (Ruff, ESLint, Package management) lives at the root to ensure VS Code extensions and CI/CD pipelines see the project as a single, cohesive unit.

---