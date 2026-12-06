# MamieMédoc

> Scan the prescription once. Mamie confirms each dose with one big button, and when stock runs low, one family member takes charge of the refill.

MamieMédoc is a web app that keeps an elderly person and her family connected around her daily medication. Mamie confirms each dose with one big button. Her family sees that she took it and steps in before her stock runs out.

**Status:** built in 3 days by a team of 2 with an agentic workflow. Demo with **invented data only**.

---

## Features

### For Mamie (the elderly user)

- **Dose reminder**: a large full-screen reminder at dose time with the medicine name and dose. She can tap "Remind me in 15 minutes" up to 3 times, then she gets one last reminder. If she still does not take it, the family is told the dose was missed.
- **One big button**: "I have taken my medicine" confirms the dose and updates the stock.
- **Refill message**: shows which family member is bringing the medicine and when.
- **Emergency button**: a pop-up with each family member's name, number and a call button, in the order the family chose.
- **Spoken reminder**: reads the reminder out loud.

### For the family

- **Family space**: a family member creates Mamie's account and adds the other family members.
- **Prescription scan (AI)**: a photo of a printed or handwritten prescription. The AI extracts each medicine, its dose and the times of day.
- **Review pop-up**: the family checks and corrects what the AI read, confirms the pills on hand, then saves. The daily schedule is built automatically.
- **Family dashboard**: today's doses, the last 7 days, days of stock left and the prescription details.
- **Refill**: when stock is low, one family member taps "I'll take care of it" and chooses when they will pick it up. Everyone sees it. After the pick-up they enter the doses in the new box and the stock is updated.

---

## How it works

1. A family member creates the family space and adds Mamie and the other family members.
2. They photograph the prescription. The AI reads it.
3. They review, fix and save. The app creates the dose schedule.
4. At dose time, Mamie's screen shows a reminder. She taps the big button and the stock goes down.
5. When stock falls below the alert threshold, a refill alert appears for everyone.
6. One family member taps "I'll take care of it" and picks a time. Mamie and the rest of the family see who is bringing the medicine.
7. After the pick-up, they tap "Mark as picked up" and enter the doses in the new box.

---

## Tech stack

| Part          | Choice                                                      |
| ------------- | ----------------------------------------------------------- |
| Web app       | Next.js (React) in `my-app/`                                |
| API           | NestJS in `api/`                                            |
| Database      | PostgreSQL with Prisma                                      |
| AI extraction | Claude API with image input, called only from the API       |
| Reminders     | Web push notifications and a service worker                 |
| Design        | Google Stitch                                               |

The browser never calls the AI directly. It only calls the API, and the Claude API key stays on the API side.

---

## Getting started

### Prerequisites

- Node.js v24.5.0
- A PostgreSQL database
- A Claude API key

### Setup

```bash
git clone https://github.com/Lavan-ya/MamieMedoc.git
cd MamieMedoc

# 1. API (http://localhost:4000)
cd api
npm install
cp .env.example .env        # then fill in DATABASE_URL, DIRECT_URL and ANTHROPIC_API_KEY
npx prisma migrate dev      # create the tables
npm run seed                # load the invented demo family
npm run start:dev

# 2. Web app (http://localhost:3000), in a second terminal
cd my-app
npm install
npm run dev
```

To try the app without calling Claude, start the API with `PRESCRIPTION_EXTRACTOR=mock`. It then returns a fixed sample prescription.

### Environment variables

| Variable                                    | Used by | Purpose                                        |
| ------------------------------------------- | ------- | ---------------------------------------------- |
| `DATABASE_URL`, `DIRECT_URL`                | API     | PostgreSQL connection                          |
| `ANTHROPIC_API_KEY`                         | API     | Prescription scan                              |
| `PRESCRIPTION_EXTRACTOR`                    | API     | Set to `mock` to skip the Claude call          |
| `FRONTEND_URL`                              | API     | Allowed web app address (default `http://localhost:3000`) |
| `PORT`                                      | API     | API port (default `4000`)                      |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | API | Push notifications            |
| `NEXT_PUBLIC_API_URL`                       | Web app | Address of the API                             |

---

## Demo walkthrough (about 5 minutes)

Run `npm run reset:demo` in `api/` first. It clears the medicines, prescriptions, doses and refills of the demo patient (Jeanne Dupont) and recreates three medicines with a few days of history. Her family profiles and logins are kept. Use `-- --dry-run` to see what it would delete. If the database is shared, tell the team before running it.

1. Sign in with the demo account (set `DEMO_EMAIL` and `DEMO_PASSWORD` in the API `.env`, or use the defaults in `api/src/auth/auth.service.ts`) and open Jeanne's family.
2. Upload the handwritten test prescription (`Sample_Prescription.png`). Show the AI result, fix one field, save.
3. Open Mamie's screen. The reminder appears; tap "I have taken my medicine".
4. Open the family dashboard: the dose is taken and the stock shows the days left.
5. When the stock is low, the refill alert appears. Choose a pick-up time and tap "I'll take care of it".
6. Back on Mamie's screen, the refill message shows. End with the emergency pop-up.

---

## Using it on iPhone

On iPhone, reminders while the app is closed only work once MamieMédoc is added to the Home Screen (Share → "Sur l'écran d'accueil"), opened from the icon, and allowed to send notifications. This needs iOS 16.4 or later. The app shows a pop-up explaining these steps to iPhone users.

On Android with Chrome, notifications work from the browser.

---

## Data model

| Table              | Purpose                                                                              |
| ------------------ | ------------------------------------------------------------------------------------ |
| Patient            | Mamie, the person being cared for                                                    |
| FamilyMember       | Each family member: relation, phone, availability, call order                        |
| Prescription       | The scanned photo, the AI result, its confidence and status                          |
| Medication         | One row per medicine: dose, pills on hand, alert threshold, renewal date             |
| ScheduleSlot       | One intake time of a medicine (for example 08:00)                                    |
| DoseEvent          | Every planned dose: pending, taken or missed, and who confirmed it                   |
| RefillRequest      | A family member taking charge of a refill, and when                                  |
| PushSubscription   | The browser that receives Mamie's push reminders                                     |

---

## Limitations and privacy

- **The AI can misread a prescription**, especially handwriting. A family member must always review the result before saving.
- **Not medical advice.** MamieMédoc does not replace a doctor or pharmacist.
- Reminders are shown while the page is open. Notifications with the app closed depend on the device (see the iPhone section).
- Demo data is invented. Do not use the app for real patients.
