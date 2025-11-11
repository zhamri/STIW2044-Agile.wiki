## Story: US-LIST — Retrieve All Users (Pagination, Filters, Security)

__As__ an authenticated viewer or admin
__I want__ to call GET /api/users to retrieve all users with pagination and optional filters
__So that__ I can view user records efficiently and consistently across environments (local, CI, Docker)

### Business value
1. Centralised, performant read API for user data
1. Consistent contract for UI/reporting/integrations
1. Docker image enables quick testing & UAT without local setup

### Scope
1. Endpoint: GET /api/users
1. Default pagination: page=0, size=20, sort=created_at,desc
1. Filters (optional): email (contains), category (exact), isActive (true/false), createdFrom, createdTo
1. Security: read allowed for ROLE_VIEWER and ROLE_ADMIN
1. Exclude inactive by default unless isActive=false is explicitly requested or includeInactive=true
1. Response contract stable & documented in OpenAPI

### Acceptance Criteria
1. Happy path (200)
   - When I call GET /api/users with a valid token/credentials, I receive 200 OK
   - Body contains:
```
{
  "content": [ { "user_id": 1, "email": "...", "first_name": "...", ... } ],
  "page": 0, "size": 20, "totalElements": 123, "totalPages": 7, "last": false
}
```
>password_hash (or any sensitive field) is never returned.

2. Pagination & sorting
   - GET /api/users?page=1&size=10&sort=created_at,asc returns the correct slice and order.

3. Filtering
   - `GET /api/users?email=contains:uum.edu` returns only users whose email contains uum.edu.
   - `GET /api/users?category=academic` returns only academic.
   - `GET /api/users?includeInactive=true` includes inactive; otherwise excluded.
   - `GET /api/users?createdFrom=2025-01-01&createdTo=2025-12-31` respects date range.

4. Security
   - Missing/invalid credentials → 401 Unauthorized.
   - Authenticated user without ROLE_VIEWER/ADMIN → 403 Forbidden.

5. Error model
   - Invalid query param formats → `400 Bad Request` with Problem+JSON (type, title, detail).

6. Performance & stability (baseline)
   - p95 latency ≤ 200 ms for page size 20 on seeded dataset of ≥ 1k rows (local/Docker).
   - Handles at least 100 RPS for read with no 5xx in a 60-second smoke.

7. Documentation
   - `/v3/api-docs` and `/swagger-ui` (allowed in dev/demo).
   - Path, params, examples, and schemas are up-to-date.


## Gherkin (attach in Jira “Acceptance Criteria”)
```vbnet
Feature: List Users

Scenario: List users with defaults
  Given I am authenticated with role VIEWER
  When I GET /api/users
  Then the response status is 200
  And the body contains "content" with at most 20 items
  And "password_hash" is absent from each item

Scenario: Paginate and sort ascending by created_at
  Given I am authenticated with role ADMIN
  When I GET /api/users?page=1&size=10&sort=created_at,asc
  Then I receive 200
  And the first item's created_at is >= all previous page items

Scenario: Filter by email domain
  Given I am authenticated with role VIEWER
  When I GET /api/users?email=contains:uum.edu
  Then I receive 200
  And every item's email contains "uum.edu"

Scenario: Exclude inactive by default
  Given an inactive user exists
  When I GET /api/users
  Then that user is not present in "content"

Scenario: Include inactive when requested
  When I GET /api/users?includeInactive=true
  Then inactive users may appear in "content"

Scenario: Unauthenticated request
  When I GET /api/users without credentials
  Then the response status is 401

Scenario: Invalid filter value
  When I GET /api/users?size=-1
  Then the response status is 400
  And the error body is Problem+JSON
```

## API Contract (excerpt for OpenAPI)
```yaml
GET /api/users
Query:
  page: integer >=0, default 0
  size: integer 1..200, default 20
  sort: string, e.g. "created_at,desc"
  email: string, "contains:<term>"
  category: string, one of [student, academic, staff, other]
  includeInactive: boolean, default false
  createdFrom: date (YYYY-MM-DD)
  createdTo: date (YYYY-MM-DD)
Response 200 (application/json):
  {
    content: [UserSummary],
    page: number,
    size: number,
    totalElements: number,
    totalPages: number,
    last: boolean
  }
UserSummary:
  user_id: long
  email: string (email)
  first_name: string
  last_name: string
  affiliation: string
  country: string
  category: string
  orcid: string|null
  is_email_verified: boolean
  is_active: boolean
```

## Environments
1. Dev profile: Swagger UI enabled, basic auth (or mock JWT), seeded data.
2. Demo (Docker) profile: same as Dev, credentials exposed as env vars for testing:
   - DEMO_USER=viewer / DEMO_PASS=password
   - DEMO_ADMIN=admin / DEMO_ADMIN_PASS=password

## Test via Docker Hub (black-box, no local build)
Replace with your repo if different. Example assumes zhamri/user-api:latest already published.

### Option A — MySQL required (recommended realistic run)
```
# 1) Run MySQL (temp data)
docker run -d --name userdb -e MYSQL_DATABASE=cmsdb \
  -e MYSQL_ROOT_PASSWORD=root_password -p 3306:3306 mysql:8.2

# 2) Run API (demo profile)
docker run -d --name user-api --link userdb \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=demo \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://userdb:3306/cmsdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=root_password \
  zhamri/user-api:latest
```

### Option B — Docker Compose (cleaner)
```
# docker-compose.yml
services:
  db:
    image: mysql:8.2
    environment:
      MYSQL_DATABASE: cmsdb
      MYSQL_ROOT_PASSWORD: root_password
    ports: ["3306:3306"]
  api:
    image: zhamri/user-api:latest
    ports: ["8080:8080"]
    environment:
      SPRING_PROFILES_ACTIVE: demo
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/cmsdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root_password
    depends_on: [db]
```

