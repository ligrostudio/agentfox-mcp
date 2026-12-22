# AgentFox — Privacy Policy

**Effective date:** December 22, 2026

## In short
AgentFox does not collect your data. The developer has no servers: nothing is sent to us, there is
no analytics, no telemetry, no advertising and no tracking, and nothing is sold or shared.
AgentFox works entirely on your computer, between Firefox and an AI agent that **you** install and
connect (for example Claude Code, Codex, Cursor or Gemini CLI).

When you install AgentFox, Firefox says that it handles website content and browsing activity. This
means the content and addresses of the agent's own tabs, which AgentFox passes to the helper and to
your agent on your computer, as described below. None of it reaches the developer.

## How AgentFox works
AgentFox has two parts on your computer: this Firefox extension and a small helper program. The
extension talks to the helper through Firefox's native messaging; your AI agent talks to the helper
on the same computer. The agent gets its own tabs in a separate container, without your cookies and
sign-ins.

## What is handled, and where it goes
- **Content of the agent's tabs.** When your agent asks, AgentFox reads the agent's tabs (text, page
  structure, screenshots, addresses, errors of those pages) and passes this to the helper on your
  computer, and from there to your agent. Your agent may send it to its AI provider under that
  provider's own terms. AgentFox and its developer do not receive it.
- **Your own tabs and sign-ins.** The agent does not get your own tabs, unless you hand one over. It
  uses your sign-in on a site only if you allow that site, and you can take the permission back at any
  time. Actions that matter there (sending forms, uploads, some clicks) ask for your confirmation.
- **A session without questions.** If you start one, for 10 to 60 minutes one chat of your agent may
  use your accounts on any site without asking each time. File uploads still ask. You can end it at
  any moment; it also ends when Firefox restarts.
- **Passwords and payment data.** The agent is instructed never to type them. Values of password
  fields reach the agent as dots and are never written to the action log or to recordings.
- **Your screenshots.** Pictures you take with the screenshot tool are kept inside Firefox for 14 days
  unless you keep them longer; captures from private windows are not kept. A picture you send to your
  agent, or a part of the screen you show it, is saved in the `.agentfox` folder (the last 50) and
  goes to the chat you chose, with the page's address and the text of the part you selected.
- **Look-alike site warnings.** AgentFox compares the addresses of the pages you open with a list of
  well-known sites that is built into the extension. This happens on your computer; the addresses are
  not sent anywhere, and only a warning is written to the action log.
- **Your other extensions and history.** Only if you ask for it and Firefox asks you for the
  permission: the list of your extensions and what they can access is shown to you in the settings,
  and history entries of pages the agent opened can be removed.
- **Video recordings.** Saved only on your computer (in the `.agentfox` folder of your home folder)
  and deleted after 14 days by default unless you keep them. You can change this in the settings.
- **Action log and settings.** Kept inside Firefox (the extension's local storage). The log keeps the
  last 1,000 entries.
- **Usage statistics.** Which tools the agent used and how much text they returned, kept on your
  computer for 30 days for the `stats` command. Never sent anywhere.
- **"On the phone".** When you turn it on, the helper shows the site you chose to devices in your
  local network, protected by a PIN, only while it is on.

## Requests AgentFox makes on its own
None to the developer. When your agent searches the web, AgentFox opens the search page (by default
DuckDuckGo; you can change it in the settings) in the agent's tab, so the search engine receives the
search terms. The page check requests files of the site being checked (for example `robots.txt`).
Links in the setup pages (for example to nodejs.org) open only when you click them.

## Changes to web requests
- In the agent's tabs, AgentFox can ask sites for a chosen language (the `Accept-Language` header)
  when the agent requests it.
- On the multi-screen page that you open yourself, AgentFox shows a site inside its own screens: for
  those frames only, and only while the page is open, it sends the device's User-Agent and removes
  the headers that forbid showing the site inside another page. Nothing changes in other tabs.

## Your control
You can pause all agents from the menu, revoke site permissions in the settings, delete recordings
and screenshots on their page, clear what the agent's browsing left (cookies and site data of its
container), and remove everything by uninstalling the extension and deleting the `.agentfox` folder in
your home folder.

## Contact
Write to ligro.info@gmail.com. If this policy changes, the new version will be published on the
add-on page with a new date.

---
