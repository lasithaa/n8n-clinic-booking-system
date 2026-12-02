# 🏥 Clinic Appointment Booking System (n8n)

An automated appointment booking workflow built with **n8n**. Patients book through a web form, the system checks whether the time slot is free, reserves it, and asks the clinic admin to **approve or decline on Telegram**. The patient then gets a confirmation or decline email automatically.

![Workflow overview](screenshots/workflow-canvas.png)

---

## 🎯 The problem

Small clinics often take bookings by phone or messages and track them by hand. That leads to:

- **Double bookings**: two patients get the same time slot
- **Slow replies**: patients wait for someone to confirm manually
- **Scattered records**: bookings live in notebooks, chats and memory

## ✅ The solution

One workflow that handles the whole booking journey:

| Step | What happens |
|---|---|
| 1. **Book** | The patient fills in an online form (name, email, phone, service, date, time slot) |
| 2. **Check availability** | n8n looks up the Google Sheet for the same date, time slot and service |
| 3a. **Slot taken** | The patient immediately sees *"Time slot not available"* |
| 3b. **Slot free** | The booking is saved as **Pending**, so nobody else can take that slot |
| 4. **Admin approval** | The admin gets a Telegram message with **✅ Approve / ❌ Decline** buttons |
| 5. **Update + notify** | The sheet status changes to **Confirmed** or **Declined**, and the patient gets an email |

Declined bookings free the slot again, so it can be booked by someone else.

---

## 🔄 How it works

```mermaid
flowchart TD
    A[📝 Appointment Form] --> B[🔍 Check Availability<br/>Google Sheets]
    B --> C{Slot available?}
    C -- No --> D[❌ Page: Time slot not available]
    C -- Yes --> E[📌 Reserve Slot<br/>Status: Pending]
    E --> F[✅ Page: Request received]
    F --> G[📲 Ask Admin on Telegram<br/>Approve / Decline]
    G --> H{Approved?}
    H -- Yes --> I[Sheet: Confirmed] --> J[📧 Confirmation email]
    H -- No --> K[Sheet: Declined] --> L[📧 Decline email]
```

---

## 🛠️ Tech stack

| Tool | Used for |
|---|---|
| **n8n** (self-hosted) | Workflow automation engine |
| **n8n Form Trigger + Form pages** | Booking form and result pages |
| **Google Sheets** | Booking database (availability check, reserve, status updates) |
| **Telegram Bot API** | Admin notification with approve/decline buttons (human-in-the-loop) |
| **Gmail** | Confirmation and decline emails |
| **Cloudflare Tunnel** | Public HTTPS address for the local n8n, needed for Telegram buttons |

---

## 📸 Screenshots

| Booking form | Slot not available |
|---|---|
| ![Booking form](screenshots/booking-form.png) | ![Slot taken](screenshots/slot-taken.png) |

| Telegram approval | Google Sheet |
|---|---|
| ![Telegram approval](screenshots/telegram-approval.png) | ![Google Sheet](screenshots/google-sheet.png) |

| Confirmation email |
|---|
| ![Confirmation email](screenshots/confirmation-email.png) |

> All screenshots use fake test data.

---

## 🚀 Setup

### 1. Requirements
- n8n (self-hosted or n8n Cloud)
- A Google account (Sheets + Gmail)
- A Telegram account and a bot created with [@BotFather](https://t.me/BotFather)

### 2. Create the Google Sheet
Create a sheet and use [`sample-data/sheet-template.csv`](sample-data/sheet-template.csv) for the header row:

```
Booking ID | Submitted At | Name | Email | Phone | Preferred Date | Time Slot | Service | Message | Status
```

### 3. Import the workflow
1. In n8n: **⋯ → Import from File** → choose [`workflow/appointment-booking.json`](workflow/appointment-booking.json)
2. Create and select your credentials:
   - **Google Sheets OAuth2** on *Check Availability*, *Reserve Slot*, *Mark Confirmed*, *Mark Declined*
   - **Gmail OAuth2** on *Email Confirmed*, *Email Declined*
   - **Telegram API** (your bot token) on *Ask Admin*
3. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_ID` → select your sheet in each Google Sheets node
   - `YOUR_TELEGRAM_CHAT_ID` → your Telegram chat ID (get it from [@userinfobot](https://t.me/userinfobot))

### 4. Make n8n reachable over HTTPS
Telegram only accepts **public https** links for its buttons, so a local n8n (`localhost`) needs a tunnel. For local testing:

```bash
cloudflared tunnel --url http://localhost:5678
```

Then start n8n with the tunnel address it prints:

```bash
WEBHOOK_URL=https://<your-tunnel>.trycloudflare.com/ n8n start
```

(On a hosted n8n server with its own domain, this step isn't needed.)

### 5. Test and publish
1. Click **Execute workflow** and submit the form with test data
2. Approve or decline in Telegram and check the sheet and email
3. Book the same slot again to see the *"Time slot not available"* page
4. **Publish** the workflow and use the form's **Production URL**

---

## 🧠 What I learned

- **Triggers and forms**: collecting data with the n8n Form Trigger and multi-page forms
- **Branching logic**: IF nodes for availability and approval decisions
- **Reading, filtering and updating Google Sheets** rows, matched by a unique Booking ID
- **Human-in-the-loop automation**: pausing a workflow until an admin approves on Telegram
- **Node settings** that control the flow: *Always Output Data* and *Execute Once*
- **OAuth2 credentials** for Google APIs
- **Webhooks and tunnels**: why `localhost` links fail and how to expose n8n safely over HTTPS

---

## 🔮 Possible improvements

- Automatic reminder emails one day before the appointment
- Show only free time slots in the form
- Admin dashboard with daily bookings
- SMS or WhatsApp notifications
- Host n8n on a server with a fixed domain

---

## 👤 Author

**[Lasitha Akalanka]**: [LinkedIn](https://www.linkedin.com/in/lasitha-bandara-a90a9b241/) · [GitHub](https://github.com/lasithaa)
