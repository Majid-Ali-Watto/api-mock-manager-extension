# Store listing

Copy for the Chrome Web Store, Microsoft Edge Add-ons, Firefox Add-ons (AMO) and
Opera Add-ons. Upload `api-mock-manager-v<version>.zip` from the GitHub release
(or `npm run package`); the same ZIP works in all of them.

## Name

API Mock Manager

## Summary (max 132 characters)

Mock fetch, XHR, WebSocket and EventSource responses per site, record real APIs, and switch response scenarios.

## Category

- Chrome Web Store, Edge Add-ons, Opera: Developer Tools
- AMO: Web Development

## Description

Build and test your frontend before the backend is ready.

API Mock Manager answers your page's API calls with responses you define, right
in the browser. No proxy, no local server, no code changes.

What you can mock:
• fetch, XMLHttpRequest, sendBeacon, EventSource and WebSocket
• Any status code with JSON, text, HTML, XML or event-stream bodies
• Delays, network errors, timeouts and requests that never respond

Match exactly the requests you want:
• Full URLs, relative paths, wildcards, path params (/users/:id) and regex
• Required query params and request-body matching
• Limit each collection to the sites you choose

Work faster:
• Record real responses from a tab and turn them into mocks
• Keep several variants per API (success, not found, error) and switch a whole
  collection between them
• Dynamic placeholders such as {{params.id}}, {{now}} and {{uuid}}
• Request log and hit counts show what was mocked
• Import and export collections as JSON to share with your team
• Alt+Shift+M turns all mocks on or off

Private by design: mocks stay in your browser. No account, no analytics, no
servers.

Requests made inside Web Workers and Service Workers are not intercepted.

Open source (MIT): https://github.com/Majid-Ali-Watto/api-mock-manager-extension

## Single purpose (Chrome Web Store)

Replaces API responses in web pages with mock responses the user defines, for
frontend development and testing.

## Permission justification

- `storage`: remembers the global on/off switch and which tab is being recorded.
- Host access (content scripts on `<all_urls>`): developers mock APIs on any site
  they work on (localhost, staging, production), so the sites can't be known in
  advance. The scripts must run at `document_start` to replace `fetch`,
  `XMLHttpRequest` and the other request APIs before the page uses them. Requests
  without a matching mock go to the real server unchanged. Responses are saved
  only while the user records a tab, and only on the device.

## Data usage (Chrome Web Store privacy tab)

- Nothing is sent off the device. If the form asks about data handled locally,
  "Website content" applies (responses the user chooses to record).
- Certify: not sold to third parties; not used or transferred for purposes
  unrelated to the single purpose; not used for creditworthiness or lending.
- Remote code: no.
- Privacy policy URL:
  https://majid-ali-watto.github.io/api-mock-manager-extension/privacy.html

## Firefox (AMO)

- Add-on ID: `api-mock-manager@majidev.netlify.app` (in `manifest.json`). Never
  change it after the first upload.
- Data collection: none (declared in `manifest.json`).
- Source code: required, because the build is minified. Upload the release's
  "Source code (zip)", or `git archive -o source.zip v<version>`.
- Notes for the reviewer: "Built with Vite. Node.js 24: `npm ci`, then
  `npm run build:prod`. The output is in `dist/`."
- `web-ext lint` reports two expected warnings: `background.service_worker`
  (Firefox uses `background.scripts`) and an `innerHTML` assignment (Vue's
  runtime; search highlighting escapes its input first).

## Opera

Opera asks for readable code: give the GitHub repository link and the same build
steps in the notes for the moderator.

## Images

- Icon: `public/icon128.png`.
- Small promo tile (Chrome Web Store, 440×280): `store/promo-440x280.png`.
- Screenshots (1280×800), in order: `store/screenshots/1-collections.png`,
  `2-edit-mock.png`, `3-variants.png`, `4-request-log.png`.
