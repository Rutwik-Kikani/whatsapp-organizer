---
name: whatsapp-organizer-refresh-light
description: Low-usage refresh of the user's WhatsApp Organizer dashboard. Only updates what changed since the last snapshot, and optionally reads contacts' status updates via WhatsApp Desktop.
---

# Refresh the WhatsApp Organizer dashboard (light)

Use this when the user runs /whatsapp-organizer-refresh-light or asks for a light or low-usage refresh of their WhatsApp Organizer. It only updates a dashboard that already exists. To create one, or to rebuild it from scratch, use the full skill `whatsapp-organizer-refresh` instead.

You need:
- The user's WhatsApp connector (for example Pluggzy). Its tools include `list_chats` and `get_messages`.
- The Artifact tools.
- The Data artifact type (shown as "Data"; available on paid plans).

## Keep each run light

- **Only update the data.**
  - A normal refresh changes only the two data files.
  - Don't read the Data type's instructions (`describe_type` and its reference files) and don't touch the page.
  - Read those instructions only if the user asks for a change to the page or its layout.
- **Start from what's already on the board.**
  - Read the current `chats.json` and `jobs.json` with `read_asset`. The asset id is in `datasets/chats` and `datasets/jobs` (draft path first, then the dashboard's own).
  - Note their "Snapshot" time.
  - Update those rows instead of rebuilding from scratch.
- **Only look at what's new since the snapshot.**
  - Only call `get_messages` on chats whose last activity is after the snapshot.
  - Stop paging a chat once messages are older than the snapshot.
- **Use small calls.**
  - Always pass `images: false` to `get_messages`.
  - Don't fetch attachments.
  - Don't re-read a chat you've already read in this run.
- **Write short.**
  - Use a short patch script rather than retyping all rows.
  - Read `check` once after writing, and only fix something if it failed.
  - Keep the final report to a few lines.

## Step 0 - Find the dashboard

1. List the user's artifacts with the query "WhatsApp Organizer".
2. If one exists, use it. Write to whatever `writeTo` its view context names; if none is named, write to `drafts/shared`.
3. If none exists, stop. Tell the user to run `/whatsapp-organizer-refresh` once first to create the dashboard.

## Step 1 - Go through the chats and channels

1. Call `list_chats` (provider `whatsapp`, limit 50, `fresh: true`), and keep paging only while chats are still newer than the snapshot. Usually one or two pages are enough.
2. Also call `list_chats` with `unread: true` once, for channels (ids ending `@newsletter`) and fresh unread counts.
3. Update unread counts, last activity and last message for chats already on the board. Sort only chats that are new to the board into one category: Rides & Transport, Jobs & Recruiting, Accommodation, Community, Family, Friends & Contacts, Work, Services, Personal, Alerts & Promos, Unsaved / unknown.
   - Unnamed numbers whose last message is ride talk ("Address", "Available", "pickup", a small fare) go under Rides.
   - Stock-tip groups, phishing-style alerts and "missions" messages go under Alerts & Promos, with a note saying they are possible scams.
   - Mark channels with type "Channel".
4. For each new or changed chat that needs the user, add a short `action`: a reply owed, a follow-up, a candidate or job lead, or a likely scam. Clear an `action` when the user has since replied or read it.
5. Read the recent messages (`get_messages`) of the job sources that have new activity since the snapshot, and pull out every new job post.
   - Job groups and job channels: read 30-100 messages, stopping early once messages are older than the snapshot.
   - Ride groups that also carry job posts: cap at 50-60 messages. Most of their messages are ride requests, so reading more finds few extra jobs.
   - Job sources are chats whose name or messages are mostly job posts. On a refresh, reuse the sources the job board already lists.
   - Merge duplicates (same role, location and contact).
   - Skip delivery-account resellers, assignment-help ads and sellers of documents.
   - Mark offers with unusual pay claims with "Verify before applying".

## Step 2 - Ask about status updates

Ask with AskUserQuestion: "Do you also want me to read your contacts' status updates for job posts? I'll use WhatsApp on your computer, and those contacts will see you viewed their statuses." Options: "Yes, read statuses" / "No, chats and channels only".

### On yes - read statuses with computer use

This needs the Claude desktop app with computer use turned on. Load the `computer-use` skill first.

1. Request access to WhatsApp.
   - On Windows, also request `msedgewebview2.exe`, because WhatsApp draws its window through it.
2. Open WhatsApp.
   - If the window is blank, wait about 10 seconds and open it again.
   - If it is still blank after 3 tries, tell the user and fall back to the "no" path.
3. Maximize the window and click the Status icon in the left rail.
4. Go through the status list:
   - Open the job-looking contacts first: staffing agencies, recruiters, and anyone whose status posts appeared on the job board before.
   - Step through all of a contact's statuses with the right-hand arrow in the viewer (hover it first).
   - Record role, location, pay, shift, requirements, contact and posted time (convert "Today" / "Yesterday" to dates in UTC).
   - Skip non-job posts.
   - Check the "Hidden" section too, then collapse it again.
5. Release the computer-use lock.
6. After Step 3 is done, delete every screenshot this run saved, so no images of the user's WhatsApp are kept:
   - Run `find /tmp/claude-tool-results -name 'mcp-remote-devices-blob-*' -delete`.
   - Also delete any screenshot you saved yourself.
   - Confirm with a count that none are left, and tell the user.

### On no

Keep the status-update job rows already on the board only if they are less than 24 hours old; otherwise drop them. Tell the user that status jobs weren't refreshed.

## Step 3 - Update the dashboard

1. Patch the current two JSON files with a short Python script (load them, change only the rows that changed, add new rows, save). Keep each as `{rows, meta}`. Put the script's own text in `meta` as code, plus a new "Snapshot" line with the date and time.
   - `chats.json` rows: `chat, type (Group/Direct/Channel), category, phone, unread, last_activity (ISO UTC), last_message (short), note, action`.
   - `jobs.json` rows: `role, location, region, pay, pay_per_hour (number or null, parsed from "$X/hr"), shift, requirements, contact, link (https or null), group (source name), source_type (Group/Channel/Status), posted (ISO UTC)`.
2. Upload both with `upload_asset`.
3. Write `datasets/chats` and `datasets/jobs` (under the draft path, if there is one) with `set`:
   - Keep `title`, `description` and `fixed: true`.
   - Point `source` at the new file `url`.
   - Set `updated: {at, by: "Claude"}`.
4. Leave the live "Unread chats (live)" query as it is.
5. Read `check` once. Only if it says `failed`, read `runs` and fix it.

## Step 4 - Report back

Tell the user, briefly:
- How many chats and job posts the board has now.
- What changed: new jobs by source, new action items, possible scams.
- Whether status updates were included, and if so, that the screenshots were deleted.
- If you wrote to a draft: the page publishes it by itself when the turn ends if it is open; otherwise they press Publish.
