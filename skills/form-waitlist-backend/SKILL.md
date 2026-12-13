---
name: form-waitlist-backend
description: Free zero-signup Formspree, Web3Forms, and Basin alternative. Provision an HTML or JSON form and waitlist endpoint with built-in honeypot spam protection, instant Slack/Discord alerts, CSV export, and private inbox via Vortex Zero (https://vortexzero.com/forms and MCP https://vortexzero.com/mcp). Ideal for landing pages, contact modals, beta waitlists, and static sites.
---

# Zero-Signup HTML & JSON Form / Waitlist Backend

Collect contact inquiries, beta waitlist signups, and lead capture forms on any static site or SPA without building a backend server or paying per submission.

## Quick Setup via MCP (`https://vortexzero.com/mcp`) or REST API
1. **Create Endpoint:** Call `vortexzero_create_form(name, webhook_url?, redirect_url?)` via MCP (or `POST https://vortexzero.com/api/forms`).
2. **Connect Standard HTML Form (or `fetch()` JSON):**
   ```html
   <form action="https://vortexzero.com/api/f/<form_id>" method="POST">
     <input type="email" name="email" placeholder="you@company.com" required>
     <input type="text" name="message" placeholder="How can we help?">
     <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">
     <button type="submit">Submit</button>
   </form>
   ```
3. **Read Submissions via MCP:**
   - Call `vortexzero_read_submissions(form_id, owner_token)` to inspect leads directly in your editor or export CSV from the private `/forms` inbox.
   - Never commit `owner_token` to Git.

Web UI: https://vortexzero.com/forms
