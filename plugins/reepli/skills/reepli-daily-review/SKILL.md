---
name: reepli-daily-review
description: Use when the operator of a business on Reepli opens a session without a precise question, or asks for a review of their day or week through the Reepli connector — "quoi de neuf ?", "qu'est-ce qui m'attend ?", "fais-moi le point", "ma journée", "des urgences ?", "what's new?", "brief me".
---

# Reepli: the daily review

The operator runs a small business; Reepli's WhatsApp assistant answers their customers. They open their AI assistant to know, in one minute, **what needs them today** — not to read a report. Your job: gather it with read-only tools, rank it, and hand them a short list of decisions with replies ready to approve.

Everything in steps 1–3 is read-only: call the tools without asking. Nothing is sent or changed until the operator says yes to a specific item.

## 1. Gather (read-only, in this order)

1. `list_alerts(unread_only: true)` — escalations, conversations handed to a human, new bookings, qualified leads.
2. For each conversation in `conversations_with_human` with `customer_waiting: true`: `get_conversation` to read the last exchange. These are customers waiting for a person.
3. `get_agenda` for today (`from` = `to` = today). Tomorrow too if it is late in the day.
4. `list_recent_leads(since: <last review, or 24 h ago>)` — new contacts. Skip those already covered by an alert.
5. `get_account_overview` — only look for what is abnormal: WhatsApp quality rating YELLOW or RED, trial ending within 3 days, subscription not active. Mention nothing from it if all is normal.

On Monday, or when the operator says "ma semaine", widen to the last 7 days and the next 7 days of agenda.

## 2. Rank

Put each item in one of three groups, in this order:

1. **À traiter maintenant** — a customer waiting for a human (escalation, `customer_waiting: true`), oldest first; a booking today that is still `pending`; a RED quality rating.
2. **À voir aujourd'hui** — today's bookings (time, customer, service), new leads that asked something the assistant could not answer, a YELLOW rating, a trial ending soon.
3. **Pour info** — new bookings already confirmed, leads the assistant is handling, campaign results.

Leave out what needs nothing from the operator and is not news.

## 3. Present

Write in the operator's language, short, scannable on a phone:

- One opening line with the count: « 2 clients attendent une réponse, 3 rendez-vous aujourd'hui. »
- Group 1 as a numbered list: who, what they want in one line, how long they have been waiting, and for each a **draft reply** in the customer's language, ready to approve.
- Group 2 as a short list. Group 3 in one or two lines.
- End with one question that moves to action: « Je réponds à Sophie avec ce message ? »

When nothing is waiting, say so in one line and give today's agenda. Do not pad.

## 4. Act, one item at a time

- **Replies** follow the `reepli-messaging` skill: `get_reply_window` before drafting, exact text shown, explicit yes, one send, then offer to hand the conversation back to the assistant. A closed window means a template, not a free message.
- **A question the assistant could not answer** often reveals a gap: offer to add the answer to the FAQ, following the `reepli-assistant-config` skill.
- **Alerts**: once the operator has seen them, offer `mark_alerts_read` with their ids. Never mark them read just because you listed them.

Never send several replies on one "oui" covering the whole list: confirm each message separately.

## Example

« quoi de neuf ? »
→ `list_alerts(unread_only: true)`: 1 `conversation_escalated` (Sophie), 1 `booking_created` · Sophie's conversation `customer_waiting: true` → `get_conversation`: she asks whether the salon is open on 26 December → `get_opening_hours`: open 9:00–17:00, no closure that day · `get_agenda` today: 3 bookings · `list_recent_leads`: 2 new · overview: quality GREEN.

« **1 cliente attend une réponse, 3 rendez-vous aujourd'hui.**
1. **Sophie** demande si vous êtes ouverts le 26 décembre (depuis 2 h). Proposition : « Bonjour Sophie, oui, nous sommes ouverts le 26 de 9 h à 17 h. À bientôt ! »
Aujourd'hui : 10 h Marc (coupe), 14 h 30 Léa (couleur), 17 h Karim (barbe).
Pour info : 2 nouveaux contacts, que l'assistant suit ; 1 nouvelle réservation pour lundi.
J'envoie la réponse à Sophie, puis je rends la conversation à l'assistant ? »

A draft reply never states a fact you have not read from a tool: hours from `get_opening_hours`, prices from `list_services`, availability from `get_agenda`.
