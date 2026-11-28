# Portfolio
Edit public/config.js to change branding, social links, Discord invite, project links, biography and public Lavalink connection details. Only publish a password there if it is intentionally public. For live Lavalink v4 status, set LAVALINK_URL (HTTP or HTTPS base URL, not websocket URL) and LAVALINK_PASSWORD as server environment variables. The status API never returns the server password. Run npm start and open http://localhost:3000. Upload the extracted files to GitHub and create a Render Node web service using npm install and npm start, or use render.yaml as a Blueprint. Missing links and node settings are intentionally unconfigured. No external dependencies.

Node host: ashburn5.kerit.in, port 9011. Confirm TLS with your provider before setting LAVALINK_URL to http://ashburn5.kerit.in:9011 or https://ashburn5.kerit.in:9011. Set LAVALINK_PASSWORD in Render; do not commit private credentials. Public password is intentionally unpublished pending confirmation.

V6: HTML pages are generated and prebuilt. Deploy as Node Web Service; set LAVALINK_PASSWORD in Render. No browser JavaScript is required for page navigation or artwork. /api/node reports live connection diagnostics.

V7: Upload ALL files, including public HTML pages. Artwork is embedded in HTML and does not require image requests. Run node generate.js after config edits (or use npm run build).
