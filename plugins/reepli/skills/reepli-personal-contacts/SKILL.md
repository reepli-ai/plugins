---
name: reepli-personal-contacts
description: Use when the operator of a business on Reepli wants the WhatsApp assistant to stop answering personal contacts — family, friends, colleagues, suppliers — or to sort who the assistant should answer, typically right after importing their WhatsApp history; also "coupe le bot pour ma femme", "pour qui le bot est-il coupé ?".
---

# Reepli: keep the assistant out of personal conversations

Many businesses run Reepli on the WhatsApp number they already used with the WhatsApp Business app (coexistence). Their customers write to it, but so do their mother, their partner, their employees, their accountant and their suppliers. The assistant must never answer those people. When the operator imports their WhatsApp history, months of such threads arrive at once: that is the moment to sort them.

Switching the assistant **off** for a contact means: it never answers them, never shows them "typing", sends them no reminders, follow-ups or relances, and stays off in conversations they have not started yet. **Nothing is sent to anyone**, the operator can still write to them by hand, and it can be switched back on at any time, here or on the contact's page in the dashboard.

## The tools

| Tool | What it does |
|---|---|
| `review_contacts_for_assistant` | Every contact with the signals to judge: `assistant` (`on`/`off`), `messages_from_customer`, `messages_from_business` (typed by the business on the phone or in the dashboard), `messages_from_assistant`, first and last message, `bookings`, `lead_status`, `lead_source`, and `conversation_id`. Filters `assistant`, `has_messages`; `sort: most_from_business` puts likely personal contacts first. Paged. |
| `get_conversation` | Read a thread when the signals are not enough. |
| `set_contacts_assistant` | `off` (or `on`) for up to 100 `contact_id`s at once. |
| `set_conversation_assistant` | The same for one conversation, from its id (`mode: off`). |
| `find_customer` | Find one person by name or part of their number. |

If `set_contacts_assistant` is missing, this connection cannot change conversations: the operator can allow it in Reepli → Réglages → Intégrations.

## The procedure

1. **Ask what to look for, in one line.** "Qui ne doit pas recevoir de réponses du bot : famille, amis, salariés, fournisseurs, d'autres ?" The operator knows their own people; one sentence from them is worth more than any signal.
2. **Review.** `review_contacts_for_assistant` with `assistant: "on"` and `sort: "most_from_business"`, 100 per page. Go through every page if the base is a few hundred contacts; for more, do the first pages and offer to continue.
3. **Sort into three groups**, never more than the evidence allows:
   - **Probably personal**: the name says it (Maman, Papa, Chéri(e), a first name with a heart or a family word, "Comptable", "Plombier", a company that sells TO the business), or the business wrote most of the messages, the assistant never took part, no booking, and the lead stage never moved.
   - **To check**: mixed signals — a first name only, few messages, the business writing a lot to someone who also booked. Read the thread with `get_conversation` before suggesting anything, and say what you saw in a few words.
   - **Customers**: bookings, a moved lead stage, questions about prices, slots or services, the assistant already answering without the operator stepping in. Leave them alone.
   Never decide from the phone number alone, and never put a contact with a booking in "probably personal" without saying why.
4. **Show the list and get a yes.** Names (and the last digits of the number when two names look alike), grouped, with one short reason each. The operator crosses out what is wrong. Contacts who never wrote (`has_messages: false`, synced from the phone's address book) can be offered as a second batch: the switch works before they ever write.
5. **Switch**: `set_contacts_assistant` with the confirmed `contact_id`s and `assistant: "off"`, in batches of 100.
6. **Report** what was switched off, using `updated` and the names returned, and anything in `not_found`. If `account_assistant_paused` is true, say that the whole assistant is paused anyway. Remind the operator once that they can switch someone back on by asking you or from the contact's page.

## Other requests

- **"Coupe le bot pour Julie"**: `find_customer` → if one match, confirm "Julie Martin, …34 ?" → `set_contacts_assistant(off)`. If several, ask which.
- **"Pour qui le bot est-il coupé ?"**: `review_contacts_for_assistant` with `assistant: "off"`, and list the names.
- **"Remets le bot pour Karim"**: `set_contacts_assistant` with `assistant: "on"`. A conversation the operator is currently handling stays with them until they hand it back (`set_conversation_assistant(mode: assistant)`).
- **The operator wants the assistant silent for a while for everybody**: that is the pause switch in the dashboard, not this.

## Don'ts

- Never switch anyone off without the operator's yes on the list, even if the signal is strong. Being cut off from the assistant means a customer waits for a human.
- Never message the contacts about it: there is nothing to tell them.
- Never paste full phone numbers or message contents into the summary beyond what is needed to recognise a person.
