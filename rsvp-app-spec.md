# RSVP App — Design & Technical Specification

## Overview

A lightweight web app for parents to create and share event invitations (primarily birthday parties), and collect RSVPs from guests via a shareable link or QR code. No account required for guests to RSVP.

**Target user:** Parents hosting birthday parties who want a simple way to send invites and track who's coming.

---

## Tech Stack (Recommended)

| Layer | Choice | Notes |
|---|---|---|
| Frontend | React + Vite | Fast, modern |
| Styling | Tailwind CSS | Rapid UI |
| Backend | Node.js + Express | Simple REST API |
| Database | PostgreSQL (via Supabase) | Auth + DB in one |
| Auth | Supabase Auth | Email + Google SSO built-in |
| QR Code | `qrcode` npm package | Server or client-side generation |
| Email Notifications | Resend | Simple API, generous free tier |
| SMS Notifications | Twilio | Pay-per-text, easy Node.js SDK |
| Maps | Google Maps JavaScript API + Places API | Autocomplete + embedded map |
| Hosting | Vercel (frontend) + Supabase (backend/DB) | Free tier friendly |

> Supabase is strongly recommended — it handles auth (email + Google OAuth), database, and row-level security in one platform, which minimizes infrastructure for a solo developer.

---

## Authentication

### Methods
- **Email/password** — standard sign up and login
- **Google SSO** — OAuth via Supabase Auth

### Behavior
- Only event **organizers** need an account
- **Guests do not need an account** to RSVP — the shareable link is public
- Redirect to dashboard after login
- Support "forgot password" email flow

---

## Data Models

### `users` (managed by Supabase Auth)
| Field | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| email | string | |
| name | string | Display name |
| avatar_url | string | From Google SSO if available |
| notify_email | boolean | Opt-in for email notifications on new RSVPs (default false) |
| notify_sms | boolean | Opt-in for SMS notifications on new RSVPs (default false) |
| phone_number | string | Required if notify_sms is true |
| created_at | timestamp | |

---

### `events`
| Field | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| owner_id | uuid | FK → users.id |
| title | string | e.g. "Liam's 7th Birthday!" |
| description | text | Optional details |
| date | date | Event date |
| time | time | Event time |
| location_name | string | Venue or address display name (e.g. "Chuck E. Cheese - Round Rock") |
| location_address | string | Full formatted address from Google Places |
| location_lat | float | Latitude from Google Places |
| location_lng | float | Longitude from Google Places |
| location_place_id | string | Google Places ID for map embed |
| cover_image_url | string | Banner image — defaults to a preset theme if not uploaded |
| cover_image_type | enum | `default_balloons`, `default_cake`, `default_confetti`, `default_stars`, `custom` |
| rsvp_deadline | date | Optional cutoff date |
| max_guests | integer | Optional guest cap |
| slug | string | Unique, URL-friendly ID for sharing |
| status | enum | `draft`, `published`, `cancelled` |
| created_at | timestamp | |
| updated_at | timestamp | |

---

### `rsvps`
| Field | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| event_id | uuid | FK → events.id |
| guest_name | string | Required |
| guest_email | string | Optional |
| response | enum | `yes`, `no` |
| adult_count | integer | Number of adults attending (default 1) |
| kid_count | integer | Number of kids attending (default 0) |
| comment | text | Optional comment/note to the host |
| created_at | timestamp | |
| edit_token | uuid | Unique token so guests can edit/cancel without an account |

---

## Features

### 1. Auth
- [ ] Sign up with email/password
- [ ] Log in with email/password
- [ ] Log in with Google
- [ ] Log out
- [ ] Forgot/reset password

---

### 2. Event Management (CRUD)

#### Create Event
- Form fields: title, date, time, location (Google Places autocomplete), description, cover image (optional upload or choose a default theme), RSVP deadline, max guests
- **Cover image**: organizer can pick from a set of built-in themed images (balloons, cake, confetti, stars, etc.) or upload their own. A default theme is pre-selected so no upload is required.
- Location field uses **Google Places Autocomplete** — selecting a result auto-fills address, lat/lng, and place_id
- Saves as `draft` by default
- Organizer can publish when ready

