# ReRa – Hyper-Local EdTech Matching Platform

Welcome to **ReRa**, a comprehensive, hyper-local field dispatch and education management platform tailored specifically for the East African academic landscape. 

Inspired by agile mobile dispatch software, ReRa acts as the definitive bridge connecting **Learners**, **Parents**, and **Teachers** through an authorized **Manager (The Middleman Company)**. ReRa specializes in matching the closest qualified educators to students for tailored academic support spanning from **Primary school to University levels**, across all subjects and regional curricula.

---

## 🌍 Targeted Geographic Zone & Curricula
ReRa is custom-built to support the unique, diverse educational systems of **East Africa**. The platform dynamically adapts to the specific national curricula, grading systems, and regional zones of:
*   🇷🇼 **Rwanda** (REB & Cambridge/IB)
*   🇰🇪 **Kenya** (CBC & 8-4-4)
*   🇺🇬 **Uganda** (UNEB)
*   🇹🇿 **Tanzania** (NECTA)

The welcome page cycles through learning environments tagged with their country and curriculum. Signed-in users can open **Closer to home** to view approximate locations of verified, available educators within a selected radius; the search defaults to 10 km and requires browser location access.

The welcome page also suggests an AI study partner for each regional learning template and links to examples including RemNote AI, Khanmigo, NotebookLM, ChatGPT Study Mode and Quizlet. These are independent third-party tools, not built-in ReRa integrations; learners should use them as extra practice alongside a human educator and review age, privacy and cost requirements with a parent or educator. ReRa's own guided AI tutor is marked as coming soon. The **JOIN TODAY!** call to action opens signup (or the dashboard for signed-in users), followed by an animated, source-linked ribbon of global education and workforce statistics and a row of education authority and learning-tool wordmarks. The ribbon pauses on hover/focus and respects reduced-motion preferences. The wordmarks are links to relevant organizations and tools, not a claim of formal partnership or endorsement.

---

## 👥 The Four Dedicated Portals (Spaces)

### 1. 🏢 The Manager Space (The Middleman Company Dashboard)
The central command center of the platform. Managers act as the absolute coordinators of the educational ecosystem to maintain quality control and data privacy.
*   **Hyper-Local Proximity Mapping:** A real-time dispatch dashboard where managers can visually locate teachers within a specific radius of a learner's house or school.
*   **Family Directory:** A manager-only view that maps registered parent accounts to their learner profiles and open tutoring requests, with teacher recommendations available from each request.
*   **Curriculum & Level Filtering:** Advanced search matrices allowing managers to filter educators by country-specific curricula (e.g., CBC vs. REB), academic levels (Primary, Secondary, University), and targeted subject expertise.
*   **Manager-led matching:** Managers review each request, shortlist verified educators by curriculum, level, subject and location, then privately pitch an educator. Once the educator accepts, the parent confirms the match before lesson scheduling and educator-specific materials become available.
* **Match efficiently dashboard:** The manager home replaces the photo carousel with side-by-side maps for the selected learner area and qualified educators, followed by up to three closest matches in a left-to-right approval row.
* **Manager team:** A signed-in manager can create additional manager accounts from the dashboard, up to three managers total. New managers can sign in immediately.
*   **Payments:** Mobile Money checkout and payouts are not implemented. A provider/merchant API and lesson price must be selected and configured before ReRa can collect or confirm payments.

### 2. 🎒 The Learner Space (The Student Portal)
Designed strictly for learning engagement, academic progression, and safety.
*   **Academic Level Selection:** Students can self-identify or update their exact level—from primary foundational numbers to complex university course codes.
* **Regional subjects:** Tutor signup and family requests use subject options specific to the selected country, curriculum and academic level; educator subjects are matched to the same level.
*   **Interactive Schedule:** A view of upcoming lessons booked by the parent after confirming an educator match.
*   **Assignment & Resource Locker:** A direct repository to download worksheets, syllabus guides, or past papers provided by their matched teacher.
*   **Direct Feedback Loop:** A simple, emoji-supported rating system for younger learners or comprehensive text reviews for university students to log session quality.

