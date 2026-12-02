WHATSAPP ORGANIZER - STANDARD VERSION (paid Claude plans)
========================================================

What it is
----------
A dashboard inside Claude that sorts out your WhatsApp for you:
  - which chats need a reply from you
  - which chats are rides, jobs, family, friends and so on
  - a job board of every job post found in your groups, channels
    and your contacts' status updates
  - a live list of your unread chats, fresh every time you open it
  - a search box to find any chat quickly

You keep it up to date by typing one command to Claude:
  /whatsapp-organizer-refresh-light   (everyday, uses little of your plan)
  /whatsapp-organizer-refresh         (full rebuild, now and then)

This branch also includes everything from the free version
(the page you can open in your browser), in case you need it.


What it looks like
------------------
Pictures are in the "screenshots" folder (made-up sample data, not real chats):
  - dashboard-overview.png    : the top of the dashboard - numbers, chats that
                                need you, and your live unread chats
  - dashboard-categories.png  : your chats grouped by category
  - dashboard-job-board.png   : the job board with filters and a pay chart
  - dashboard-directory.png   : the searchable list of every chat
  - organizer-page.png        : the simple browser page (free version)


What you need
-------------
  1. A paid Claude plan: Pro, Max or Ultra.
  2. Pluggzy (pluggzy.com), which links your WhatsApp to Claude. You add it
     to Claude as a "custom connector" (steps below).
  3. Only for reading status updates: the Claude desktop app on your
     Windows or Mac computer, and WhatsApp Desktop installed and signed in.


PART 1 - Basic set up (about 10 minutes, one time)
--------------------------------------------------
Step 1 - Download this project
  On this GitHub page, make sure the branch button at the top says
  "standard". Click the green "Code" button, then "Download ZIP".
  Open the ZIP and drag the folder to your Desktop or Documents.

Step 2 - Connect WhatsApp to Claude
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


PART 2 - Extra set up for paid plans
------------------------------------
Step 3 - Add the two refresh skills to Claude
  In the folder you downloaded there are two skill files. Don't unzip them.
    - whatsapp-organizer-refresh.zip        : builds the dashboard the first
                                              time, and does full rebuilds
    - whatsapp-organizer-refresh-light.zip  : quick everyday refresh that only
                                              looks at what's new, so it uses
                                              much less of your Claude plan
  a. In Claude, open Settings, then Capabilities (or Skills).
  b. Click "Upload skill" and pick "whatsapp-organizer-refresh.zip".
  c. Do the same again for "whatsapp-organizer-refresh-light.zip".
  d. Make sure both skills are switched on.

Step 4 - Create your dashboard
  a. Start a new chat in Claude.
  b. Type:  /whatsapp-organizer-refresh   and press Enter.
  c. Claude reads your chats and channels, then asks whether to read your
     contacts' status updates too. For the first time, "No" is fine.
  d. Claude builds your dashboard and opens it. You'll also find it later
     in the Artifacts section of Claude, named "WhatsApp Organizer".

Step 5 (optional) - Let Claude read status updates
  Status updates are the 24-hour posts in WhatsApp's "Updates" tab.
  Job agents often post jobs there.
  a. Install the Claude desktop app from claude.com/download and sign in.
  b. In the Claude desktop app, open Settings and turn on
     "Computer use".
  c. Make sure WhatsApp Desktop is installed and signed in on the same
     computer.
  d. Next time you run /whatsapp-organizer-refresh, answer "Yes" when
     Claude asks about status updates.
  e. Claude asks your permission to use WhatsApp. Click Allow. On
     Windows it also asks for "Msedgewebview2". Allow that too, as
     WhatsApp needs it to show its window.
  f. Leave your computer alone while Claude works (a few minutes).
     If the WhatsApp window looks blank, wait. Claude retries by itself.


Everyday use
------------
  - Open the dashboard any time: Claude, then Artifacts, then
    "WhatsApp Organizer". The "Unread right now" list is always live.
  - To refresh everything else, type  /whatsapp-organizer-refresh-light
    in any Claude chat. It only looks at what's new since last time, so
    it's quick and uses little of your plan.
  - Now and then (say once a week), or if the board looks off, type
    /whatsapp-organizer-refresh  for a full rebuild.
  - Saying "No" to status updates also saves usage. Say "Yes" only when you
    want that day's status jobs.
  - If Claude says the changes are in a draft, press "Publish" at the top
    of the dashboard.


Good to know
------------
  - Your dashboard shows your chat names, phone numbers and message
    snippets. Only share it with people you trust.
  - When Claude reads status updates, those contacts will see that you
    viewed their status. Claude deletes its screenshots when it's done.
  - Status posts disappear after 24 hours, so act quickly on those jobs.
  - Claude marks offers that look like scams. Always check a job offer
    before sending anyone your documents or money.
  - Pluggzy is a separate service run by another company. Read their
    terms before linking your WhatsApp.


If something goes wrong
-----------------------
  - "Connect WhatsApp" shows on the dashboard: in Claude's Settings, then
    Connectors, check that Pluggzy is there and connected. If not, add it
    again with the URL https://pluggzy.com/mcp (see Step 2).
  - A command doesn't work: check both skills are uploaded and switched on
    (Settings, then Capabilities).
  - The light refresh says there's no dashboard: run
    /whatsapp-organizer-refresh once first to create it.
  - Claude can't use your computer: make sure you're in the Claude desktop
    app and that "Computer use" is on in its Settings.
