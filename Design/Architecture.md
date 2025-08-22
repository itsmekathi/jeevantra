# Product One-Liner

An all‑in‑one wellness companion that unifies **health metrics**, **workouts**, and **daily habits/routines** into a single, adaptive system that surfaces correlations like *“On days you sleep ≥7h, your workout volume ↑12% and water intake ↑20%.”*

---

## High-Level Architecture

**Tech choices (aligned to your strengths):**

* **Frontend**: **Angular 18** + **Capacitor** → mobile (iOS/Android) + PWA from one codebase
* **Backend**: **.NET 8 Web API** (Minimal APIs or Controllers)
* **Auth**: **Azure AD B2C** or **Firebase Auth** (email/OTP + social)
* **Database**: **PostgreSQL** (optionally TimescaleDB extension for time-series optimizations)
* **Caching/Queues/Scheduling**: **Redis** for cache + pub/sub, **Hangfire** (or Quartz.NET) for background jobs
* **Object Storage**: **Azure Blob Storage** (or S3) for images/exports
* **Analytics/Insights**: Background workers compute correlations and daily rollups
* **Integrations**: Google Fit, Apple HealthKit (via device sync service)
* **Observability**: Serilog + OpenTelemetry (traces/metrics), Grafana/Seq for logs

### Logical Components

1. **API Gateway / Web API**: Auth, rate limits, REST endpoints
2. **Ingestion Service**: Pulls/syncs data from HealthKit/Google Fit; normalizes to internal schema
3. **Command/Query Layer**: CQRS separation for writes vs reads; Dapper/EF Core for data access
4. **Analytics Worker**: Nightly jobs → daily summaries, streaks, PRs, correlations
5. **Notifications Service**: Schedules smart reminders (push/email)
6. **Frontends**: Angular+Capacitor app; Admin dashboard (Angular web) for content/rules

### Deployment Topology

* **API & Workers** on containers (Docker) → **Azure App Service** or **AKS**
* **PostgreSQL** managed (Azure Database for PostgreSQL)
* **Redis** managed (Azure Cache for Redis)
* **Storage** on Azure Blob

---

## Domain Model Overview

Three main domains:

* **Health** (sleep, steps, calories, water, weight, HR, BP)
* **Exercise** (workouts, exercises, sets, PRs)
* **Habit/Routine** (habits, routines, streaks)# Product One-Liner

An all‑in‑one wellness companion that unifies **health metrics**, **workouts**, and **daily habits/routines** into a single, adaptive system that surfaces correlations like *“On days you sleep ≥7h, your workout volume ↑12% and water intake ↑20%.”*

---

## High-Level Architecture

**Tech choices (aligned to your strengths):**

* **Frontend**: **Angular 18** + **Capacitor** → mobile (iOS/Android) + PWA from one codebase
* **Backend**: **.NET 8 Web API** (Minimal APIs or Controllers)
* **Auth**: **Azure AD B2C** or **Firebase Auth** (email/OTP + social)
* **Database**: **PostgreSQL** (optionally TimescaleDB extension for time-series optimizations)
* **Caching/Queues/Scheduling**: **Redis** for cache + pub/sub, **Hangfire** (or Quartz.NET) for background jobs
* **Object Storage**: **Azure Blob Storage** (or S3) for images/exports
* **Analytics/Insights**: Background workers compute correlations and daily rollups
* **Integrations**: Google Fit, Apple HealthKit (via device sync service)
* **Observability**: Serilog + OpenTelemetry (traces/metrics), Grafana/Seq for logs

### Logical Components

1. **API Gateway / Web API**: Auth, rate limits, REST endpoints
2. **Ingestion Service**: Pulls/syncs data from HealthKit/Google Fit; normalizes to internal schema
3. **Command/Query Layer**: CQRS separation for writes vs reads; Dapper/EF Core for data access
4. **Analytics Worker**: Nightly jobs → daily summaries, streaks, PRs, correlations
5. **Notifications Service**: Schedules smart reminders (push/email)
6. **Frontends**: Angular+Capacitor app; Admin dashboard (Angular web) for content/rules

### Deployment Topology

