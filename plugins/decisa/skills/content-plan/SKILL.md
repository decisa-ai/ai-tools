---
name: content-plan
description: Use this when a user wants to plan or prepare what to post in Decisa — "what do I post this week", "make stories for every day", "organize my videos for Instagram", a content calendar, captions, or turning one subject into stories, a post and ads. Explains folders, themes and pieces, and that the AI prepares while only a person approves and posts. Read decisa-orientation first.
keywords: [content, calendar, stories, post, instagram, caption, conteúdo, calendário, legenda, postar, contenido, publicar]
---

# Content plan — one theme a day, prepared by you, approved by a person

A **folder** is a line of content (a course, a product line). A **theme** is one
subject with a suggested day. Its **pieces** come from it: a sequence of stories,
a post, a video, an ad per audience. Goal and audience are the business's own
choice: teach, sell, answer questions. Ask; do not assume.

## Preconditions

Requires the `campaign_management` capability. No ad account and no Instagram
connection are needed.

## The flow

**1. See what is there.** `get_content_week` shows each day, its pieces and their
state. `list_content_collections` and `get_content_collection` show the folders.

**2. Choose the themes with the user.** `suggest_content_themes` brings subjects
with the fact behind each one. Say where each idea came from. With no data, say
so and ask what customers have been asking. Ideas of your own are welcome when
you say they are yours.

**3. Bring the files.** `create_creative_upload_intent` uploads videos and images,
each with how it was made;
`list_creative_files` finds those already kept.

**4. Create it.** `create_content_collection` if a folder is missing, then
`create_content_theme` with the pieces in posting order. Use
`create_content_piece`, `update_content_piece` and `order_content_pieces` to
adjust, and `update_content_theme` to move the day.

**5. Hand it over.** Everything you create waits for approval. Tell the user to
open Content in Decisa, look, and approve.

**6. After posting.** When the user says it was posted, call
`mark_content_pieces_posted`. Keep the link of where it was published with
`update_content_piece` (`published_url`): Instagram, or the business's own site or
app, such as a full lesson. To reuse a good piece as an ad,
`send_content_piece_to_ads` puts it in an audience; it creates no ad and spends
nothing.

## Guardrails

- **You cannot approve.** No tool does it. Never say a piece is approved because
  the user liked it in the chat.
- **Nothing is published by Decisa.** The day and time are a suggestion, and the
  person posts by hand. Never promise automatic posting.
- **Decisa keeps the material; customers do not watch it there.** The link points to
  where they do. Use only a link the user gave.
- **How posts do is not measured.** Do not claim a post worked.
- **Changing an approved piece** sends it back to approval, except for its day,
  time and link. Say so before changing it.
- **Confirm before** `delete_content_theme`: captions are lost, files stay.