#### Read / Dashboard
- List of all events owned by the logged-in user
- Show each event's RSVP count and status (draft/published/cancelled)
- Click into an event to see full details and guest list

#### Update Event
- Edit any field on an existing event
- Show warning if event has existing RSVPs

#### Delete Event
- Soft delete or hard delete with confirmation prompt
- Optionally notify RSVPed guests by email on cancellation (future enhancement)

---

### 3. Shareable Link & QR Code

Each event gets a unique public URL:
```
https://yourdomain.com/e/{slug}
```

- **Slug** is auto-generated from the event title + short random ID (e.g. `liams-birthday-x7k2`)
- Organizer can copy the link from their event dashboard
- A **QR code** is generated from the link and available to download as a PNG
- The public event page does **not** require a login

---

### 4. Public RSVP Page (`/e/:slug`)

What guests see when they open the link:

- Event title, date, time, location, description, cover image
- **Embedded Google Map** showing the event location (using the stored `location_place_id`)
- "Get Directions" link that opens Google Maps in a new tab
- RSVP form:
  - Name (required)
  - Email (optional)
  - **Attending?** — Yes / No (large, tappable buttons)
  - If **Yes**: Number of adults coming (stepper, default 1) + number of kids coming (stepper, default 0)
  - Comment / note to host (optional text area)
- If **No**: comment field still shown so guest can leave a note (e.g. "Sorry, we'll be out of town!")
- Submit button
- Confirmation message after submission, which includes a **"Manage your RSVP" link** containing the `edit_token`
- Guests can return to that link to **edit their response or cancel** at any time before the event
- The manage page (`/rsvp/:edit_token`) pre-fills their existing response for editing
- Cancelling sets their response to `not_attending` and confirms with a message
- If RSVP deadline has passed: show "RSVPs are closed" message
- If event is cancelled: show cancellation notice

---

### 5. RSVP Management (Organizer View)

From the event detail page, the organizer can:

- See a list of all RSVPs with name, response (Yes/No), adult count, kid count, comment
- See summary counts: Yes / No / Total adults / Total kids / Total headcount
- Download guest list as CSV (nice to have)

### 6. Organizer Notifications

Organizers can opt in to be notified when a new RSVP is submitted or an existing one is changed/cancelled.

**Email notifications (via Resend):**
- Opt in/out in account settings
- Notification includes guest name, response, guest count, and event title

**SMS notifications (via Twilio):**
- Opt in/out in account settings; requires a verified phone number
- Short message: e.g. "🎉 New RSVP: Sarah (+2) is attending Liam's Birthday Party!"

**Trigger events for notifications:**
- New RSVP submitted
- Guest changes their response
- Guest cancels their RSVP

---

| Route | Description |
|---|---|
| `/` | Landing page / marketing |
| `/login` | Login page |
| `/signup` | Sign up page |
| `/dashboard` | Organizer's event list |
| `/events/new` | Create event form |
| `/events/:id` | Edit event (organizer, authenticated) |
| `/events/:id/guests` | Guest list and RSVP summary |
| `/e/:slug` | Public RSVP page (no auth required) |
| `/rsvp/:edit_token` | Guest manage page — edit or cancel RSVP |

---

## Non-Functional Requirements

- **Mobile-first** — parents will share links to phones; the RSVP page must be great on mobile
- **Fast public page** — the `/e/:slug` page should load quickly (no heavy JS bundles)
- **Simple UX** — guests (often not tech-savvy) should be able to RSVP in under 60 seconds
- **Friendly design** — warm, celebratory tone appropriate for birthday parties

---

## Out of Scope (v1)

- Sending invitations directly from the app (email/SMS blast to a guest list)
- Payment collection
- Calendar integrations (Google Calendar, iCal export — nice v2 feature)
- Custom domains for event pages
- Multiple organizers per event

---

## Open Questions

1. Image uploads — use Supabase Storage or a third-party like Cloudinary?
2. Should default theme images be bundled with the app (static assets) or hosted remotely?
