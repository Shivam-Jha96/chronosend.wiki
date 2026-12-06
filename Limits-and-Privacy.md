# Limits and Privacy

SchedulerBot is built to keep messaging reliable, spam-free, and private.

---

## Usage Limits

| Rule | Limit |
| :--- | :--- |
| **Message format** | Plain text only (no images, voice notes, videos, documents, stickers, GIFs, or locations) |
| **Message length** | 1 to **500 characters** |
| **Recipients** | Individual **1-on-1** chats only (no WhatsApp groups) |
| **Phone number format** | Full international format starting with `+` (e.g., `+14155550199`) |
| **Active 24-hour limit** | Maximum **5 active schedules** in any rolling 24-hour window |
| **Monthly limit** | Maximum **20 schedules** per calendar month |
| **Anti-spam protection** | Sending the exact same message text to **more than 3 different people within 1 hour** triggers spam protection and suspends Bot Backup |

---

## Privacy & Data Retention

Your scheduled messages are treated as private from the moment you send them:

- **Encrypted while scheduled:** Your message text, phone numbers, and display names are encrypted while waiting for your scheduled delivery time.
- **Permanently erased after delivery:**
  - If delivered by **Automatic Bot Backup**, your message text and personal send link are permanently erased **immediately** upon delivery.
  - If you send it yourself via **Personal Send**, or if the schedule is cancelled, fails, or expires, your message text and personal send link are permanently erased **within 24 hours**.
- **Basic delivery records:** Non-content schedule records (such as status and timestamps) are automatically cleared after **90 days**.
- **Opt-in and opt-out choices:** Your consent (`START` / `YES`) and opt-out (`STOP` / `UNSUBSCRIBE`) preferences are kept for **2 years** so SchedulerBot always honors your wishes.
