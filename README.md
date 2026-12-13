# TaskOps frontend
React/Vite static frontend. Demo mode is default, with 30 synthetic tasks and browser-local CRUD. No backend, real authentication, or sensitive data. Admin, notifications and profile are placeholders. Reports, CSV, search, filters, pagination and theme switching are implemented.

## Cloud deployment (no local runtime)
Create a GitHub repository, upload all source files including `.github/workflows/pages.yml`, and use branch `main`. In Settings > Pages choose GitHub Actions as Source. Run Deploy frontend from Actions if needed. Public repository is suitable for GitHub Pages free hosting; never upload secrets.

## Connect Spring Boot
In Settings > Secrets and variables > Actions > Variables set `VITE_USE_MOCK_API` to `false` and `VITE_API_BASE_URL` to the HTTPS backend origin (no trailing API path). Re-run deployment. Backend must allow the frontend origin through CORS. GET /api/v1/tasks returns an array; GET /api/v1/tasks/{id} returns one task; POST returns 201 with task; PUT returns 200 with task; DELETE returns 204. Task fields: id, title, description, status (PENDING/IN_PROGRESS/COMPLETED), priority (LOW/MEDIUM/HIGH), dueDate (YYYY-MM-DD or null), createdAt, updatedAt. No automatic mock fallback. Do not expose real personal data before implementing authentication and authorization.
