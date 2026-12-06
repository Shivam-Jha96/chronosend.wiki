# Getting Started

Getting started with SchedulerBot takes less than a minute—everything happens right inside WhatsApp.

---

## 1. Start Your First Chat (Automatic Setup)

There is no sign-up form, password, or separate app to install. Simply send any message to SchedulerBot on WhatsApp, and your account is set up automatically using your WhatsApp phone number and profile name.

---

## 2. Set Your Display Name

When SchedulerBot delivers a message via Automatic Bot Backup, your recipient sees your name so they know who it's from.

To set or update your display name at any time, send:

```text
NAME Your Name
```

**Example:**
```text
NAME Alice
```

> **Note:** Commands like `NAME` are not case-sensitive, so `name Alice` works just as well.

---

## 3. Automatic Timezone Detection

SchedulerBot automatically detects your timezone from your WhatsApp phone number's country code:

| Country Code | Detected Timezone |
| :--- | :--- |
| `+971` | Dubai (`Asia/Dubai`) |
| `+91` | India (`Asia/Kolkata`) |
| `+44` | London (`Europe/London`) |
| `+1` | New York (`America/New_York`) |
| All other country codes | Defaults to India Standard Time (`Asia/Kolkata`) |

> **Note:** Timezone is set automatically from your country code—there is currently no manual command to change your timezone.

---

## 4. Invite Recipients for Automatic Bot Backup

Anyone can receive a message when you send it yourself using the **Personal Send** link.

However, for **Automatic Bot Backup** (where the bot delivers the message if you're busy), the recipient must opt in first:

1. When you schedule a message to someone who hasn't opted in yet, SchedulerBot will give you a ready-to-share invite link (`https://wa.me/<Bot Number>?text=START`).
2. Forward that link to your recipient and ask them to tap it and send **`START`** or **`YES`** (they can also send `START <your phone number>`).
3. Once they opt in, their permission stays valid for **2 years**.

---

**Next:** Learn how to write and manage your schedules in **[Scheduling and Managing Messages](Scheduling-and-Managing-Messages)**.
