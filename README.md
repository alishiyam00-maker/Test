Toddler Language Learning App (Backend)

A language-learning backend designed for toddlers, supporting English, Arabic, and Dhivehi with audio-first learning, visual reinforcement, and language-isolated content.

This repository contains backend logic only (JSON APIs).
UI and Blade views are intentionally excluded.

⸻

🎯 Project Goals
	•	Teach toddlers:
	•	Letters
	•	Words
	•	Numbers (1–10)
	•	Support three languages independently:
	•	English (en)
	•	Arabic (ar)
	•	Dhivehi (dv)
	•	Emphasize:
	•	Phonetics
	•	Correct pronunciation
	•	Visual + audio learning
	•	Future-ready for play-based testing (no pressure or scoring)

⸻

🧠 Core Learning Philosophy
	•	One language at a time
	•	No cross-language mixing
	•	Tap → hear → repeat
	•	No failure states for toddlers
	•	Testing is optional and age-appropriate



⸻

🧱 System Architecture

High-Level Structure
Language
 ├── Letters
 │    ├── Letter
 │    │     └── Diacritic Variants (Arabic/Dhivehi only)
 │
 ├── Words
 │    └── Word (image + audio)
 │
 └── Numbers
      └── NumberItem (1–10, language-specific)

🌍 Supported Languages

Code
Language
Notes
en
English
Capital + lowercase, phonics
ar
العربية
Diacritics supported
dv
ދިވެހި
Diacritics supported

Each language has its own letters, words, and numbers.
Numbers are NOT shared across languages.

⸻

🔤 Letters

English
	•	Capital + lowercase
	•	Letter name audio (A = “Ay”)
	•	Phonetic sound audio (A = “æ / uh”)

Arabic & Dhivehi
	•	Letter name audio
	•	Base sound audio
	•	Detailed diacritic mode:
	•	Each diacritic has its own symbol + audio

⸻

🧠 Words
	•	Fully language-specific
	•	Each word includes:
	•	Text
	•	Image
	•	Custom audio pronunciation
	•	Content managed via admin APIs

⸻

🔢 Numbers
	•	Each language has its own numbers section
	•	Numbers 1–10 only
	•	Each number includes:
	•	Numeral glyph (language-appropriate)
	•	Word text
	•	Audio pronunciation
	•	Visual representation

Example:
	•	English: 3 → “Three”
	•	Arabic: ٣ → “ثلاثة”
	•	Dhivehi: language-specific word

⸻

🧪 Future: Play & Practice (No Pressure)

The system is designed to support:
	•	Recognition games
	•	Identification activities
	•	Play-based checks (not exams)

These are:
	•	Optional
	•	Parent-controlled
	•	Never shown as “tests” to children

⸻

🔐 Admin & Content Management
	•	Admin-only APIs (no UI yet)
	•	Manage:
	•	Letters
	•	Diacritics
	•	Words
	•	Numbers
	•	Upload custom images and audio
	•	Language activation/deactivation

⸻

🔐 Admin Access & Management Documentation

This document describes how administrators securely access and manage content in the Toddler Language Learning App backend.

The admin panel is API-driven, authentication-protected, and designed to prevent accidental exposure of sensitive endpoints.

⸻

🎯 Admin Access Goals
	•	Secure admin-only access
	•	No public access to admin endpoints
	•	Token-based authentication
	•	Fine-grained control over learning content
	•	Expandable for future admin roles

⸻

🛡 Authentication Strategy

Technology
	•	Laravel Sanctum
	•	Token-based authentication (API tokens)

User Model

Each user has:
	•	email
	•	password
	•	is_admin (boolean)

Only users with is_admin = true can access admin APIs.

⸻

🔑 Login Flow (Admin)

1. Admin Login
Endpoint
POST /api/auth/login

Request Body
{
  "email": "admin@example.com",
  "password": "secure-password"
}

Successful Response
{
  "token": "plain-text-api-token",
  "user": {
    "id": 1,
    "email": "admin@example.com",
    "is_admin": true
  }
}

The token must be stored securely (e.g., HttpOnly cookie or secure storage).

⸻

2. Authenticated Requests

All admin requests must include:
Authorization: Bearer {token}
Requests without a valid token are rejected.

⸻

3. Logout

