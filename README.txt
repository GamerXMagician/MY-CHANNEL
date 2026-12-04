1. Visit https://console.cloud.google.com/ and create a project. Enable YouTube Data API v3 and YouTube Analytics API.
2. Create an API key, restrict it to YouTube Data API v3 and your website origin where possible.
3. From this folder run: python -m http.server 8080 --bind 127.0.0.1
4. Open http://localhost:8080 and enter your key and Gamer X Magician's actual @handle or channel ID from Studio.
5. Optional: configure Google OAuth consent and create a Web application OAuth client with authorized JavaScript origin http://localhost:8080. Add your account as a test user if needed. Enter client ID and authorize the correct channel account.
Public stats refresh every five minutes while open. Private stats refresh on authorization or period change. Local snapshots only, no backend. No credentials are persisted. Do not publish a private dashboard without access controls. YouTube counts may be delayed or rounded. Revenue, impressions, CTR and per-video retention are not implemented. This is a local starter, not a hosted service.

Version 2: Five linked HTML pages with shared CSS and JS. Open Settings to connect. The channel ID is prefilled from a previously referenced channel; verify it is Gamer X Magician and change if needed. Your real logo is loaded from the connected channel thumbnail; GX is only a placeholder before connection. Credentials persist in sessionStorage across pages in the same tab; OAuth access tokens remain in page memory. Authorize on the Analytics page. Public refresh works on each open page. Private reports are fetched on authorization or period change.
