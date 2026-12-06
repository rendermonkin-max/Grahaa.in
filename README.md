# Vastu Analyzer: Vercel + Supabase + Claude

Upload a floor plan, choose where north is, and get a structured room-by-room Vastu report.

- **Frontend** (Vercel): a small Vite site. Upload, north picker, report view, recent reports.
- **Backend** (Supabase): email and phone sign-in with one-time codes, private image storage, a database table with row-level security, and the Edge Function `analyze-vastu`.
- **AI** (Anthropic Claude Sonnet): reads the plan and returns the rooms and their positions.

## How it works

```
Browser ──1. sign in with an email or SMS code──▶ Supabase Auth
   │──2. upload image──────────▶ Storage bucket "floor-plans" (private, own folder only)
   │──3. { path, north, width, height } ──▶ Edge Function analyze-vastu
                                              │ checks the user, input and daily limit
                                              │ downloads the image, sends it to Claude
                                              │ Claude returns rooms + positions (forced tool call)
                                              │ code works out zones, scores, remedies (rules.ts)
                                              │ saves the report in table vastu_analyses
   ◀──4. { id, report } ───────────────────────┘
```

**Why Claude only reads the plan.** Claude extracts the rooms and where they are. The compass zones, scores and remedies are worked out in plain code (`geometry.ts`, `rules.ts`, `report.ts`). The same plan and north direction therefore always give the same score, and your Vastu expert can review and edit the rules in one file.

## Project layout

```
index.html, src/            frontend (main.js, auth.js, authUi.js, api.js, render.js, imageUtils.js, styles.css)
public/                     logo and favicon
vercel.json                 build settings and security headers
.env.example                the two frontend variables
supabase/
  config.toml               function and auth settings
  templates/                email templates that show the sign-in code
  migrations/…_init.sql     table, row-level security, private storage bucket and policies
  .env.example              secrets for local function testing
  functions/
    _shared/cors.ts
    analyze-vastu/
      index.ts              entry point
      handler.ts            auth, validation, limits, flow
      claude.ts, prompt.ts  the Claude call, instructions and tool schema
      sanitize.ts           cleans the model output
      geometry.ts           north + position -> compass zone
      rules.ts              Vastu rules and remedies (edit this)
      report.ts             builds the final report
      store.ts, types.ts    database/storage access and types
      *_test.ts             34 tests
```

## What you need

A Supabase account, a Vercel account, a GitHub account, an Anthropic API key (console.anthropic.com), Node 18+ and the Supabase CLI (`npm i -g supabase` or `npx supabase`).

## Step 1: Supabase

1. Create a project. From **Project Settings > API** copy the project URL, the project ref (the part before `.supabase.co`) and the anon or publishable key.
2. Turn on sign-in as described in **Step 1b** below.
3. In this folder run:
   ```bash
   supabase login
   supabase link --project-ref YOUR-PROJECT-REF
   supabase db push                      # creates the table, policies and storage bucket
   ```
4. Set the secrets (they stay on the server):
   ```bash
   supabase secrets set ANTHROPIC_API_KEY=sk-ant-... \
     ANTHROPIC_MODEL=claude-sonnet-5-5 \
     ALLOWED_ORIGINS=https://YOUR-APP.vercel.app \
     DAILY_LIMIT=5
   ```
5. Deploy the function:
   ```bash
   supabase functions deploy analyze-vastu
   ```

## Step 1b: Turn on sign-in (email and phone)

People sign in with a one-time code, with no password. The function accepts only accounts whose email address or phone number has been confirmed with a code, so guests cannot reach the AI. Do the email part first; the phone part is optional.

**Email**
1. **Authentication > Sign In / Providers**: make sure **Email** is enabled and keep email confirmation on.
2. **Use your own email sender for real visitors.** Supabase's built-in sender is only for trying things out: it is limited to your team's addresses and heavily rate limited. In **Authentication > Emails > SMTP Settings** connect a sender such as Resend, Brevo, SendGrid or Amazon SES.
3. **Show the code in the emails.** In **Authentication > Emails > Templates**, paste the files from `supabase/templates/` into **Magic Link** (returning people) and **Confirm sign up** (new people). Each must contain `{{ .Token }}`, which is the code.
4. **Authentication > URL Configuration**: set **Site URL** to your Vercel address and add it, plus `http://localhost:5173`, to **Redirect URLs**.

**Phone (optional)**
1. **Authentication > Sign In / Providers > Phone**: enable it, choose an SMS provider (Twilio, MessageBird, Vonage or Textlocal) and enter its credentials.
2. For India, providers normally require you to register your sender name and message template (called DLT registration) before messages are delivered. Ask your provider, and plan for the wait. Email works without it.
3. To test without sending real SMS, add a test phone number and fixed code in the same settings.
4. Every SMS costs money, so switch on CAPTCHA and the rate limits under **Authentication > Attack Protection** and **Rate Limits**, or bots can run up your bill.
5. To offer email only, delete the Phone tab button in `index.html`.