* **API & Workers** on containers (Docker) → **Azure App Service** or **AKS**
* **PostgreSQL** managed (Azure Database for PostgreSQL)
* **Redis** managed (Azure Cache for Redis)
* **Storage** on Azure Blob

---

## Domain Model Overview

Three main domains:

* **Health** (sleep, steps, calories, water, weight, HR, BP)
* **Exercise** (workouts, exercises, sets, PRs)
* **Habit/Routine** (habits, routines, streaks)

**Key concept:** Everything is **time‑series** (timestamped events). We compute **DailySummary** per user/day that stitches health + exercise + habits.

---

## Database Schema (PostgreSQL)

> Conventions: `id` UUID PK, `created_at`/`updated_at` UTC, soft delete via `deleted_at` nullable. Composite indexes on `(user_id, occurred_at)` for time-series.

### Users & Auth

* **users**

  * id (uuid, pk)
  * email (citext, unique)
  * display\_name (text)
  * country (text)
  * tz (text, e.g., Asia/Kolkata)
  * auth\_provider (text)
  * created\_at, updated\_at

* **user\_profiles**

  * id (uuid, pk)
  * user\_id (fk → users)
  * gender (text)
  * dob (date)
  * height\_cm (numeric)
  * activity\_level (enum: sedentary…athlete)
  * goal (enum: lose\_weight/maintain/gain/performance)

* **oauth\_connections**

  * id, user\_id
  * provider (enum: google\_fit, apple\_health)
  * access\_token (encrypted), refresh\_token (encrypted), expires\_at (timestamptz)

### Health

* **health\_metrics** (generic KV for flexible metrics)

  * id, user\_id
  * metric (enum/text: steps, calories\_active, hr\_avg, hr\_rest, bp\_sys, bp\_dia, spo2, stress, hrv, temp, etc.)
  * value\_num (numeric)
  * occurred\_at (timestamptz)
  * source (enum: manual, device, integration)
  * UNIQUE(user\_id, metric, occurred\_at)
  * INDEX(user\_id, occurred\_at DESC)

* **sleep\_sessions**

  * id, user\_id
  * start\_at, end\_at (timestamptz)
  * duration\_min (int)
  * quality\_score (int 0–100)
  * stages\_json (jsonb)
  * source
  * INDEX(user\_id, start\_at DESC)

* **water\_logs**

  * id, user\_id
  * ml (int)
  * occurred\_at
  * INDEX(user\_id, occurred\_at DESC)

* **weight\_logs**

  * id, user\_id
  * weight\_kg (numeric)
  * body\_fat\_pct (numeric, null)
  * occurred\_at
  * INDEX(user\_id, occurred\_at DESC)

* **nutrition\_entries** (optional MVP+)

  * id, user\_id
  * meal\_type (enum: breakfast/lunch/dinner/snack)
  * calories (int), protein\_g, carbs\_g, fat\_g
  * notes (text), occurred\_at

### Exercise

* **exercises** (catalog)

  * id
  * name (text)
  * muscle\_group (enum)
  * equipment (enum)
  * is\_bodyweight (bool)

* **workouts**

  * id, user\_id
  * title (text)
  * type (enum: strength, cardio, yoga, hiit)
  * start\_at, end\_at
  * perceived\_exertion (int 1–10)
  * notes (text)
  * INDEX(user\_id, start\_at DESC)

* **workout\_exercises**

  * id, workout\_id (fk), exercise\_id (fk)
  * sequence (int)

* **exercise\_sets**

  * id, workout\_exercise\_id (fk)
  * set\_number (int)
  * reps (int, null if cardio)
  * weight\_kg (numeric, null)
  * distance\_m (int, null)
  * duration\_sec (int, null)
  * rpe (int, null)

* **pr\_records** (personal records)

  * id, user\_id, exercise\_id
  * metric (enum: 1RM, max\_reps, fastest\_km, longest\_run, etc.)
  * value\_num, occurred\_at
  * UNIQUE(user\_id, exercise\_id, metric)

### Habits & Routines

* **habits**

  * id, user\_id
  * title (text)
  * description (text)
  * frequency (enum: daily, weekly, custom)
  * target\_per\_period (int)
  * reminder\_time\_local (time, null)
  * color (text)
  * active (bool)

