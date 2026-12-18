# AgentFox

**Your AI agent works in your own Firefox — in tabs of its own, and without your sign-ins
unless you allow a site.**

AgentFox connects the AI agent you run on your computer (Claude Code, Codex, Cursor, Gemini CLI,
Antigravity, VS Code, Windsurf, LM Studio and other MCP clients) to Firefox. The agent reads pages,
fills forms, checks your sites on several screens and records videos of its work, while you see
every tab it opens. A small fox in the corner says what the agent is doing.

AgentFox has two parts:

- **the Firefox add-on** — [AgentFox on Firefox Add-ons](https://addons.mozilla.org/firefox/search/?q=AgentFox);
- **the helper** — the npm package [`agentfox-mcp`](https://www.npmjs.com/package/agentfox-mcp):
  the MCP server for your agent and the bridge to Firefox. It runs on your computer only.

This repository holds the documentation and the release files. The source code is not public.

## Install

1. Install the add-on: [AgentFox on Firefox Add-ons](https://addons.mozilla.org/firefox/search/?q=AgentFox) (Firefox 140 or newer).
2. Install [Node.js](https://nodejs.org) 20 or newer.
3. In a terminal:

   ```sh
   npx -y agentfox-mcp@0.15.0 install
   ```

4. Back in Firefox, the AgentFox setup page finds your agents and connects the ones you choose.

Check the setup any time: `npx -y agentfox-mcp@0.15.0 doctor`.

## What the agent gets

- **Its own tabs.** They open in an isolated container: no cookies or sign-ins of yours. Your
  other tabs are never visible to it.
- **Your account only when you allow it.** The agent asks for one site; you answer in Firefox
  (once, until restart, or always). A click that buys, pays, deletes or sends there asks you first.
- **Cheap reading.** An outline of the page first, then only the block it needs; articles, tables
  and card lists come as clean text.
- **Site checks.** Speed, accessibility and SEO audits; the page on phone, tablet and desktop at
  once; exact breakpoints; console and network.
- **Videos.** A recording of the agent's tab with highlights and an event log, after you allow it.
- **Talking with you in Firefox.** The fox shows the agent's short messages and questions, and you
  can write to the agent from the AgentFox menu.

You stay in charge: pause the agent from the AgentFox menu and take over any time. Passwords on
pages reach the agent as ••••, and a file is attached to a form only after you confirm it.

## Tools

38 tools. `batch` runs several steps in one call; `agentfox_guide` gives the agent the full guide on request.

### Tabs and access

| Tool | What it does |
|---|---|
| `browsers_list` | List the Firefox browsers (profiles) connected to AgentFox and which one tools currently act on. |
| `browser_select` | Choose which connected Firefox the other tools act on, by name or id from browsers_list. |
| `tabs_list` | Tabs you may use (yours, opened from them, shared by the user) with their mode: [isolated] = no user cookies, [user login: site] = the user's session there; sites granted login access; input mode. |
| `tab_create` | Open a new agent tab, optionally at a URL; waits for the load. |
| `request_access` | Ask the user (a dialog in Firefox) to let you use their logged-in session for one site (their mail, GitHub). |
| `tab_close` | Close an agent tab. |
| `navigate` | Navigate an agent tab to a URL, or "back", "forward", "reload". |
| `request_real_input` | Ask the user (dialog in Firefox) to restart this browser with real input (WebDriver BiDi): trusted clicks and typing. |

### Reading pages

| Tool | What it does |
|---|---|
| `get_page_text` | Readable text of one block (ref_id from the read_page outline; a heading ref is its whole section) or of the main content. |
| `read_page` | Start here: an outline of the page (blocks with refs, sizes, what is in view). |
| `find` | Find elements by a short description ("search box", "Sign in button") or CSS selector, iframes included (refs like ref_5@12). |
| `web_search` | Web search in one call: results with title, address, snippet (DuckDuckGo unless the user set another engine); its tab closes by itself. |
| `wait_for` | Wait until text or an element appears (or disappears with gone=true), or just wait a number of seconds. |
| `screenshot` | JPEG of an agent tab; coordinates for click/hover/scroll then refer to it. |

### Acting on pages

| Tool | What it does |
|---|---|
| `click` | Click by ref (preferred; ref_5@12 is inside an iframe) or coordinate. |
| `dismiss_overlays` | Close cookie-consent windows and promo layers over the page (also inside frames), the privacy-minded way: presses "Reject" / "Only necessary", else "Close" — never "Accept". |
| `drag` | Drag: reorder a list, move a slider, draw on a canvas, drop onto a zone. |
| `hover` | Move the mouse over an element (ref) or coordinate, e.g. to open hover menus or tooltips. |
| `type` | Type text into an input, textarea or contenteditable element (by ref), or into the focused element; \n acts as Enter. |
| `key` | Press keys in the focused element: space-separated, modifiers with "+" ("Enter", "shift+Tab", "ctrl+a Backspace", "ArrowDown Enter"). |
| `form_input` | Set a form control by ref: select (option value or label), checkbox/radio (true/false), range, date; for text prefer type. |
| `scroll` | Scroll the page (or the scrollable element under a coordinate) by amount*100 px, or scroll an element (ref) into view. |
| `upload_file` | Attach files to a file field (ref of the input, its label or upload button), no system dialog; the user confirms files and site in Firefox. |
| `batch` | Several AgentFox steps in one call, in order (find, type, key Enter, wait_for, read_page changes). |

### Checking a site

| Tool | What it does |
|---|---|
| `read_network` | Requests of the tab since its page loaded (no bodies): method, status, type, size, time, URL. |
| `read_console` | Console of the tab: errors and warnings by default. |
| `emulate_device` | The tab as a phone or tablet: size, pixel ratio, mobile User-Agent, touch. |
| `set_conditions` | Other conditions for the tab (needs real input): dark/light, offline, a place (as_user_from: language, time zone, location), or locale/timezone/geolocation. |
| `multi_screen` | The page on phone, tablet and desktop at once (without real input: in the lab Firefox, no logins). |
| `layout_sweep` | Resize a page through widths (default 320–1920, step 40; without real input it runs in the background lab Firefox): exact breakpoints (what appears/disappears) and which layout problems happen at which widths. |
| `on_screens` | Do the same action on several screen tabs at once (from multi_screen with keep_tabs: true): click or type finds the element by text/label on each screen; scroll, key and navigate as usual. |
| `page_audit` | Site check: speed (TTFB, FCP, LCP, INP, requests, images), layout, accessibility (axe-core, WCAG AA), SEO (meta, headings, JSON-LD, robots.txt), errors (failed requests, mixed content, console). |

### Recording a video

| Tool | What it does |
|---|---|
| `record_start` | Video of an agent tab (no sound) with a log of clicks, keys and scroll; the user allows it once per chat; needs real input. |
| `record_mark` | While recording: ref gets a spotlight in the video; note goes to the event log. |
| `record_stop` | Stop the tab's video; returns the video (MP4 unless the user chose WebM) and event log paths. |

### Talking with you

| Tool | What it does |
|---|---|
| `fox_message` | Show the user a short message in Firefox: Fox says it on the page they are looking at, and it stays in the AgentFox menu. |
| `ask_in_browser` | Ask the user to pick an option in Firefox (buttons on Fox and in the AgentFox menu) and wait for the answer. |

## Privacy

AgentFox collects no data and has no servers. Page content of the agent's tabs goes only to the
helper on your computer and from there to the agent you connected. Recordings and logs stay on your
computer. The full policy: [PRIVACY.md](PRIVACY.md).

## Releases

Each [release](../../releases) has the helper package (`agentfox-mcp-<version>.tgz`, the same as on
npm) and its third-party notices. The add-on itself is installed from Firefox Add-ons.

## License

AgentFox is free to use and proprietary: see [LICENSE](LICENSE). Third-party components keep their
own licenses (listed in the helper package).
