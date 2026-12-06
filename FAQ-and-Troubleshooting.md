# FAQ and Troubleshooting

Quick answers to common questions and solutions for any message you might see from SchedulerBot.

---

## Frequently Asked Questions

**Will I still get my scheduled reminder cards if I haven't chatted with the bot in over 24 hours?**
Yes. All advance notices, Personal Send cards, nudges, and Automatic Bot Backup deliveries still arrive even if more than 24 hours have passed since your last message to SchedulerBot.

**Can I schedule messages in Hinglish or other natural phrasing?**
Yes! For example: `"Kal subah 9 baje Raj (+919811112222) ko bol dena ki standup 10 baje hai"`.

**How do I change the scheduled time of a message?**
You can edit the *message text* using the **`✏️ Edit Message`** button on the 10-minute advance notice card, but changing the time isn't supported yet. Simply tap **`❌ Cancel`** (or **`❌ Cancel Schedule`**) and create a new schedule with the new time.

**Can I view a list of all my upcoming scheduled messages?**
Not yet—there is currently no command to list upcoming schedules.

**Can I change my timezone?**
Timezone is detected automatically from your WhatsApp phone number's country code (`+971`, `+91`, `+44`, `+1`, with all other codes defaulting to India Standard Time). There is no manual timezone command right now.

**Can I schedule recurring messages, group messages, or photos?**
Not yet. SchedulerBot currently supports one-time, plain-text, 1-on-1 messages only.

---

## Troubleshooting Common Messages

| What You See | Why It Happened & How to Fix It |
| :--- | :--- |
| **"Only plain-text messages are supported. Media, voice notes, documents, stickers, GIFs, vCards, and locations are not permitted."** | You sent an attachment or non-text message. **Fix:** Send plain text only (no photos, voice notes, documents, stickers, or locations). |
| **"Message text cannot be empty."** or **"Message exceeds the 500-character limit."** | Your message was blank or longer than 500 characters. **Fix:** Shorten your message to 500 characters or fewer and try again. |
| **"Active 24-hour schedule limit (5) reached."** or **"Monthly schedule limit (20) reached."** | You've reached the maximum of 5 active schedules in 24 hours or 20 in a calendar month. **Fix:** Cancel an active schedule, wait for existing ones to finish, or wait until next month. |
| **"Identical message sent to too many recipients in 1 hour. Bot Relay has been suspended."** | Sending the exact same text to more than 3 people within 1 hour triggers spam protection. **Fix:** Avoid sending identical messages to more than 3 recipients in an hour. |
| **"Please reply with the recipient's phone number in E.164 format (e.g. +14155550199)..."** or **"Could not read a valid phone number from that contact..."** | The recipient's number was missing or couldn't be read. **Fix:** Reply within **15 minutes** with a full international phone number starting with `+` and country code (e.g., `+14155550199` or `+919876543210`), or share a valid WhatsApp Contact Card. |
| **"Unable to trigger Bot Relay. Ensure the recipient has opted in and the schedule is still active."** | The recipient hasn't opted in yet, or the schedule already finished/cancelled. **Fix:** Share the bot's invite link (`https://wa.me/<Bot Number>?text=START`) with the recipient so they can send `START` first. |
| **"That scheduled message could not be found or is no longer editable."** or **"Unable to edit this schedule because it is already dispatching or completed."** | You tried to edit a message after delivery had already started or finished. **Fix:** Tap `✏️ Edit Message` and reply with your new text before the delivery stage begins. |
| **"Service notice: Automated Bot Relay is temporarily paused due to WhatsApp quality protection. Your scheduled messages remain saved."** | Automatic Bot Backup is temporarily paused to protect WhatsApp delivery quality. **Fix:** Your schedules are safe—just tap the `wa.me` **Personal Send** button at your scheduled time to send them yourself. |
| **"No active scheduled messages found from \"\<Name\>\"."** or **"Please reply with 1-\<N\> or \"Both\"."** | The sender name didn't match an active schedule, or multiple senders share that name. **Fix:** Check the sender's display name, or reply with the exact number (or `Both`) shown in the prompt. |