* **habit\_logs**

  * id, habit\_id, user\_id
  * occurred\_at
  * status (enum: done, skipped)
  * notes (text)
  * UNIQUE(habit\_id, occurred\_at::date)
  * INDEX(user\_id, occurred\_at DESC)

* **routines**

  * id, user\_id
  * name (text) e.g., Morning, Evening
  * schedule (enum: daily/weekday/custom)
  * start\_window (time), end\_window (time)

* **routine\_items**

  * id, routine\_id
  * title (text)
  * type (enum: habit, exercise, note, timer)
  * linked\_habit\_id (fk, null)
  * duration\_min (int, null)
  * sequence (int)

* **routine\_logs**

  * id, routine\_id, user\_id
  * date (date)
  * completed\_pct (numeric)

### Summaries, Insights & Gamification

* **daily\_summary**

  * id, user\_id, date (date)
  * sleep\_min, steps, active\_cal, water\_ml, weight\_kg
  * workout\_count, total\_volume\_kg, cardio\_duration\_min
  * habits\_done, habits\_total, streak\_longest
  * health\_score (0–100)
  * INDEX(user\_id, date DESC)

* **correlations** (precomputed)

  * id, user\_id
  * lhs\_metric (text), rhs\_metric (text)
  * window\_days (int)
  * method (text: pearson/spearman)
  * coeff (numeric), p\_value (numeric)
  * last\_computed\_at

* **badges** (catalog) / **user\_badges** (progress)

  * badges: id, code, name, criteria\_json
  * user\_badges: id, user\_id, badge\_id, earned\_at

* **reminders** / **notification\_tokens**

  * reminders: id, user\_id, type (habit, routine, water), payload\_json, schedule\_cron
  * notification\_tokens: id, user\_id, platform, token

---

## API Design (REST, versioned `/api/v1`)

### Auth

* `POST /auth/register` {email, password}
* `POST /auth/login` → JWT
* `POST /auth/oauth/:provider/callback`

### Health

* `POST /health/metrics` (bulk upsert) \[{metric, value, occurredAt, source}]
* `GET /health/metrics?metric=steps&from=&to=&tz=`
* `POST /sleep` {startAt, endAt, qualityScore}
* `POST /water` {ml, occurredAt}
* `POST /weight` {weightKg, bodyFatPct, occurredAt}

### Exercise

* `GET /exercises` (catalog)
* `POST /workouts` {title, type, startAt, ...}
* `POST /workouts/{id}/exercises` \[{exerciseId, sequence}]
* `POST /workouts/{id}/sets` \[{workoutExerciseId, reps, weightKg, ...}]
* `GET /workouts?from=&to=`
* `GET /prs` (personal records)

### Habits & Routines

* `POST /habits` {title, frequency, targetPerPeriod, reminderTime}
* `POST /habits/{id}/log` {occurredAt, status}
* `GET /habits?includeLogs=true&from=&to=`
* `POST /routines` {name, schedule, items\[]}
* `POST /routines/{id}/log` {date, completedPct}

### Summary/Insights

* `GET /summary/daily?from=&to=`
* `GET /insights/correlations` (returns top N interesting pairs)

---

## Indexing & Performance Notes

* Create composite indexes:

  * `health_metrics (user_id, metric, occurred_at DESC)`
  * `workouts (user_id, start_at DESC)`
  * `habit_logs (user_id, occurred_at DESC)`
  * `daily_summary (user_id, date DESC)`
* Partition large tables by month on `occurred_at` (native partitioning) if DAU grows.
* Use **Timescale hypertables** for `health_metrics` if high-volume device sync.

---

## Data Flow & Jobs

1. **Real-time logging** (user actions) → write to DB → push events to Redis Pub/Sub (`UserLoggedHabit`, `WorkoutCompleted`).
2. **Nightly rollup job**:

   * Compute `daily_summary`
   * Update streaks and PRs
   * Recompute `health_score` (weighted composite)
3. **Weekly insight job**:

   * Run correlations over last 30/60/90 days
   * Persist to `correlations` table
4. **Reminder scheduler**:

   * Expand `reminders.schedule_cron` to concrete pushes based on user TZ

