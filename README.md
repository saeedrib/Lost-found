# Africa Lost & Found

A mobile-first lost-and-found community for people across Africa.

## Current setup
- Static website: `index.html`
- Backend: Supabase project connected to the existing database.
- Authentication: phone number + password (no SMS OTP flow is built into the interface).
- Reports: lost/found items, moderation queue, filters, optional photos.
- Messaging: private conversations between report owners and interested members.
- Storage: Supabase `item-photos` bucket.

## Deploy free with Cloudflare Pages
1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application** → **Pages** → **Connect to Git**.
3. Select `saeedrib/Lost-found`.
4. Framework preset: **None**.
5. Build command: leave blank.
6. Build output directory: `/`.
7. Deploy. The site entry point is `index.html`.

Every commit to the GitHub `main` branch can trigger a new deployment.

## Important Supabase authentication setting
The website uses Supabase phone + password authentication. If you want users to sign in without SMS verification, phone confirmations must be disabled in Supabase Auth settings. This means a phone number is not proof of ownership. Consider adding phone verification before enabling sensitive account actions.

## Safety
- Public item reports must be moderated before appearing.
- Phone numbers and exact home addresses are not shown on public listings.
- Users should arrange safe handovers in public places and verify ownership before returning items.
- Never put a Supabase service-role key in frontend code. The browser uses only the publishable key.

## Current scope
This is the first connected web-app version. Before public launch, test signup/login, report creation, image upload, moderation, messaging and recovery flows with separate test accounts. Multilingual UI, admin console, matching alerts and Android packaging are planned follow-up work.
