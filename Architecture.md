# Architecture

## Overview

ChatLogVault is designed as a fullstack web application for managing AI chat logs as structured knowledge.

The system separates **raw data (JSON)** from **user-controlled state (UI metadata)** to maintain flexibility and data integrity.

---

## System Architecture

```text
[Tampermonkey Script]
        ↓
   (HTTP API)
        ↓
[Nuxt 4 (Nitro Server)]
        ↓
   [PostgreSQL]
        ↓
[File System (Images)]
```

---

## Components

### 1. Client (Browser)

- Chat list view
- Chat detail view
- Folder tree navigation
- Table of contents (TOC)
- Search UI
- Message controls (hide / pin / heading)

---

### 2. API Layer (Nuxt Nitro)

- Import API (JSON)
- Chat CRUD APIs
- Message state APIs
- Search API (future)
- Authentication (Better Auth)

---

### 3. Database (PostgreSQL)

Stores structured data:

- Chat metadata
- Folder hierarchy
- Tags
- Message state (visibility, pin, heading)
- Search indexes (future)

---

### 4. File Storage

- Images extracted from Base64
- Stored as files
- Referenced via UUID

---

## Data Design Principles

### JSON as Source of Truth

- Original chat JSON is preserved
- No direct mutation of imported data

---

### UI State Separation

User interactions are stored separately:

- visibility (hide/show)
- pinned messages
- headings (for TOC)

This allows:

- Safe updates (re-import)
- Flexible UI customization

---

## Import Flow

1. Chat is exported via Tampermonkey
2. JSON is sent to API
3. System checks `source + url`
4. Existing chat is overwritten (upsert)
5. Images are extracted and stored
6. Markdown is transformed with placeholders

---

## Image Handling

- Extract Base64 images from markdown
- Save as files
- Assign UUID
- Replace with:

```md
![image](chatlogvault:image:{id})
```

- Resolve dynamically on render

---

## Message State Management

Stored separately from JSON:

- visibility toggle
- pinned flag
- heading title
- heading level

---

## Search Architecture (Planned)

- PostgreSQL full-text search
- Combined search:
  - message content
  - tags
  - titles
  - notes
- Filters:
  - folder
  - favorites
  - date range
  - visibility toggle

---

## Future Extensions

- AI-generated summaries
- Automatic TOC generation
- OCR for images
- Multi-AI support (Claude, Gemini)
- Export (Markdown / HTML / PDF)

---

## Design Philosophy

ChatLogVault is not just a log viewer.

It is designed as a:

👉 **Knowledge reconstruction system**

- Users refine raw chat logs
- Noise is removed (hide messages)
- Important parts are structured (headings)
- Knowledge becomes reusable