---

## Health Score (example)

```
health_score = clamp(  
  0.3 * sleep_component +   
  0.25 * activity_component +  
  0.2 * hydration_component +  
  0.15 * routine_component +  
  0.1 * nutrition_component, 0, 100)
```

Each component maps raw metrics into 0–100 via piecewise linear functions (configurable per user goal).

---

## Wireframes (MVP)

> Text wireframes are approximate; use as a starting point for Figma.

### 1) **Home / Dashboard**

```
┌──────────────────────────────────────────┐
│  Good evening, Kathir!     [⚙️]         │
│  Health Score ●●●●●○ 82                 │
│  Rings: Sleep ○●●  Steps ●●○  Water ○●○ │
├──────────────────────────────────────────┤
│  Today                                  │
│  ✓ Workout: Upper Body      45m         │
│  ✓ Habit: Meditate          10m         │
│  ○ Water: 1200 / 2500 ml                │
│  ○ Sleep last night: 6h 40m             │
├──────────────────────────────────────────┤
│  Quick Log:  [Water] [Weight] [Habit]   │
└──────────────────────────────────────────┘
```

### 2) **Planner (Calendar)**

```
┌───────────── July 2025 ────────────────┐
│ Su Mo Tu We Th Fr Sa                   │
│  -  1  2  3  4  5  6                   │
│  7  8  9 10 11 12 13                   │
│ 14 15 16 17 18 19 20                   │
│ 21 22 23 24 25 26 27                   │
│ 28 29 30 31                            │
├────────────────────────────────────────┤
│ Selected Day: Thu 17                   │
│ • Workout: Push Day 7:00–7:45          │
│ • Habits (4/6)                         │
│ • Reminders                            │
└────────────────────────────────────────┘
```

### 3) **Workout Logger**

```
┌ Upper Body (Strength)  07:05 → 07:52 ┐
│ Bench Press                             │
│  Set 1  8 reps  50 kg  [±]              │
│  Set 2  8 reps  50 kg  [±]              │
│  Set 3  6 reps  55 kg  [±]              │
│ [Add Exercise] [Finish Workout]         │
└─────────────────────────────────────────┘
```

### 4) **Habit Tracker (Streaks)**

```
┌──────────── Habits Today (4/6) ────────┐
│ [✓] Meditate (10m)  🔥 12-day streak    │
│ [ ] Read (20m)                          │
│ [✓] Water (2500 ml)                     │
│ [ ] Journaling (5m)                     │
└─────────────────────────────────────────┘
```

### 5) **Add Quick Entry**

```
┌ Quick Log ─────────────────────────────┐
│ Type: (Water / Weight / Habit / Sleep) │
│ Value: [       ] Units                 │
│ Time:  [ Now ▼ ]                       │
│ [Save]                                  │
└─────────────────────────────────────────┘
```

### 6) **Insights**

```
┌──────────── Insights ──────────────────┐
│ Correlations                           │
│ • Sleep ≥7h ↔ Workout Volume  +12%     │
│ • Meditation days ↔ Sleep Score +8%    │
│ PRs                                    │
│ • Bench Press 1RM +2.5 kg              │
└─────────────────────────────────────────┘
```

---

## Angular App Structure (Monorepo suggestion)

```
apps/
  mobile-pwa/ (Angular + Capacitor)
  admin-web/
libs/
  ui/ (design system components)
  api/ (typed SDK generated via NSwag from .NET OpenAPI)
  state/ (NgRx or Signals stores)
```

**Key modules:**

* `dashboard` (summary widgets)
* `planner` (calendar + scheduling)
* `workouts` (logger, PRs)
* `habits` (streaks, reminders)
* `health` (sleep, water, weight)
* `insights` (charts)

---

## .NET API Structure

```
src/
  Api/ (Minimal APIs / Controllers)
  Application/ (CQRS handlers, validation with FluentValidation)
  Domain/ (entities, value objects)
  Infrastructure/ (EF Core, Dapper, Redis, Hangfire)
  Workers/ (AnalyticsWorker, IngestionWorker)
```

**Cross-cutting:**

