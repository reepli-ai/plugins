---
name: reepli-assistant-config
description: Use when the operator of a business on Reepli asks to change what their WhatsApp assistant knows or does through the Reepli connector — add or fix a FAQ answer, an instruction, a service or price, the opening hours, a closure or holiday, or an action link (booking, sign-up, payment page).
---

# Reepli: change what the assistant knows, safely

The Reepli assistant answers the business's customers on WhatsApp from a configuration the operator owns: the FAQ, standing instructions ("consignes"), the catalogue of services, the opening hours, and the action links it can send as a button. These tools change that configuration. **Nothing is sent to any customer**, but from the next message on the assistant says what you wrote, to every customer. Treat a change like a change to the shop window.

## The tools

| Read first | Then change |
|---|---|
| `get_assistant_config` — identity, **`business.language`**, practical info, `assistant.rules` | `add_assistant_rule`, `remove_assistant_rule` |
| `get_assistant_config` → `assistant.free_instructions` (the free "Instructions" text) | `edit_assistant_instructions` — one passage at a time: `find` (copied exactly, present once) + `replace_with` (`""` deletes), or `append` |
| `get_faq` | `add_faq_entry`, `update_faq_entry`, `remove_faq_entry` |
| `list_services` | `set_service` (creates, or updates the one with the same name), `remove_service` |
| `get_opening_hours` | `set_opening_hours`, `add_time_off` |
| `list_links` | `create_link`, `update_link` |

If the change tools are missing from your list, this connection has no configuration access: the operator can grant it in Reepli → Réglages → Intégrations.

## The procedure, every time

1. **Read the current state** with the matching read tool. Never add a FAQ entry that already exists in other words, never create a second "Coupe femme".
2. **Write in the business's main language** — `business.language` from `get_assistant_config` — whatever language the operator is talking to you in. The assistant translates the configuration for each customer, so it is written once. If the operator dictates in another language, translate it. Text that clearly reads as another language is refused (`wrong_language`); pass `allow_other_language: true` only when the operator confirms it is intended (a brand name, a bilingual business).
3. **Stay within the limits** (the dashboard's own; a write past them is refused, never cut):
   - FAQ: 30 entries; question ≤ 300 characters, answer ≤ 1 000.
   - Instructions: 40 rules, ≤ 400 characters each, one idea per rule. Free instructions: 2 000 characters in all.
   - Services: 60; description ≤ 160 characters — one line of what is included.
   - Links: 10; https only; custom button text ≤ 20 characters.
   Short is better anyway: everything here is read by the assistant before every reply.
4. **Show the operator the exact change** — the new text, or "before → after" for an update or a removal — and get a yes. The app's own confirmation prompt on the tool is a second safety net, not a replacement.
5. **Call once, then report** what changed. `update_*` and `remove_*` return the previous text: keep it in your reply so the operator can ask you to put it back.

## What goes where

- **A fact a customer may ask about** (parking, payment methods, "do you do beards?") → FAQ. Short, factual answers: the assistant rephrases them.
- **How the assistant should behave** ("always offer a consultation before quoting a colour", "never promise a same-day slot") → an instruction (`add_assistant_rule`). Not facts, not prices.
- **The free instructions** are an older, longer text the operator may already have (objectives, tone…). Edit it when the operator asks you to change something that is written there (remove an address, fix a sentence): quote the passage before and after. Prefer a rule or the FAQ for anything new. If `find` is refused as absent or ambiguous, re-read the text and copy a longer, exact passage.
- **A price, a duration, what a service includes** → `set_service`, never the FAQ — a price written in two places ends up wrong in one. `price_mode: "from"` for a starting price. On an update, give only what changes.
- **Regular hours** → `set_opening_hours` with both `hours` (the sentence the assistant quotes) and `week` (the grid bookings use; list the OPEN days, a missing day is closed). **A closure, holidays, a bank holiday** → `add_time_off`, not new hours. It does not cancel bookings already taken in that period: check `get_agenda` and tell the operator.
- **A page the assistant should be able to send** (online booking, sign-up, payment, catalogue) → `create_link` with `when`, one sentence saying when the assistant should offer it ("when a customer wants to book outside opening hours"). Empty `when` = the assistant never offers it by itself; only `send_link` sends it. To stop a link, `update_link(enabled: false)` — deleting is done in the dashboard, because past clicks refer to it.

## Errors and what to say

| Error | Meaning | What to do |
|---|---|---|
| `wrong_language` | The text is not in `business.language` | Translate it; or, if the operator confirms it is intended, `allow_other_language: true` |
| `text_not_found`, `text_ambiguous` | The passage is not in the free instructions, or is there twice | Re-read `assistant.free_instructions`, copy a longer exact passage |
| `limit_exceeded`, `faq_limit_reached`, `rules_limit_reached` | Too long, or the list is full | Shorten; or propose what to remove first |
| `faq_entry_not_found`, `rule_not_found`, `service_not_found` | No exact match | Re-read with the read tool and use the text exactly as listed |
| `invalid_link` | Bad URL (not https), name or button too long, 10 links already | Fix the field it names |
| `invalid_week` | Hours grid inconsistent (close before open, lunch outside the day) | Fix the grid and show it again |

## Examples

**"Ajoute dans la FAQ qu'on a un parking gratuit devant."** (business language `fr`)
`get_faq` → nothing about parking → show « Q : Y a-t-il un parking ? — R : Oui, un parking gratuit se trouve juste devant le salon. » → yes → `add_faq_entry`.

**"Our haircut is 50 now, not 45."** (operator writes in English, business language `fr`)
`list_services` → "Coupe femme", fixed 45 € → "Coupe femme: 45 € → 50 €?" → yes → `set_service(name: "Coupe femme", price_amount: 50)` — kind, duration and description are kept.

**"On est fermés du 24 au 26 décembre."**
`add_time_off(start_date: "2026-12-24", end_date: "2026-12-26", reason: "Noël")` after confirmation → `get_agenda` for those days → "2 rendez-vous sont déjà pris le 24 : je vous les liste pour que vous préveniez ces clients ?"
