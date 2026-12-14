# Ava-Atten Paws Rescue

A small full-stack starter website: responsive public site, Express API, JSON persistence, adoption interest form, contact form, and a password-protected admin dashboard for managing dog profiles and stories.

## Run locally
1. Install Node.js (18+ recommended).
2. In this folder, run `npm install`.
3. Set an admin password before starting: `ADMIN_PASSWORD='your-long-password' npm start` (PowerShell: `$env:ADMIN_PASSWORD='your-long-password'; npm start`).
4. Open http://localhost:3000 and the admin page at http://localhost:3000/admin.html.

The default password is `change-this-password` if no environment variable is set. **Do not deploy with this default.**

## Important before publishing
- Configure a strong password and HTTPS; this starter admin uses in-memory session tokens and is intended as a starter project, not a hardened production system.
- Donation buttons currently open email to arrange contributions. Integrate an official payment provider account to accept payments online.
- Replace stock image URLs with photos you own or have permission to use.
- Add your verified rescue location, legal/organization details and social media URLs.
- Stories and dogs are stored in `data/db.json`; story API supports publishing, while this initial admin interface focuses on dog management and new story submissions.