Codes are 6 digits by default, and the page accepts 6 to 8 digits in case you change that. Codes can be requested again after 60 seconds.

## Step 2: Vercel

1. Push this folder to a GitHub repository (`.env` files are ignored by `.gitignore`).
2. In Vercel choose **Add New > Project**, import the repository. The settings in `vercel.json` are picked up.
3. Add two **Environment Variables**: `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (see `.env.example`). Deploy.
4. If your final address differs from the one you used in `ALLOWED_ORIGINS` (for example you add a custom domain), run `supabase secrets set ALLOWED_ORIGINS=https://a.com,https://www.a.com` again.

## Settings

| Where | Name | Meaning |
|---|---|---|
| Vercel | `VITE_SUPABASE_URL` | Your Supabase project URL |
| Vercel | `VITE_SUPABASE_ANON_KEY` | Anon or publishable key (safe in the browser) |
| Supabase secret | `ANTHROPIC_API_KEY` | Your Claude API key. Never put it in the frontend |
| Supabase secret | `ANTHROPIC_MODEL` | Default `claude-sonnet-5-5`. Check Anthropic's model list and change it here when needed |
| Supabase secret | `ALLOWED_ORIGINS` | Comma-separated website addresses allowed to call the function |
| Supabase secret | `DAILY_LIMIT` | Analyses per user per 24 hours (default 5, `0` turns the limit off) |

## Check it works

1. Open your Vercel address and sign in with your email (or phone). You should receive a code within a minute.
2. Choose a floor plan image, pick the north direction, press **Analyse my plan**. You should see a score, the rooms numbered on your plan, and a card for each room.
3. In Supabase, open **Table Editor > vastu_analyses**: the row has `status = complete`, and `input_tokens` and `output_tokens` show the usage.

If something fails:
- No code arrives by email: check the SMTP settings, the spam folder, and that the two templates contain `{{ .Token }}`. The built-in sender only reaches your team's addresses.
- No code arrives by SMS: the phone provider is not set up, or (in India) DLT registration is not finished. Try email.
- *"Please sign in with your email or phone number"*: the person's session was a guest or unconfirmed one. Signing in again fixes it.
- A CORS error in the browser: `ALLOWED_ORIGINS` does not match the address you opened.
- *"The service is not set up yet"*: the `ANTHROPIC_API_KEY` secret is missing.
- Upload fails with a row-level security message: `supabase db push` was not run.
- Images or requests blocked: if you use a custom Supabase domain, add it to the `img-src` and `connect-src` lines in `vercel.json`.
- Function logs: Supabase dashboard > Edge Functions > analyze-vastu > Logs. Every error reply carries a `request_id` you can search for.

## Security notes

- The Claude key and the service-role key are used only inside the Edge Function.
- The function rejects requests unless the user confirmed an email address or phone number, validates every input, and accepts only images stored in the caller's own folder.
- Users can read and delete only their own rows and images. Only the function can create or change reports, so reports cannot be faked.
- Images are private and shown through short-lived signed links.
- `vercel.json` sets a strict content security policy and other security headers.
- **Limit to know about:** a determined person can still sign up with many email addresses, so `DAILY_LIMIT` slows casual use but is not a wall. Switch on CAPTCHA, set a monthly spend limit in your Anthropic account, and add payment before you promote the site widely.
- Decide how long to keep images. A commented-out scheduled delete is at the end of the migration.

## Cost

Each analysis makes one Claude request that includes the image. Check Anthropic's current pricing, watch `input_tokens` and `output_tokens` in the table, and use `DAILY_LIMIT` and your account spend limit to cap cost.

## Customise

- **Vastu rules and remedies:** edit `supabase/functions/analyze-vastu/rules.ts`. The default rules follow commonly cited guidance and **must be reviewed by your Vastu expert** before you rely on them.
- **What Claude reads:** `prompt.ts` (instructions and the tool schema).
- **Look and feel:** `src/styles.css`.
- After changing the function, run `npm run test:functions`, then `supabase functions deploy analyze-vastu`.

## Run locally

```bash
npm install
cp .env.example .env.local            # fill in your Supabase URL and key
npm run dev                           # http://localhost:5173
npm run test:functions                # needs Deno
```
To test the function locally too: `supabase start`, copy `supabase/.env.example` to `supabase/.env` and fill it in, run `supabase functions serve --env-file supabase/.env`, and point `VITE_SUPABASE_URL` at the local API URL that `supabase start` prints.

## Known limits and next steps

- AI can misread a plan. The report shows numbered rooms on your image so a person can check them, and low-confidence rooms are marked "Not rated".
- The result depends on the north direction the user picks. A plan with a clear north arrow helps when the user is unsure.
- Only one floor is read per plan. PDF plans are not accepted yet.
- Payments, a room-editing step and translations are not included.