* Global exception handling + problem details (RFC7807)
* Idempotency keys for bulk ingest
* Pagination & continuation tokens for time-series queries

---

## Example Entities (C# Pocos)

```csharp
public record HealthMetric(Guid Id, Guid UserId, string Metric, decimal Value, DateTimeOffset OccurredAt, string Source);
public class Workout { public Guid Id {get;set;} public Guid UserId {get;set;} public string Type {get;set;} = "strength"; public DateTimeOffset StartAt {get;set;} public DateTimeOffset? EndAt {get;set;} }
public class Habit { public Guid Id {get;set;} public Guid UserId {get;set;} public string Title {get;set;} = string.Empty; public string Frequency {get;set;} = "daily"; public TimeOnly? ReminderTime {get;set;} }
```

---

## Analytics: How to Compute Correlations

* Pull last 90 days `daily_summary`
* Normalize metrics per user (z-scores) to remove scale bias
* Compute Pearson/Spearman; only display if `|coeff| ≥ 0.25` and `p < 0.05`
* Cache results in `correlations`

---

## Notifications Strategy

* Quiet hours respected per user TZ
* Habit reminders: one nudge + one gentle follow‑up if not completed
* Smart water pacing: split daily goal into equal blocks across awake window

---

## Security & Privacy

* PII encryption at rest (email, tokens)
* Token vault for OAuth refresh tokens
* Data export (JSON/CSV) + account deletion (GDPR-style)

---

## MVP Scope (8–10 weeks indicative build plan)

**Weeks 1–2**: Auth, user profile, habits CRUD + logs + streaks

**Weeks 3–4**: Workouts (strength logger with sets/reps), exercises catalog

**Weeks 5–6**: Health basics (water, weight, sleep sessions), dashboard summaries

**Weeks 7–8**: DailySummary rollups, insights v1, reminders, PWA build

**Weeks 9–10**: Polish, analytics v2, PR tracking, App Store/Play deploy

---

## Next Steps

1. Confirm name + brand tone (e.g., **Ojas** or **Niyam**)
2. Create OpenAPI spec first → generate Angular SDK via NSwag
3. Scaffold DB with migrations + seed data (exercise catalog)
4. Ship a **Habits + Water + Strength Logger** MVP

---

*Happy to convert this into a real OpenAPI YAML + EF Core migration set and a clickable Figma draft next.*


**Key concept:** Everything is **time‑series** (timestamped events). We compute **DailySummary** per user/day that stitches health + exercise + habits.

---

## Database Schema (PostgreSQL)

> Conventions: `id` UUID PK, `created_at`/`updated_at` UTC, soft delete via `deleted_at` nullable. Composite indexes on `(user_id, occurred_at)` for time-series.

### Users & Auth

* **users**

  * id (uuid, pk)
  * email (citext, unique)
  * display\_name (text)
  * country (text)
  * tz (text, e.g., Asia/Kolkata)
  * auth\_provider (text)
  * created\_at, updated\_at

* **user\_profiles**

  * id (uuid, pk)
  * user\_id (fk → users)
  * gender (text)
  * dob (date)
  * height\_cm (numeric)
  * activity\_level (enum: sedentary…athlete)
  * goal (enum: lose\_weight/maintain/gain/performance)

* **oauth\_connections**

  * id, user\_id
  * provider (enum: google\_fit, apple\_health)
  * access\_token (encrypted), refresh\_token (encrypted), expires\_at (timestamptz)

### Health

* **health\_metrics** (generic KV for flexible metrics)

  * id, user\_id
  * metric (enum/text: steps, calories\_active, hr\_avg, hr\_rest, bp\_sys, bp\_dia, spo2, stress, hrv, temp, etc.)
  * value\_num (numeric)
  * occurred\_at (timestamptz)
  * source (enum: manual, device, integration)
  * UNIQUE(user\_id, metric, occurred\_at)
  * INDEX(user\_id, occurred\_at DESC)

* **sleep\_sessions**

  * id, user\_id
  * start\_at, end\_at (timestamptz)
  * duration\_min (int)
  * quality\_score (int 0–100)
  * stages\_json (jsonb)
  * source
  * INDEX(user\_id, start\_at DESC)

