# Reepli plugin for Claude

Work with your [Reepli](https://reepli.ai) WhatsApp assistant from Claude.

## Get started

Add Reepli from the Claude directory. The first time a Reepli tool runs, Claude opens Reepli's sign-in page; sign in with your Reepli account and click **Autoriser**. Step-by-step guide: https://help.reepli.ai/plugins/claude

## What's inside

- **Connector**: the Reepli MCP server at `https://api.reepli.ai/mcp`. Sign in with your Reepli account (OAuth) the first time you use it.
- **Skill** `reepli-daily-review`: the answer to "quoi de neuf ?" — alerts, customers waiting for a person, today's bookings and new leads, ranked by urgency, with replies drafted for you to approve one by one.
- **Skill** `reepli-messaging`: how to look things up, follow alerts, and reply to a customer — text, approved WhatsApp template, action link or file — safely: the window check, the customer's language, an explicit confirmation before every send, and handing the conversation back to the assistant afterwards.
- **Skill** `reepli-personal-contacts`: keep the assistant out of private conversations — after importing your WhatsApp history, go through your contacts, spot family, friends, colleagues and suppliers, and switch the assistant off for them once you have approved the list.
- **Skill** `reepli-assistant-config`: how to change what the assistant knows — FAQ, instructions, services, opening hours, closures, action links — in the business's main language and within the dashboard's limits.

## Tools

Read-only (never change anything): `get_account_overview`, `list_alerts`, `find_customer`, `get_customer_file`, `list_customers`, `review_contacts_for_assistant`, `list_recent_leads`, `list_recent_conversations`, `get_conversation`, `read_attachment`, `get_agenda`, `get_booking`, `get_recent_activity`, `get_assistant_config`, `list_services`, `get_faq`, `get_opening_hours`, `list_scenarios`, `list_links`, `list_templates`, `get_reply_window`.

Change the Reepli account (nothing sent to customers; annotated `destructiveHint`, so Claude asks before each call): `set_conversation_assistant`, `set_contacts_assistant`, `set_conversation_status`, `mark_alerts_read`, `add_faq_entry`, `update_faq_entry`, `remove_faq_entry`, `add_assistant_rule`, `remove_assistant_rule`, `edit_assistant_instructions`, `set_service`, `remove_service`, `set_opening_hours`, `add_time_off`, `create_link`, `update_link`. Configuration text must be in the business's main language and within the dashboard's limits.

Send (write to a customer, ask for confirmation): `send_message`, `send_template`, `send_link`, `send_media`. On by default; the business owner can switch **"Envoi de messages aux clients"** off for the connection in Reepli → Réglages → Intégrations. Free text, links and files only within 24 h of the customer's last message; after that, an approved template in the customer's language.

## Requirements

A Reepli account — the free trial included — with a WhatsApp number connected. Signing in is the only step.

## Data and privacy

- **Where data goes:** the plugin talks to one service only, the Reepli MCP server at `https://api.reepli.ai/mcp`, over HTTPS. It contains no scripts and makes no other network calls.
- **What it reads:** your Reepli account's data — customers (names, phone numbers, notes), conversations and messages, bookings, alerts and the assistant's configuration — scoped to the account you signed in with.
- **What it changes:** the assistant's configuration and conversation states when you ask, and messages it sends to your customers on WhatsApp after your confirmation.
- **What it stores:** nothing. The plugin keeps no data of its own; Reepli keeps your account data as described in its privacy policy.
- **Revoking access:** disconnect Reepli in Claude, or remove the connection in Reepli → Réglages → Intégrations.

Reepli privacy policy: https://www.reepli.ai/legal/privacy/

## Support

support@reepli.ai
