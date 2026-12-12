# GameZone: email + Google sign-in setup

This package adds a Supabase authentication interface to the GameZone prototype. It supports email/password and Google OAuth once you connect your own Supabase project.

## 1. Create a free Supabase project
1. Visit https://supabase.com/ and create an account/project.
2. In Project Settings -> API, copy the Project URL and anon/public key.
3. Open `index.html` and replace:
   - `PASTE_YOUR_SUPABASE_PROJECT_URL_HERE`
   - `PASTE_YOUR_SUPABASE_ANON_PUBLIC_KEY_HERE`
4. Never use the `service_role` key in browser code.

## 2. Create the database
1. In Supabase, open SQL Editor.
2. Paste and run all of `supabase-schema.sql`.
3. This creates user profiles, row-level security policies, a signup trigger, and a basic server-side game coin reward function.

## 3. Enable email/password
1. In Authentication -> Providers, enable Email.
2. Configure the site URL and allowed redirect URLs for your eventual website address.
3. For production, configure SMTP so confirmation emails reliably reach users. Supabase's default email service may be limited.

## 4. Enable Google sign-in
1. In Supabase Authentication -> Providers -> Google, enable Google.
2. Create a Google OAuth client in Google Cloud Console.
3. Add the authorized redirect URI shown by Supabase to your Google OAuth client.
4. Put the Google client ID and client secret into the Supabase Google provider settings.
5. Add your deployed GameZone URL to Supabase's allowed redirect URLs.

## 5. Test locally
Because OAuth redirects work best on an HTTP origin, run the site through a local static server rather than opening `index.html` as a `file://` URL. For example, use VS Code Live Server or another local web server.

## Important current limitations
- The login form is wired to Supabase after you add your project URL/key.
- The current client-side coin wallet and preview leaderboard are still local prototype features. They are not yet synced to the Supabase profile table.
- The SQL includes a server-side `claim_game_coins` function with a simple 60-second per-game cooldown. This is only a basic abuse barrier, not robust proof that a player truly completed a game. Before a public competitive launch, add stronger server-side game validation, rate limiting, moderation, and monitoring.
- Do not promise cash value, cash-out, or transferable value for virtual coins.
- The ad placeholders are not live ads. Add ads only after approval by an ad provider and after publishing appropriate privacy disclosures.