### 3. 👨‍👩‍👧 The Parent Space (The Customer Portal)
The logistical, financial, and oversight hub for the family.
*   **Request Intake Engine:** Parents submit requests outlining the student's current school level, struggling subjects, and physical address.
*   **Curated Recommendations Feed:** A space to review the educator assigned by the ReRa Manager, confirm the match, and choose lesson dates from the educator's weekly availability. Conflicting educator or learner lesson times are rejected.
*   **Lesson timetable:** Confirmed lesson dates appear in the family and educator schedules. The parent books a date from the educator's available weekday and time.
*   **Payments:** Indicative rates per lesson are Primary: 20,000 RWF, Secondary: 30,000 RWF, University: 40,000 RWF; Kenya: 1,800 / 2,600 / 3,500 KES; Uganda: 58,000 / 87,000 / 116,000 UGX; Tanzania: 36,000 / 54,000 / 71,000 TZS, respectively. Local-currency amounts are rounded conversions using the 1 Nov 2026 exchange-rate snapshot from [ExchangeRate-API](https://open.er-api.com/v6/latest/RWF); they are estimates, not live quotes. Payment-method buttons display country-specific MTN MoMo, M-PESA, Airtel Money, Mixx by Yas, HaloPesa and Visa options where applicable. These are not active checkout methods: direct Mobile Money and card-processing integrations must be configured and tested before ReRa can request or confirm pre-lesson payments.

### 4. 🎓 The Teacher Space (The Educator App)
A mobile-first interface optimized for local gig-economy educators and professional teachers.
*   **Radius Settings & Availability:** Tutors can toggle their operating zone (e.g., "Within 5km of Gasabo, Kigali" or "Westlands, Nairobi") and update free hours.
*   **Private Job Pipeline:** Receives incoming notification pings from Managers offering nearby tutoring gigs. Tutors can view the curriculum, level, and subjects required, then click to accept or decline.
* **Nearby learner requests:** Verified, available educators can browse anonymous, approximate map areas for open learner requests that match their region, subjects, level and travel radius. An educator's interest goes to a manager for review; approval sends a private offer without disclosing the learner's identity or exact location.
* **Teaching address and weekly availability:** Educators may save a private city, district, sector, cell, street and optional house number, alongside an optional map pin. Weekly availability slots are stored and overlapping recurring slots are rejected with alternatives suggested.
* **Timetable:** The educator menu has a Timetable page with two weekly, 24-hour grids across all seven days: recurring availability in translucent yellow and family-confirmed lessons in translucent green. Add one-hour weekly slots from empty cells or add custom day/time slots from Teaching home; existing overlaps are disabled in the grid and rejected by the API.
* **Calendar reminders:** Google Calendar reminders are not enabled yet; calendar authorization and event-sync configuration are still required.
*   **Navigation Assistance:** In-app mapping (via Google Maps/OpenStreetMap) to easily navigate to the learner’s home or designated study center.
*   **Curriculum-Specific Toolkit:** A portal to view specific national syllabi guidelines, ensuring lessons align perfectly with what the student faces in school.

Subject choices are curated for the supported Rwanda, Kenya, Uganda and Tanzania curriculum options. Teachers select subjects separately under each academic level, and the server validates selections and matching against the same regional catalog.

---

## Confirmation email setup

Confirmation emails are sent through Resend. Verify a sending domain in Resend, then configure an approved sender address as `MAIL_FROM`, for example `ReRa <no-reply@mail.example.com>`. Do not use `onboarding@resend.dev` for production recipients; Resend's test sender is restricted to testing.

Accounts remain pending until the confirmation link is used. If confirmation email delivery fails, the pending account is removed immediately so the address can be used to sign up again. Otherwise, unconfirmed accounts are automatically removed after 48 hours. Confirmed accounts are not affected.

Set `RESEND_API_KEY` as a secret on the same Cloudflare Worker environment that serves the site (production or preview). The sender address is configured as the non-secret `MAIL_FROM` Worker variable in `wrangler.jsonc`. For another environment, set it in the Cloudflare dashboard:

```sh
npx wrangler secret put RESEND_API_KEY
npx wrangler deploy
```

Enter the Resend API key at the prompt, then deploy the Worker. Verify that the sender domain is approved in Resend. If a setting is missing, signup identifies its name. If Resend rejects an email, signup reports the HTTP status and the Worker logs record it. The user can retry with **Resend confirmation email** after correcting the configuration.

## Creating a local manager

For the local Python app and its SQLite database, run:

```sh
python3 app.py create-manager --name "ReRa Manager" --email you@example.com
```

The command prompts for a manager password and country. If the email already belongs to a parent account, the command promotes it, changes its password and profile name/curriculum, and signs out its existing sessions. This affects only the local database, not the deployed Worker.

To set a new password for an existing local manager account:

```sh
python3 app.py reset-manager-password --email you@example.com
```

The command prompts for the new password and signs out existing sessions. Sign in to the same local app/database afterward.

## Creating the first deployed manager

Public signup intentionally supports only parent and teacher accounts. To create the first manager in the deployed Worker's Durable Object account store:

1. Deploy the version containing the manager bootstrap endpoint:

   ```sh
   npx wrangler deploy
   ```

2. Generate a one-time setup token, then save that same value as a Worker secret. Keep it private:

   ```sh
   openssl rand -hex 32
   npx wrangler secret put MANAGER_SETUP_TOKEN
   ```

   Paste the generated 64-character token when Wrangler prompts for the secret. `wrangler secret put` publishes the secret to the production Worker.

3. Run the interactive creator. Setup-token characters appear as `*` while typing or pasting; the manager password remains hidden. Neither value is placed in shell history:

   ```sh
   python3 scripts/create_deployed_manager.py https://rera.innovatorsedvance.workers.dev
   ```

   The endpoint creates only the first manager, validates the selected country and curriculum, and marks the account email as verified. It cannot be used for public manager signup. Sign in through the site normally; the manager role opens the control dashboard.

4. Remove the bootstrap secret once account creation succeeds:

   ```sh
   npx wrangler secret delete MANAGER_SETUP_TOKEN
   ```

The endpoint is locked after a manager exists, even if the setup secret is left configured. To retry before a manager has been created, keep the setup secret available and resolve any reported input or deployment error. This creates a manager in the deployed Worker store, not the separate local SQLite database.

## Resetting passwords

Every confirmed ReRa account, including manager accounts, can use **Forgot password** on the sign-in dialog. The account receives a one-hour reset link through Resend.

The password-reset API is:

- `POST /api/forgot-password` with `{ "email": "..." }`
- `POST /api/reset-password` with `{ "token": "...", "password": "...", "password_confirm": "..." }`

The forgot-password response is intentionally the same whether or not the email belongs to an account. Reset links are single-use and reset invalidates existing sessions for that account.

A signed-in manager can also reset another manager's password with:

```text
POST /api/managers/{id}/password
{ "password": "...", "password_confirm": "..." }
```
