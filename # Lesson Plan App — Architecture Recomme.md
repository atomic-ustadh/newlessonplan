# Lesson Plan App — Architecture Recommendation

## 1. Finalized Functional Scope (Confirmed)

### Users & Roles

**Teacher**

* Email + password login
* Password reset
* Create, edit, delete lesson plans
* View **only their own** lesson plans
* Sort lesson plans by:

  * date
  * subject
* Use predefined **lesson plan templates**

**Admin**

* View **all lesson plans** (read-only)
* Create / invite / disable teacher accounts

---

### Lesson Plan Rules

* Save = final (no draft state)
* No collaboration
* No version history
* No tags
* No rich text editor
* Structured form fields only
* Templates selectable on creation

---

### UX Expectations

* Teacher dashboard: “My Lesson Plans”
* Admin dashboard: “All Lesson Plans”
* Responsive, simple, fast
* React-based UI

---

## 2. What This Eliminates (Definitively)

Given your constraints, the following are **not appropriate**:

* Netlify CMS (content-centric, poor per-user UX)
* Budibase / Appsmith (internal tools, limited control)
* GitHub-backed content
* Airtable / Sheets
* Netlify Identity alone (no DB, awkward admin tooling)

---

## 3. Recommended Architecture (Best Fit)

### **React + Netlify Hosting + Supabase (Auth + PostgreSQL)**

This is the **cleanest, lowest-friction** solution for what you described.

---

### Why Supabase Fits Perfectly

* Native **email + password auth**
* Built-in **admin user management**
* PostgreSQL (reliable, structured)
* Row Level Security (RLS) for:

  * “Teachers see only their data”
  * “Admin sees everything”
* Generous free tier (well within 30–50 users)
* No serverless functions required
* Excellent React SDK

You stay fully on **Netlify Free** for hosting.

---

## 4. High-Level System Design

```
React App (Netlify)
  |
  |— Supabase Auth (email/password)
  |
  |— Supabase DB (lesson_plans table)
```

No backend server to manage.

---

## 5. Database Design (Concrete)

### `users` (handled by Supabase Auth)

* id
* email
* role (`teacher` | `admin`)

### `lesson_plans`

* id (uuid)
* user_id (FK → users.id)
* title
* subject
* grade
* duration
* objectives
* materials
* activities
* assessment
* notes
* template_id
* created_at
* updated_at

---

## 6. Security Model (Critical)

### Row Level Security (RLS)

**Teachers**

* Can `SELECT / INSERT / UPDATE / DELETE`
* Only where `user_id = auth.uid()`

**Admins**

* Can `SELECT` all lesson plans

This is enforced **at the database level**, not in React.

---

## 7. Templates Implementation (Simple & Effective)

### Option A — Static Templates (Recommended)

* Hardcoded JSON templates in React
* Teacher selects template → form pre-fills

Example:

```js
const templates = {
  standard: {
    objectives: "",
    activities: "",
    assessment: ""
  },
  examPrep: {
    objectives: "Review key concepts",
    activities: "",
    assessment: "Quiz"
  }
}
```

### Option B — DB-backed Templates

* Templates stored in DB
* Admin-editable later

Start with Option A.

---

## 8. Admin Capabilities (How to Implement)

### User Management

* Use Supabase dashboard to:

  * create users
  * disable users
  * reset passwords

No admin UI needed initially.

### Admin Lesson Plan View

* React route `/admin`
* Query all lesson plans
* Read-only table view

---

## 9. Deployment on Netlify (Simple)

* Build React app
* Add environment variables:

  * `SUPABASE_URL`
  * `SUPABASE_ANON_KEY`
* Deploy to Netlify Free
* Done

---

## 10. Why This Is the Right Call

* Meets **every requirement** you listed
* Minimal moving parts
* No vendor lock-in beyond Supabase
* Easy to maintain
* Easy to extend later (PDF export, templates, search)

This is a **real application**, not a workaround.

---

## Next Step (Actionable)

I want you to help me:

1. Provide a **step-by-step build plan**
2. Define **exact Supabase RLS policies**
3. Provide **React auth + CRUD starter code**
4. Sketch the **component structure**
