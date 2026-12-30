<div align="center">
  <img src="public/logo.jpeg" alt="YojanaBasket logo" width="150" />
  <h1>YojanaBasket</h1>
  <p><strong>All Government Schemes, One Platform</strong></p>
  <p>Discover Central and State welfare schemes, explore eligibility criteria, and find official application links from one citizen-focused portal.</p>
  <p>
    <img src="https://img.shields.io/badge/Node.js-18.18%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 18.18 or later" />
    <img src="https://img.shields.io/badge/Express-5.x-000000?logo=express&logoColor=white" alt="Express 5" />
    <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/ORM-Prisma-2D3748?logo=prisma&logoColor=white" alt="Prisma" />
    <img src="https://img.shields.io/badge/Status-Development-orange" alt="Development status" />
  </p>
</div>

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Application architecture](#application-architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Environment configuration](#environment-configuration)
- [Database setup](#database-setup)
- [Running the application](#running-the-application)
- [API reference](#api-reference)
- [Scheme catalogue format](#scheme-catalogue-format)
- [Deployment](#deployment)
- [Known limitations and production checklist](#known-limitations-and-production-checklist)
- [Contributing](#contributing)
- [License](#license)

## Overview

**YojanaBasket** is a government-welfare scheme discovery portal. It brings a curated JSON catalogue of Central and State government schemes into a single web interface, where visitors can browse, search, filter and read scheme details before following the scheme's official link.

The application combines a static browser-based frontend with an Express API. PostgreSQL, accessed through Prisma, stores citizen account information and other application records. An optional Gemini integration powers the Sarthi assistant; when no Gemini key is configured, the server falls back to a small set of local keyword-based scheme responses.

The supplied repository contains **112 scheme records** in `src/data/schemes.json`. The server checks this file before the smaller root-level `schemes.json` file, so `src/data/schemes.json` is the primary catalogue for the supplied project.

> **Project status:** This repository is suitable for development and demonstration. Review the implementation notes in [Known limitations and production checklist](#known-limitations-and-production-checklist) before using it with real citizens or deploying it publicly.

## Features

| Area | Included functionality |
|---|---|
| Scheme discovery | Browse scheme cards, open scheme details, search by scheme name, Hindi name, description or ministry, and filter by category or state. |
| Scheme information | Display scheme descriptions, benefits, required documents, eligibility fields and the configured official website link. |
| Eligibility matching | API-side filtering using available profile attributes such as age, gender, state, caste, annual income, disability status and category. |
| Bilingual interface | English and Hindi interface translations, with the selected language stored in browser local storage. |
| Voice features | Browser speech recognition for voice-assisted search and browser text-to-speech for listening to Sarthi responses. Availability depends on browser and installed voice support. |
| Sarthi assistant | Optional Gemini 2.5 Flash response generation, with a limited local keyword fallback when the API key is not configured or the live request fails. |
| Citizen registration | Email OTP registration flow, password hashing with `bcryptjs`, and login using a username, email address or mobile number. |
| Citizen dashboard | A dashboard interface for showing scheme recommendations and a registered-scheme panel. See the implementation notes for current persistence limitations. |
| Admin interface | Admin login screen and a form that adds scheme records to the JSON catalogue. The current API does not enforce admin authorization; do not expose it publicly as-is. |
| Contact form | Contact inquiry endpoint backed by the Prisma `ContactMessage` model, once its database migration is applied. |

## Technology stack

### Frontend

- HTML5 for the home, citizen dashboard and admin pages.
- Vanilla JavaScript for page behaviour and API communication.
- Tailwind CSS loaded through its CDN build.
- Google Fonts and Material Symbols for typography and interface icons.
- Browser Web Speech APIs for speech recognition and speech synthesis where supported.

### Backend

- Node.js (the installed Prisma Client package requires Node.js 18.18 or later; Node.js 20 LTS is a good development target).
- Express 5 for HTTP routing and static-file serving.
- CommonJS module format.
- `bcryptjs` for password hashing and verification.
- `nodemailer` for email OTP delivery.
- `dotenv` for environment configuration.
- `cors` for Cross-Origin Resource Sharing middleware.
- Optional Google Gemini API integration through the server-side `GEMINI_API_KEY` setting.

### Data layer

- PostgreSQL database.
- Prisma ORM and Prisma Client 6.
- JSON files for the scheme catalogue.

## Application architecture

```mermaid
flowchart TD
    Citizen[Citizen / Admin browser]
    Pages[HTML, CSS and browser JavaScript\npublic/]
    API[Express application\nindex.js]
    Catalogue[JSON scheme catalogue\nsrc/data/schemes.json]
    DB[(PostgreSQL)]
    Email[SMTP email provider\nNodemailer]
    Gemini[Google Gemini API\noptional]

    Citizen --> Pages
    Pages -->|HTTP / JSON| API
    API -->|Read and filter| Catalogue
    API -->|Prisma Client| DB
    API -->|OTP email| Email
    API -->|Assistant prompt, when configured| Gemini
```

The frontend and API are served by the same Express application. Static files in `public/` are exposed from the site root, while JSON endpoints use the `/api` prefix.

## Repository structure

```text
Yojana_Basket-main/
├── config/
│   └── prisma.js                 # Shared Prisma Client instance
├── index.js                      # Express server, API routes and startup logic
├── package.json                  # Dependencies and npm scripts
├── package-lock.json
├── prisma/
│   ├── schema.prisma              # PostgreSQL data model
│   └── migrations/                # Committed SQL migrations
├── public/
│   ├── index.html                 # Main scheme discovery page
│   ├── dashboard.html             # Citizen dashboard
│   ├── admin.html                 # Admin interface
│   ├── logo.jpeg                  # Project logo
│   ├── icon.jpeg
│   ├── bg pic.png
│   └── js/
│       ├── auth.js                # Registration, OTP and login UI logic
│       ├── dashboard.js           # Recommendation dashboard logic
│       ├── lang.js                # English/Hindi translations
│       └── sarthi.js              # Assistant and speech-output logic
├── schemes.json                   # Smaller fallback scheme dataset
├── src/
│   └── data/
│       └── schemes.json           # Primary scheme catalogue (112 records)
└── vercel.json                    # Vercel Node function routing configuration
```

## Getting started

### Prerequisites

Install the following before starting:

- **Node.js 18.18 or later** and npm. Node.js 20 LTS is recommended.
- **PostgreSQL** (local installation or a hosted PostgreSQL database).
- An SMTP-enabled email account if you want to test email OTP registration.
- A Google Gemini API key only if you want live Sarthi responses. The assistant has a limited local fallback without it.

Check the installed versions:

```bash
node --version
npm --version
```

### 1. Get the source code

Clone the repository or extract the project archive, then move into the project directory:

```bash
git clone https://github.com/ankitraj2707/Yojana_Basket.git
cd Yojana_Basket
```

### 2. Install dependencies

```bash
npm install
```

Use `npm install` for the supplied snapshot. Its `package.json` and the root dependency ranges recorded in `package-lock.json` are not fully synchronized; `npm install` can reconcile the lockfile. Review the resulting lockfile change before committing it. After synchronizing the manifest and lockfile in your own branch, `npm ci` can be used for reproducible clean installs.

### 3. Configure environment variables

Create a `.env` file in the project root. Use the template below and replace the sample values with your own credentials:

```dotenv
# PostgreSQL
DATABASE_URL="postgresql://postgres:your_password@localhost:5432/yojana_basket?schema=public"
DIRECT_URL="postgresql://postgres:your_password@localhost:5432/yojana_basket?schema=public"

# Email OTP (Gmail example)
EMAIL_SERVICE="gmail"
EMAIL_USER="your-email@gmail.com"
EMAIL_PASS="your-gmail-app-password"

# Optional: live Sarthi assistant
GEMINI_API_KEY=""

# Optional: HTTP port (defaults to 5000)
PORT=5000
```

**Configuration notes**

- `DATABASE_URL` is the Prisma connection string used by the application.
- `DIRECT_URL` is also required by the Prisma datasource. For a local PostgreSQL installation, it can point to the same database as `DATABASE_URL`. For hosted databases, use the provider's direct, non-pooled connection string where applicable.
- The application defaults to Gmail as the Nodemailer service when `EMAIL_SERVICE` is omitted. For Gmail, use an App Password where required by your account's security settings; do not use your normal account password.
- `GEMINI_API_KEY` is optional. Without it, the server uses the local keyword-based assistant fallback.
- `PORT` is optional and defaults to `5000`.
- Never commit `.env` or publish database, SMTP or Gemini credentials.

### 4. Prepare the database

Create the PostgreSQL database named in your connection string, then generate Prisma Client and apply the migrations:

```bash
npx prisma generate
npm run migrate
```

The `migrate` script runs `prisma migrate dev`, which is intended for local development. The checked-in Prisma schema currently includes a `ContactMessage` model that is not yet represented in the committed migration history. Prisma may prompt to create a new migration for it; give that migration a descriptive name and commit the generated migration after reviewing it.

For a production database with a complete, reviewed migration history, use:

```bash
npx prisma migrate deploy
```

`migrate deploy` only applies migration files that are already committed; it does not generate the missing `ContactMessage` migration.

### 5. Start the server

Development mode (restarts the Node process when watched files change):

```bash
npm run dev
```

Standard start:

```bash
npm start
```

Open the application at:

- Main portal: [http://localhost:5000/](http://localhost:5000/)
- Citizen dashboard: [http://localhost:5000/dashboard.html](http://localhost:5000/dashboard.html)
- Admin interface: [http://localhost:5000/admin.html](http://localhost:5000/admin.html)

The database must be reachable for account-related functions. Email OTP registration also requires working SMTP credentials.

## Environment configuration

| Variable | Required? | Purpose |
|---|---:|---|
| `DATABASE_URL` | Yes for Prisma-backed features | PostgreSQL connection string. |
| `DIRECT_URL` | Yes for Prisma Client configuration | Direct PostgreSQL connection string used by the Prisma datasource. |
| `EMAIL_USER` | For email OTP | SMTP account username / sender address. |
| `EMAIL_PASS` | For email OTP | SMTP password or provider-specific app password. |
| `EMAIL_SERVICE` | No | Nodemailer service name; defaults to `gmail`. |
| `GEMINI_API_KEY` | No | Enables live Gemini 2.5 Flash responses in Sarthi. |
| `PORT` | No | HTTP port; defaults to `5000`. |

## Database setup

The Prisma schema currently defines these models:

| Model | Role in the data model |
|---|---|
| `UserProfile` | Citizen profile details such as name, email, age, state, caste, income, occupation and disability status. |
| `UserLogin` | User login identifiers and password hash, related one-to-one with `UserProfile`. |
| `AdminLogin` | Administrator login identifiers, password hash and role. |
| `SavedScheme` | A citizen-to-scheme saved-item relation. |
| `TrackedApplication` | A scheme application record with status and reference fields. |
| `UserDocument` | Metadata for documents associated with a citizen profile. |
| `SchemeFeedback` | A rating and optional comment for a scheme from a citizen. |
| `ContactMessage` | Contact form messages, mapped to the PostgreSQL table `contact_messages`. |

The presence of a model in `schema.prisma` does not necessarily mean the complete user workflow is implemented. In this snapshot, the saved-scheme, tracked-application, document and feedback models do not have corresponding REST API workflows. The `ContactMessage` model needs a migration generated and applied before the contact endpoints can reliably use its table.

## Running the application

### Useful npm scripts

| Command | Description |
|---|---|
| `npm start` | Start the Express server using `node index.js`. |
| `npm run dev` | Start the server with Node's watch mode. |
| `npm run build` | Generate Prisma Client. |
| `npm run generate` | Generate Prisma Client. |
| `npm run migrate` | Run `prisma migrate dev` for local development. |
| `npm run studio` | Open Prisma Studio to inspect the configured database. |

The `seed` script declared in `package.json` points to `prisma/seed.js`, but that file is not present in the supplied repository. The current startup code contains a separate admin bootstrap routine in `index.js`; see the security notes below before using it.

### Scheme catalogue endpoint example

Once the server is running, request health-related schemes for Bihar with a search term:

```bash
curl "http://localhost:5000/api/schemes?category=health&state=Bihar&search=ayushman"
```

### Eligibility recommendation example

The recommendation endpoint accepts a profile override object. Example:

```bash
curl -X POST "http://localhost:5000/api/schemes/recommend" \
  -H "Content-Type: application/json" \
  -d '{
    "profileOverrides": {
      "age": 25,
      "gender": "Male",
      "state": "Bihar",
      "caste": "General",
      "annualIncome": 250000,
      "disability": false,
      "category": "all"
    }
  }'
```

The endpoint returns `matchCount` and `eligibleSchemes`. Eligibility is determined from the fields present in each scheme record; it is an informational filter, not an official eligibility decision.

## API reference

All endpoints are served by the Express application. JSON request bodies should use `Content-Type: application/json`.

### Public catalogue and portal endpoints

| Method | Endpoint | Request / query fields | Purpose |
|---|---|---|---|
| `GET` | `/api/schemes` | Optional `category`, `state`, `gender`, `search` query parameters | Return scheme records filtered by the supplied criteria. |
| `GET` | `/api/about` | None | Return portal metadata and feature descriptions. Some governance figures in this response are hard-coded placeholders and should be verified before public use. |
| `POST` | `/api/schemes/recommend` | `username` and/or `profileOverrides` | Filter the scheme catalogue against the supplied or stored profile attributes. |
| `POST` | `/api/assistant/chat` | `messages` array; optional `userProfile` | Return a Sarthi response using Gemini when configured, otherwise use the local fallback. |
| `POST` | `/api/contact` | `name`, `mobileOrEmail`, `message`; optional `subject` | Save a contact inquiry through Prisma. Requires the `contact_messages` table to exist. |

### Authentication endpoints

| Method | Endpoint | Request body | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/user/register/initiate` | `name`, `username`, `emailId`, `mobileNumber`, `password` | Begin registration, hash the password and send an email OTP. |
| `POST` | `/api/auth/user/register/verify` | `verificationSessionId`, `verificationToken` | Verify the OTP and create the citizen profile and login record. |
| `POST` | `/api/auth/user/login` | `credential`, `password` | Authenticate using username, email or mobile number. |
| `POST` | `/api/auth/admin/login` | `credential`, `password` | Validate administrator credentials. The response is not a signed session token. |

Registration OTPs currently expire after three minutes and pending registration data is stored in the server process's memory.

### Admin endpoints

| Method | Endpoint | Request body | Purpose / current status |
|---|---|---|---|
| `POST` | `/api/admin/schemes/add` | Scheme JSON object; requires `name`, `category`, `description` | Adds a scheme to the in-memory list and writes the updated catalogue to a JSON file. Requires a writable filesystem. No server-side admin authorization is currently enforced. |
| `POST` | `/api/admin/schemes/update` | Scheme fields including `id` | Defined in the server, but currently not operational: it calls `prisma.scheme.update()` even though the Prisma schema does not define a `Scheme` model. |
| `GET` | `/api/admin/contact-messages` | None | Reads contact messages from the database. Requires the `contact_messages` table and currently has no server-side admin authorization check. |

### Scheme query parameters

| Parameter | Behaviour |
|---|---|
| `category` | Exact category match after lowercasing and trimming. Use `all` or omit it to include every category. |
| `state` | Includes schemes for the requested state and schemes marked `central` or `all`. |
| `gender` | Includes schemes matching the requested gender and schemes marked `all`. |
| `search` | Case-insensitive substring search across `name`, `hindiName`, `description` and `ministry`. |

## Scheme catalogue format

The server reads `src/data/schemes.json` first. Keep each entry as a JSON object using the existing field names and value types. A representative record looks like this:

```json
{
  "id": "pm-kisan",
  "name": "Pradhan Mantri Kisan Samman Nidhi",
  "hindiName": "प्रधानमंत्री किसान सम्मान निधि",
  "category": "farming",
  "description": "A short scheme description.",
  "ministry": "Ministry name",
  "benefits": "A concise description of the benefits.",
  "requiredDocuments": [
    "Aadhaar Card",
    "Bank Account Passbook"
  ],
  "minAge": 18,
  "maxAge": 100,
  "gender": "all",
  "state": "central",
  "caste": ["all"],
  "maxIncome": null,
  "requiresDisability": false,
  "officialLink": "https://example.gov.in/"
}
```

Field guidance:

- `id` should be a stable, unique identifier or slug.
- `category` should use a consistent category value; filters compare it as an exact string after normalization.
- `state` can be `central`, `all` or a state name consistent with the frontend and other records.
- Use `null` for an unspecified age or income limit.
- `gender` and `caste` are used by the recommendation filter. `caste` can be a string or an array in the current implementation.
- `requiredDocuments` should be an array of strings.
- `officialLink` should point to the relevant official government portal, not an unofficial guide.

When adding or editing records, verify the current scheme details, eligibility rules, deadlines and official link against the responsible government department. The catalogue is local project data and is not automatically synchronized with government portals.

## Deployment

A `vercel.json` file is included and configures `index.js` as a Vercel Node function. The project can therefore be used as a starting point for a Vercel deployment, provided the required environment variables and a reachable PostgreSQL database are configured in the deployment environment.

**The current implementation needs changes before serverless or production deployment:**

- OTP registration state is held in a process-local `Map`; it is not durable across restarts or separate serverless instances.
- The admin scheme-add endpoint writes to a local JSON file. Serverless filesystems are not a suitable persistent store for this data.
- Admin and contact-message endpoints do not perform server-side role/ownership authorization.
- The startup admin bootstrap uses a hard-coded password value in source code and updates that account during startup. Replace it with a controlled, one-time environment-based bootstrap or a secure administrative provisioning flow.
- Apply and verify all required database migrations, including the missing `ContactMessage` migration.

For production, use persistent storage for scheme records and OTP/session state, enforce authorization on every protected API route, move secrets into the hosting provider's secret manager, and use a production-grade session or token strategy.

## Known limitations and production checklist

The following points were identified by inspecting the supplied source archive. They are included so that the README does not imply functionality that the current code does not yet provide.

- [ ] **Add server-side authorization.** The admin page stores the returned admin details in browser local storage, but this is only a client-side UI gate. The scheme-add and contact-message endpoints do not validate an authenticated admin on the server.
- [ ] **Replace the local-storage "session token".** The user login flow stores profile data in `localStorage`; it does not issue or validate a signed session token or JWT.
- [ ] **Secure the OTP flow.** Pending OTP registrations are stored in memory, OTP values are written to server logs, and the current flow has no visible rate limit or attempt lockout. Use a persistent, expiring store and avoid logging verification codes.
- [ ] **Remove the hard-coded admin bootstrap.** `seedDefaultData()` in `index.js` hashes a password literal and upserts the same admin account at server startup. Use a one-time setup process and rotate any credentials that may have been used during development.
- [ ] **Fix the scheme update model.** `/api/admin/schemes/update` references `prisma.scheme`, but `schema.prisma` has no `Scheme` model or corresponding migration. Either add the model and migration or update this route to edit the JSON catalogue consistently.
- [ ] **Create the contact-message migration.** `ContactMessage` exists in `schema.prisma`, but no committed migration creates the mapped `contact_messages` table. Generate, review and commit a migration before relying on the contact form or admin inbox.
- [ ] **Align recommendation request/response contracts.** `public/js/dashboard.js` expects an `autofilledProfile` field from `/api/schemes/recommend`; the current API response does not return that field. The dashboard also passes `user.username`, although the login UI stores the returned profile object, which does not include that username field.
- [ ] **Persist applications and registered schemes.** The dashboard's registered-scheme panel reads `registeredSchemes` from browser local storage and generates display reference numbers in the frontend. It does not create a persistent application through the `TrackedApplication` model.
- [ ] **Finish or remove unused data workflows.** `SavedScheme`, `TrackedApplication`, `UserDocument` and `SchemeFeedback` are defined in Prisma, but the supplied server does not expose complete CRUD workflows for them.
- [ ] **Repair the seed script.** `package.json` declares `npm run seed` as `node prisma/seed.js`, but `prisma/seed.js` is absent from the archive.
- [ ] **Synchronize package metadata.** The root Prisma dependency ranges in `package.json` and `package-lock.json` differ. Run `npm install`, inspect the lockfile diff and commit a consistent manifest/lockfile pair.
- [ ] **Verify public-facing statistics.** `/api/about` returns hard-coded governance figures, including a fallback catalogue total. Replace these with verified, data-derived values before publishing them as factual claims.
- [ ] **Add automated tests.** The supplied `package.json` does not define a test script, and no test suite is included in the archive.
- [ ] **Review privacy and input handling.** Add request validation, output encoding, abuse controls, data-retention rules and a privacy notice before collecting real citizen profile information.

## Contributing

Contributions are welcome. A sensible workflow is:

1. Fork the repository and create a focused feature branch.
2. Keep the scheme JSON structure consistent with the existing catalogue.
3. For database changes, update `prisma/schema.prisma`, generate a migration and include that migration in the pull request.
4. Test the relevant page and API locally, including failure cases for missing environment variables and unavailable database/email services.
5. Describe the change, setup requirements and any known limitations in the pull request.

For scheme-data contributions, include a source link to the responsible official government department and the date the information was last verified.

## License

`package.json` declares the project license as **MIT**. A separate `LICENSE` file was not included in the supplied archive; add the full license text to the repository so the intended license is clearly distributed with the source code.

---

<div align="center">
  <sub>Built to make government welfare scheme information easier to discover and understand.</sub>
</div>

----
----


### Thank You For Scrolling