* **water\_logs**

  * id, user\_id
  * ml (int)
  * occurred\_at
  * INDEX(user\_id, occurred\_at DESC)

* **weight\_logs**

  * id, user\_id
  * weight\_kg (numeric)
  * body\_fat\_pct (numeric, null)
  * occurred\_at
  * INDEX(user\_id, occurred\_at DESC)

* **nutrition\_entries** (optional MVP+)

  * id, user\_id
  * meal\_type (enum: breakfast/lunch/dinner/snack)
  * calories (int), protein\_g, carbs\_g, fat\_g
  * notes (text), occurred\_at

### Exercise

* **exercises** (catalog)

  * id
  * name (text)
  * muscle\_group (enum)
  * equipment (enum)
  * is\_bodyweight (bool)

* **workouts**

  * id, user\_id
  * title (text)
  * type (enum: strength, cardio, yoga, hiit)
  * start\_at, end\_at
  * perceived\_exertion (int 1–10)
  * notes (text)
  * INDEX(user\_id, start\_at DESC)

* **workout\_exercises**

  * id, workout\_id (fk), exercise\_id (fk)
  * sequence (int)

* **exercise\_sets**

  * id, workout\_exercise\_id (fk)
  * set\_number (int)
  * reps (int, null if cardio)
  * weight\_kg (numeric, null)
  * distance\_m (int, null)
  * duration\_sec (int, null)
  * rpe (int, null)

* **pr\_records** (personal records)

  * id, user\_id, exercise\_id
  * metric (enum: 1RM, max\_reps, fastest\_km, longest\_run, etc.)
  * value\_num, occurred\_at
  * UNIQUE(user\_id, exercise\_id, metric)

### Habits & Routines

* **habits**

  * id, user\_id
  * title (text)
  * description (text)
  * frequency (enum: daily, weekly, custom)
  * target\_per\_period (int)
  * reminder\_time\_local (time, null)
  * color (text)
  * active (bool)

* **habit\_logs**

  * id, habit\_id, user\_id
  * occurred\_at
  * status (enum: done, skipped)
  * notes (text)
  * UNIQUE(habit\_id, occurred\_at::date)
  * INDEX(user\_id, occurred\_at DESC)

* **routines**

  * id, user\_id
  * name (text) e.g., Morning, Evening
  * schedule (enum: daily/weekday/custom)
  * start\_window (time), end\_window (time)

* **routine\_items**

  * id, routine\_id
  * title (text)
  * type (enum: habit, exercise, note, timer)
  * linked\_habit\_id (fk, null)
  * duration\_min (int, null)
  * sequence (int)

* **routine\_logs**

  * id, routine\_id, user\_id
  * date (date)
  * completed\_pct (numeric)

### Summaries, Insights & Gamification

* **daily\_summary**

  * id, user\_id, date (date)
  * sleep\_min, steps, active\_cal, water\_ml, weight\_kg
  * workout\_count, total\_volume\_kg, cardio\_duration\_min
  * habits\_done, habits\_total, streak\_longest
  * health\_score (0–100)
  * INDEX(user\_id, date DESC)

* **correlations** (precomputed)

  * id, user\_id
  * lhs\_metric (text), rhs\_metric (text)
  * window\_days (int)
  * method (text: pearson/spearman)
  * coeff (numeric), p\_value (numeric)
  * last\_computed\_at

* **badges** (catalog) / **user\_badges** (progress)

  * badges: id, code, name, criteria\_json
  * user\_badges: id, user\_id, badge\_id, earned\_at

* **reminders** / **notification\_tokens**

  * reminders: id, user\_id, type (habit, routine, water), payload\_json, schedule\_cron
  * notification\_tokens: id, user\_id, platform, token

---

## API Design (REST, versioned `/api/v1`)

### Auth

* `POST /auth/register` {email, password}
* `POST /auth/login` → JWT
* `POST /auth/oauth/:provider/callback`

### Health

* `POST /health/metrics` (bulk upsert) \[{metric, value, occurredAt, source}]
* `GET /health/metrics?metric=steps&from=&to=&tz=`
* `POST /sleep` {startAt, endAt, qualityScore}
* `POST /water` {ml, occurredAt}
* `POST /weight` {weightKg, bodyFatPct, occurredAt}