Endpoint
POST /api/auth/logout
Behavior
	•	Revokes the current token
	•	User must re-authenticate to access admin APIs again

⸻

🚧 Admin Route Protection

Middleware Stack

Admin routes use:
auth:sanctum
admin
Admin Middleware Logic

A request is allowed only if:
	•	User is authenticated
	•	user.is_admin === true

Otherwise:
	•	401 Unauthorized (not logged in)
	•	403 Forbidden (not admin)

⸻

🧱 Admin API Structure

All admin endpoints are namespaced:
/api/admin/*
No admin functionality exists outside this namespace.

⸻

📦 Admin Capabilities

🌍 Language Management
	•	Activate / deactivate languages
	•	View language metadata

📂 Section Awareness
	•	Sections are pre-created
	•	Admin cannot delete sections
	•	Admin can enable/disable sections

⸻

🔤 Letters Management

Admin can:
	•	Create letters
	•	Update letters
	•	Delete letters
	•	Control letter order
	•	Add/remove diacritic variants (Arabic & Dhivehi)

Each letter supports:
	•	Main symbol
	•	Optional alternative symbol (English lowercase)
	•	Letter name audio
	•	Phonetic audio
	•	Diacritic support flag

⸻

🧠 Words Management

Admin can:
	•	Create words
	•	Update words
	•	Delete words
	•	Upload custom image
	•	Upload custom audio pronunciation
	•	Control display order

Words are strictly language-specific.

⸻

🔢 Numbers Management

Admin can:
	•	Create or update numbers 1–10
	•	Define:
	•	Numeral glyph
	•	Word text
	•	Audio pronunciation
	•	Image

Rules:
	•	Numbers outside 1–10 are rejected
	•	Numbers cannot be deleted, only updated

⸻

📁 Media Handling (Admin)
	•	Media files are stored with relative paths
	•	API responses return full URLs
	•	Upload logic handled via admin APIs (future)

Media types:
	•	Audio (.mp3, .wav)
	•	Images (.png, .jpg, .svg)

⸻

🧪 Admin Testing Requirements

Every admin endpoint must have:
	•	Authentication test
	•	Authorization test
	•	Validation test
	•	Happy-path test

Admin endpoints must never:
	•	Be accessible without a token
	•	Be accessible by non-admin users

⸻

🔐 Security Principles
	•	No admin data exposed via public APIs
	•	No guessing IDs across languages
	•	No cross-language content manipulation
	•	No UI logic on backend

⸻

🔮 Future Enhancements

Planned but not required for v1:
	•	Multiple admin roles (editor, reviewer)
	•	Audit logs for admin actions
	•	Media usage reports
	•	Soft deletes for content

🛠 Technical Stack
	•	Framework: Laravel 11
	•	API: REST, JSON only
	•	Auth: Laravel Sanctum (admin only)
	•	Database: MySQL / PostgreSQL
	•	Testing: PHPUnit (feature + unit tests)

⸻

🤖 AI-Assisted Development Rules (IMPORTANT)

This project is developed incrementally using AI tools (ChatGPT Codex).

❗ Global Rules (Must Be Followed)
	•	JSON API only (no Blade views)
	•	No UI or frontend logic
	•	Languages are fully isolated
	•	Structure is always:

Language → Section → Content

Section types are exactly:
	•	letters
	•	words
	•	numbers
	•	Numbers are language-specific
	•	Every PR must include tests
	•	No feature invention outside PR scope
	•	No refactoring previous PRs unless explicitly instructed

These rules exist to prevent AI drift and feature creep.

⸻

🔄 Development Workflow
	1.	Define a single PR scope
	2.	Paste Global Rules into Codex prompt
	3.	Paste ONLY that PR’s task
	4.	Review code locally
	5.	Commit → Pull Request → Merge
	6.	Move to next PR

⸻

🚫 What This Repo Does NOT Contain
	•	❌ Blade templates
	•	❌ Frontend UI
	•	❌ Games or quizzes (yet)
	•	❌ Scores, timers, or leaderboards

⸻

📈 Roadmap (High-Level)
	•	✅ Core language structure
	•	✅ Content APIs
	•	🔄 Admin media uploads
	•	🔜 Play-based learning modes
	•	🔜 Progress tracking (parent-only)
	•	🔜 UI / mobile app

⸻

📄 License

Private / To be decided.


