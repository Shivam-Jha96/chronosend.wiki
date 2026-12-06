# Scheduling and Managing Messages

SchedulerBot understands everyday natural language—you don't need to memorize special syntax to schedule a message.

---

## How to Schedule a Message

Just send a plain-text message to SchedulerBot telling it **who**, **when**, and **what** to send.

### Natural-Language Examples (English & Hinglish)

- `"Remind Bob (+919123456789) tomorrow at 9:00 AM to bring the project slides"`
- `"Schedule message to Dr. Sharma (+919876500000) on 2026-12-01 at 16:30 for dental follow-up"`
- `"Send Priya (+919111222333) in 2 hours: Please share the Q4 invoice PDF link"`
- `"Message Alex (+14155550199) in 5 minutes that I am joining the bridge now"`
- `"Kal subah 9 baje Raj (+919811112222) ko bol dena ki standup 10 baje hai"`

### What If You Leave Out a Phone Number or Time?

- **Missing phone number** (e.g., `"Remind John tomorrow at 10am to call the client"`):
  SchedulerBot will ask you to reply with the recipient's phone number in international format starting with `+` (such as `+14155550199`) **or** share a WhatsApp Contact Card within **15 minutes**.
- **Missing time:**
  If you don't mention a time, SchedulerBot defaults to **1 hour from now**.

---

## The Delivery Timeline

Once your message is scheduled, here is what happens:

| Timing | What Happens |
| :--- | :--- |
| **10 minutes before** | You get an advance notice card so you can review, edit, or cancel your message. *(Skipped if you schedule less than 10 minutes ahead.)* |
| **At the scheduled time** | You get a card with a pre-filled `wa.me` link to send the message from your own WhatsApp, plus a button to confirm you sent it. |
| **3 minutes later** | If you haven't confirmed yet, you get a friendly nudge card with the `wa.me` link and an option to send via the bot right away. |
| **10 minutes later** | If you still haven't confirmed, **Automatic Bot Backup** delivers the message (if enabled and the recipient has opted in). If Bot Backup is turned off, the schedule expires without sending. |

---

## Using the Interactive Card Buttons

Every stage gives you simple one-tap buttons right inside WhatsApp:

### On the Confirmation Card (right after scheduling)
- **`🔕 No Bot Fallback`** — Turns off Automatic Bot Backup for this message so it will only be sent if you tap the Personal Send link yourself.
- **`❌ Cancel`** — Cancels the scheduled message.

### On the 10-Minute Advance Notice Card
- **`✏️ Edit Message`** — Lets you update the message text. Tap the button and reply with your new plain-text message (up to 500 characters) within **15 minutes**. *(Only works before delivery starts.)*
- **`❌ Cancel Schedule`** — Cancels the scheduled message.

### On the Scheduled Time Card
- **`wa.me` link button** — Opens your personal WhatsApp chat with the recipient, with your message pre-filled and ready to send.
- **`✅ I Sent It`** — Lets SchedulerBot know you sent the message yourself, so Automatic Bot Backup won't send a duplicate.

### On the 3-Minute Nudge Card
- **`wa.me` link button** — Opens your personal WhatsApp chat with the pre-filled message.
- **`🤖 Send via Bot Now`** — Immediately delivers the message through the bot without waiting for the 10-minute mark *(requires the recipient to have opted in)*.
- **`✅ Already Sent`** — Marks the message as sent personally.

---

## What Isn't Supported Yet

To keep things simple and reliable, SchedulerBot currently supports **one-time, plain-text, 1-on-1 messages only**:

- **No time changes on existing schedules:** You can edit the message text using `✏️ Edit Message`, but to change the scheduled time, tap **`❌ Cancel`** (or **`❌ Cancel Schedule`**) and send a new schedule.
- **No list/view command:** There is no command to list all upcoming schedules.
- **No recurring schedules:** Each schedule sends once.
- **No group chats or media:** Photos, voice notes, videos, documents, stickers, GIFs, and locations are not supported.
- **No slash commands or web dashboard:** Everything happens through natural chat and card buttons on WhatsApp.
