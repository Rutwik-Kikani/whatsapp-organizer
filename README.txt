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
  2. A WhatsApp connector added to Claude. We use Pluggzy (pluggzy.com),
     which links your WhatsApp to Claude. Free Claude accounts can add one
     connector like this.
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
  b. In Claude, open Settings, then Connectors, and add the Pluggzy
     connector. Sign in when it asks.


Fill it with your own chats (do this whenever you want fresh data)
------------------------------------------------------------------
  1. Open the file "prompts/refresh-prompt.txt" from the folder.
  2. Copy all of it and paste it into a new chat on claude.ai.
  3. Claude reads your chats and gives you two files:
     chats.json and jobs.json. Download both.
  4. Go back to the Organizer page in your browser and click
     "Load my data". Pick BOTH files (hold Ctrl, or Cmd on a Mac,
     to select two files).
  5. Done. The page remembers your data in this browser until you load
     new files or click "Show sample data".

Tip: keep the two files in the same folder as the page, so they are easy
to find next time.


Good to know
------------
  - The page does not update by itself. Repeat "Fill it with your own chats"
    whenever you want new data.
  - Your two files hold your chat names, phone numbers and message snippets.
    Don't share them, and don't upload them to GitHub.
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