### Exercise

* `GET /exercises` (catalog)
* `POST /workouts` {title, type, startAt, ...}
* `POST /workouts/{id}/exercises` \[{exerciseId, sequence}]
* `POST /workouts/{id}/sets` \[{workoutExerciseId, reps, weightKg, ...}]
* `GET /workouts?from=&to=`
* `GET /prs` (personal records)

### Habits & Routines

* `POST /habits` {title, frequency, targetPerPeriod, reminderTime}
* `POST /habits/{id}/log` {occurredAt, status}
* `GET /habits?includeLogs=true&from=&to=`
* `POST /routines` {name, schedule, items\[]}
* `POST /routines/{id}/log` {date, completedPct}

### Summary/Insights

* `GET /summary/daily?from=&to=`
* `GET /insights/correlations` (returns top N interesting pairs)

---

## Indexing & Performance Notes

* Create composite indexes:

  * `health_metrics (user_id, metric, occurred_at DESC)`
  * `workouts (user_id, start_at DESC)`
  * `habit_logs (user_id, occurred_at DESC)`
  * `daily_summary (user_id, date DESC)`
* Partition large tables by month on `occurred_at` (native partitioning) if DAU grows.
* Use **Timescale hypertables** for `health_metrics` if high-volume device sync.

---

## Data Flow & Jobs

1. **Real-time logging** (user actions) → write to DB → push events to Redis Pub/Sub (`UserLoggedHabit`, `WorkoutCompleted`).
2. **Nightly rollup job**:

   * Compute `daily_summary`
   * Update streaks and PRs
   * Recompute `health_score` (weighted composite)
3. **Weekly insight job**:

   * Run correlations over last 30/60/90 days
   * Persist to `correlations` table
4. **Reminder scheduler**:

   * Expand `reminders.schedule_cron` to concrete pushes based on user TZ

---

## Health Score (example)

```
health_score = clamp(  
  0.3 * sleep_component +   
  0.25 * activity_component +  
  0.2 * hydration_component +  
  0.15 * routine_component +  
  0.1 * nutrition_component, 0, 100)
```

Each component maps raw metrics into 0–100 via piecewise linear functions (configurable per user goal).

---

## Wireframes (MVP)

> Text wireframes are approximate; use as a starting point for Figma.

### 1) **Home / Dashboard**

```
┌──────────────────────────────────────────┐
│  Good evening, Kathir!     [⚙️]         │
│  Health Score ●●●●●○ 82                 │
│  Rings: Sleep ○●●  Steps ●●○  Water ○●○ │
├──────────────────────────────────────────┤
│  Today                                  │
│  ✓ Workout: Upper Body      45m         │
│  ✓ Habit: Meditate          10m         │
│  ○ Water: 1200 / 2500 ml                │
│  ○ Sleep last night: 6h 40m             │
├──────────────────────────────────────────┤
│  Quick Log:  [Water] [Weight] [Habit]   │
└──────────────────────────────────────────┘
```

### 2) **Planner (Calendar)**

```
┌───────────── July 2025 ────────────────┐
│ Su Mo Tu We Th Fr Sa                   │
│  -  1  2  3  4  5  6                   │
│  7  8  9 10 11 12 13                   │
│ 14 15 16 17 18 19 20                   │
│ 21 22 23 24 25 26 27                   │
│ 28 29 30 31                            │
├────────────────────────────────────────┤
│ Selected Day: Thu 17                   │
│ • Workout: Push Day 7:00–7:45          │
│ • Habits (4/6)                         │
│ • Reminders                            │
└────────────────────────────────────────┘
```

### 3) **Workout Logger**

```
┌ Upper Body (Strength)  07:05 → 07:52 ┐
│ Bench Press                             │
│  Set 1  8 reps  50 kg  [±]              │
│  Set 2  8 reps  50 kg  [±]              │
│  Set 3  6 reps  55 kg  [±]              │
│ [Add Exercise] [Finish Workout]         │
└─────────────────────────────────────────┘
```

### 4) **Habit Tracker (Streaks)**

