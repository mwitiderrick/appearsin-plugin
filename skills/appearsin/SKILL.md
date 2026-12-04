---
name: appearsin
description: Check and improve how AI assistants talk about the user's brand with the AppearsIn connector. Use when the user asks about their AI visibility score, which questions ChatGPT, Perplexity, Gemini or Google AI Overviews answer with or without their brand, what AI answers get wrong about them, their AI readiness audit, AI crawler visits to their site, "best X" lists to get on, web mentions, or their Reddit reply drafts.
---

# AppearsIn: AI visibility from Claude

The AppearsIn connector works on the user's AppearsIn workspace (appearsin.com). It tracks buyer questions, asks
AI engines those questions on a schedule, and stores the answers, the pages they cite and the brands they name.

## Start with the project

- `list_projects` gives the user's projects (one per product or site). Most tools take `project`; when there is
  only one, use it. When there are several and the user has not said which, ask.
- `get_account` gives the plan. If a tool answers 402, the plan has ended or the add-on is missing: tell the user
  what to buy in the app. Never try to pay from Claude.

## Visibility and questions

- `get_score` is the headline number: the percent of tracked questions whose latest answers name the brand. It is
  null before the first check; say so rather than calling it zero.
- `list_questions` gives each question with its country and estimated monthly AI searches (`sort=volume` for the
  biggest first). Lead with the questions that are searched most and do not name the brand.
- `list_question_suggestions` gives searches from Google Search Console that are not tracked yet. Adding questions
  happens in the app.
- Countries: `list_countries`, then `set_question_country` or `set_default_country`. A change applies from the
  next scheduled check; tell the user nothing runs now.
- Daily checks: `get_daily_checks`, then `set_question_daily`. Choosing a question is free inside the packs
  already bought.

## Accuracy

- `list_wrong_claims` lists claims in AI answers that conflict with the brand facts, with the cited pages that are
  the likely source. Suggest fixing the source page, not just dismissing the claim.
- `dismiss_claim` / `restore_claim` only when the user says a claim is in fact right.
- `get_brand_facts` / `set_brand_facts`: `set_brand_facts` replaces the whole list, so read it first, change it,
  and show the user the full new list before saving.

## Readiness, crawlers, lists and mentions

- `get_readiness` reads the latest audit. `run_readiness_audit` starts a new one (free, up to two minutes, at most
  every 10 minutes); then read `get_readiness` again. Present failing checks first, each with its fix.
- `get_crawler_visits` shows AI crawlers on the site. If nothing is connected, tell the user to connect Cloudflare
  or the ingest URL in the app.
- `list_lists_to_get_on` gives list articles AI answers cite; the ones without the brand but with competitors are the
  best targets. `set_list_status` is a label only; it contacts no one.
- `list_mentions` gives web mentions found by the weekly scan.

## Reddit drafts

- `list_threads` (status `open` for new ones) and `get_thread` show drafts with their thread.
- Show the user the draft text before any change. `approve_thread` queues a draft and the user's AppearsIn browser
  extension then posts it publicly from their Reddit account: call it only after the user approves that exact text.
  `unqueue_thread` takes it back before it posts.
- `skip_thread` passes on a draft. `copy_thread` marks it posted by hand and returns the text and link for the user
  to paste themselves.

## Answering

Give numbers with their date and engine. Say when data is missing or not checked yet instead of guessing. For how
AppearsIn works, point to https://appearsin.com/docs/.