## Test calls (basic auth demo)
```
# list (viewer)
curl -u viewer:password http://localhost:8080/api/users

# filter
curl -u viewer:password "http://localhost:8080/api/users?email=contains:uum.edu&size=5"

# swagger (open in browser)
http://localhost:8080/swagger-ui/index.html
```

## Role-scoped Tasks & Sub-tasks
### 1. Developer
- Task D1: Repository + query spec for pagination, sorting, filters (email contains, category, includeInactive, date range).
- Task D2: Service method returning a typed Page DTO (content, page, size, totalElements, totalPages, last).
- Task D3: Controller GET /api/users with validation on query params, defaults, and Problem+JSON on errors.
- Task D4: Security rules: permit ROLE_VIEWER & ROLE_ADMIN; 401/403 paths verified.
- Task D5: OpenAPI annotations (params, examples, schemas) + group docs.
- Task D6: Demo profile config (basic auth creds from env) + seed data migration (Flyway Vx__seed_users.sql).

### 2. Tester (Manual Functional)
- Task T1: Matrix for pagination, sorting, filters (single & combined).
- Task T2: Security checks (401/403), negative param tests.
- Task T3: Data integrity (no sensitive fields), inactive behavior.
- Task T4: Swagger review against observed behavior.

### 3. Automation (CI/CD & Tests)
- Task A1: Unit tests (service & param validation) with JUnit 5.
- Task A2: Web layer tests (MockMvc) for 200/400/401/403.
- Task A3: Integration tests using Testcontainers MySQL for pagination & filters realism.
- Task A4: Contract tests: Postman collection or Spring Cloud Contract (publish openapi.json, validate in CI).
- Task A5: GitHub Actions: build, run tests, Jacoco coverage ≥ 80%.
- Task A6: Docker build & push to Docker Hub on main and tags; run container-based smoke (curl GET /api/users) in CI before publish.

### 4. Quality Assurance (Gates & Evidence)
- Task Q1: Update RTM mapping (Story → AC → Tests).
- Task Q2: Sonar/static analysis: no blocker/critical, acceptable code smells.
- Task Q3: Review logs for PII safety; check Problem+JSON shape.
- Task Q4: Review performance smoke report (k6/Gatling short run).
- Task Q5: DoD checklist sign-off and demo recording link attached to the Story.

## CI/CD Automation (reference YAML snippets)
- Build / Test / Coverage / Contract / Docker Push 
- File: `.github/workflows/ci.yml`
```yaml
name: CI
on: [push, pull_request]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: 'temurin', java-version: '17' }
      - name: Cache Maven
        uses: actions/cache@v4
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-mvn-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-mvn-
      - name: Build & Test
        run: mvn -B -DskipTests=false clean verify
      - name: Upload coverage
        if: always()
        uses: actions/upload-artifact@v4
        with: { name: jacoco-report, path: target/site/jacoco }

  docker:
    needs: build-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/')
    steps:
      - uses: actions/checkout@v4
      - name: Set image tag
        id: meta
        run: |
          if [[ "${GITHUB_REF}" == refs/tags/* ]]; then
            TAG="${GITHUB_REF#refs/tags/}"
          else
            TAG="latest"
          fi
          echo "tag=$TAG" >> $GITHUB_OUTPUT
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Build
        run: docker build -t zhamri/user-api:${{ steps.meta.outputs.tag }} .
      - name: Container smoke (demo profile, ephemeral DB)
        run: |
          docker run -d --name db -e MYSQL_DATABASE=cmsdb -e MYSQL_ROOT_PASSWORD=pw mysql:8.2
          sleep 15
          docker run -d --name api --link db -p 8080:8080 \
            -e SPRING_PROFILES_ACTIVE=demo \
            -e SPRING_DATASOURCE_URL="jdbc:mysql://db:3306/cmsdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC" \
            -e SPRING_DATASOURCE_USERNAME=root \
            -e SPRING_DATASOURCE_PASSWORD=pw \
            zhamri/user-api:${{ steps.meta.outputs.tag }}
          sleep 15
          curl -f http://localhost:8080/actuator/health
          curl -f -u viewer:password "http://localhost:8080/api/users?page=0&size=1"
      - name: Push
        run: docker push zhamri/user-api:${{ steps.meta.outputs.tag }}
```

## Definition of Ready (DoR)
- Story value & goal clear; filters & defaults listed
- Error model decided (Problem+JSON)
- Security roles/rules agreed
- Test data approach defined (seed migration)
- CI secrets configured (Docker Hub creds, optional Sonar token)

## Definition of Done (DoD)
- All ACs pass (manual + automated)
- Unit + integration coverage ≥ 80%, critical paths covered
- Contract (OpenAPI) current; Swagger OK
- CI green; Docker image smoke tested & pushed
- Sonar: no blocker/critical; QA sign-off + demo attached

## Quick Postman / curl samples
```
# defaults
curl -u viewer:password "http://localhost:8080/api/users"

# with query
curl -u viewer:password "http://localhost:8080/api/users?page=2&size=10&sort=created_at,asc&email=contains:uum.edu&category=academic"

# include inactive
curl -u viewer:password "http://localhost:8080/api/users?includeInactive=true"
```

## Try this (Other Endpoints)
```
POST /api/users (create)

GET /api/users (list + pagination + filters) ## refer the above example

GET /api/users/{id} (get one)

PUT /api/users/{id} (full update)

PATCH /api/users/{id} (partial update)

DELETE /api/users/{id} (soft delete optional)

POST /api/users/{id}/verify (mark email verified)
```

## References:
1. https://en.wikipedia.org/wiki/User_story
1. https://www.atlassian.com/agile/project-management/user-stories