```
┌──────────── Habits Today (4/6) ────────┐
│ [✓] Meditate (10m)  🔥 12-day streak    │
│ [ ] Read (20m)                          │
│ [✓] Water (2500 ml)                     │
│ [ ] Journaling (5m)                     │
└─────────────────────────────────────────┘
```

### 5) **Add Quick Entry**

```
┌ Quick Log ─────────────────────────────┐
│ Type: (Water / Weight / Habit / Sleep) │
│ Value: [       ] Units                 │
│ Time:  [ Now ▼ ]                       │
│ [Save]                                  │
└─────────────────────────────────────────┘
```

### 6) **Insights**

```
┌──────────── Insights ──────────────────┐
│ Correlations                           │
│ • Sleep ≥7h ↔ Workout Volume  +12%     │
│ • Meditation days ↔ Sleep Score +8%    │
│ PRs                                    │
│ • Bench Press 1RM +2.5 kg              │
└─────────────────────────────────────────┘
```

---

## Angular App Structure (Monorepo suggestion)

```
apps/
  mobile-pwa/ (Angular + Capacitor)
  admin-web/
libs/
  ui/ (design system components)
  api/ (typed SDK generated via NSwag from .NET OpenAPI)
  state/ (NgRx or Signals stores)
```

**Key modules:**

* `dashboard` (summary widgets)
* `planner` (calendar + scheduling)
* `workouts` (logger, PRs)
* `habits` (streaks, reminders)
* `health` (sleep, water, weight)
* `insights` (charts)

---

## .NET API Structure

```
src/
  Api/ (Minimal APIs / Controllers)
  Application/ (CQRS handlers, validation with FluentValidation)
  Domain/ (entities, value objects)
  Infrastructure/ (EF Core, Dapper, Redis, Hangfire)
  Workers/ (AnalyticsWorker, IngestionWorker)
```

**Cross-cutting:**

* Global exception handling + problem details (RFC7807)
* Idempotency keys for bulk ingest
* Pagination & continuation tokens for time-series queries

---

## Example Entities (C# Pocos)

```csharp
public record HealthMetric(Guid Id, Guid UserId, string Metric, decimal Value, DateTimeOffset OccurredAt, string Source);
public class Workout { public Guid Id {get;set;} public Guid UserId {get;set;} public string Type {get;set;} = "strength"; public DateTimeOffset StartAt {get;set;} public DateTimeOffset? EndAt {get;set;} }
public class Habit { public Guid Id {get;set;} public Guid UserId {get;set;} public string Title {get;set;} = string.Empty; public string Frequency {get;set;} = "daily"; public TimeOnly? ReminderTime {get;set;} }
```

---

## Analytics: How to Compute Correlations

* Pull last 90 days `daily_summary`
* Normalize metrics per user (z-scores) to remove scale bias
* Compute Pearson/Spearman; only display if `|coeff| ≥ 0.25` and `p < 0.05`
* Cache results in `correlations`

---

## Notifications Strategy

* Quiet hours respected per user TZ
* Habit reminders: one nudge + one gentle follow‑up if not completed
* Smart water pacing: split daily goal into equal blocks across awake window

---

## Security & Privacy

* PII encryption at rest (email, tokens)
* Token vault for OAuth refresh tokens
* Data export (JSON/CSV) + account deletion (GDPR-style)

---

## MVP Scope (8–10 weeks indicative build plan)

**Weeks 1–2**: Auth, user profile, habits CRUD + logs + streaks

**Weeks 3–4**: Workouts (strength logger with sets/reps), exercises catalog

**Weeks 5–6**: Health basics (water, weight, sleep sessions), dashboard summaries

**Weeks 7–8**: DailySummary rollups, insights v1, reminders, PWA build

**Weeks 9–10**: Polish, analytics v2, PR tracking, App Store/Play deploy

---

## Next Steps

1. Confirm name + brand tone (e.g., **Ojas** or **Niyam**)
2. Create OpenAPI spec first → generate Angular SDK via NSwag
3. Scaffold DB with migrations + seed data (exercise catalog)
4. Ship a **Habits + Water + Strength Logger** MVP

---

*Happy to convert this into a real OpenAPI YAML + EF Core migration set and a clickable Figma draft next.*
