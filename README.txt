WHATSAPP ORGANIZER - FREE VERSION
=================================

What it is
----------
One page that sorts out your WhatsApp for you:
  - which chats need a reply from you
  - which chats are rides, jobs, family, friends and so on
  - a job board of every job post found in your groups and channels
  - a search box to find any chat quickly

It works with a free Claude account. Your chats stay with you:
the page runs on your own computer and nothing is uploaded anywhere.


What you need
-------------
  1. A free Claude account (claude.ai).
  2. Pluggzy (pluggzy.com), which links your WhatsApp to Claude. You add it
     to Claude as a "custom connector" (steps below). Free Claude accounts
     can add one custom connector.
  3. A web browser (Chrome, Edge, Safari or Firefox).


What it looks like
------------------
See the picture: screenshots/organizer-page.png
(The picture shows made-up sample data, not real chats.)


Set up (about 10 minutes, one time)
-----------------------------------
Step 1 - Download this project
  On this GitHub page, click the green "Code" button, then "Download ZIP".
  Open the ZIP file and drag the "whatsapp-organizer" folder to your
  Desktop or Documents folder.

Step 2 - Open the page
  In that folder, double-click "whatsapp-organizer.html".
  It opens in your browser and shows SAMPLE data, so you can see how it looks.

Step 3 - Connect WhatsApp to Claude
  a. Make a Pluggzy account at pluggzy.com and link your WhatsApp,
     following their steps (you scan a code with your phone, like
     WhatsApp Web).
  b. Add Pluggzy to Claude as a custom connector:
       1. In Claude, go to Settings, then Connectors, then
          "Add custom connector".
       2. Name it:  Pluggzy
          For the remote MCP server URL, paste:  https://pluggzy.com/mcp
       3. Click Connect. Sign in to Pluggzy, pick the WhatsApp account to
          use, and approve the actions Claude may use.
     When it's done, Pluggzy shows in your list of connectors.


Fill it with your own chats (do this whenever you want fresh data)
------------------------------------------------------------------
  1. Open the file "prompts/refresh-prompt.txt" from the folder.
  2. Start a new chat on claude.ai. Copy all of the prompt and paste it in.
     Tip: also attach "whatsapp-organizer.html" to that chat (use the
     paperclip or + button). If you don't, Claude fetches it from GitHub.
  3. Claude reads your chats and puts your data straight into the page.
     You get it back two ways:
       - as a page you can open inside Claude, and
       - as a file to download. Save it, then double-click it to open it
         in your browser.
  4. Done. Nothing else to load or click.

To refresh later, paste the same prompt into a new chat. You get a new
page with fresh data each time.


Backup option (if Claude can't give you the page)
-------------------------------------------------
  1. Ask Claude for two files instead: chats.json and jobs.json, with the
     same fields as the files in the "sample-data" folder.
  2. Open whatsapp-organizer.html, click "Load my data" and pick BOTH files
     (hold Ctrl, or Cmd on a Mac, to select two files).
  3. The page remembers them in this browser until you load new ones or
     click "Show sample data".


Good to know
------------
  - The page does not update by itself. Repeat "Fill it with your own chats"
    whenever you want new data.
  - Your filled-in page (and the backup files) hold your chat names,
    phone numbers and message snippets. Don't share them, and don't upload
    them to GitHub.
  - Claude can't read WhatsApp status updates in the free version. The paid
    version (the "standard" branch of this project) can.
  - Always check a job offer before sending anyone your documents or money.


Want more?
----------
The "standard" branch of this project is for paid Claude plans
(Pro, Max or Ultra). It adds:
  - a dashboard that lives inside Claude and refreshes with one command
  - a live list of your unread chats
  - job posts from your contacts' WhatsApp status updates
To get it, switch to the "standard" branch at the top of this GitHub page.
