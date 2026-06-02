# Study Notes

## Next.js debugger setup

- create `.vscode/launch.json` with content:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}"
    },
    {
      "name": "Next.js: debug full stack",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev",
      "serverReadyAction": {
        "action": "debugWithChrome",
        "killOnServerStop": true,
        "pattern": "- Local:\\s+(https?://localhost:\\d+)",
        "uriFormat": "%s"
      }
    }
  ]
}
```

## Project Setup

- Create project on supabase.com
- Setup database schema
- Init Next.js app `npx create-next-app@latest --ts --use-npm supabase-nextjs`
- Install supabase-js `cd supabase-nextjs` and `npm install @supabase/supabase-js`
- Copy supabase url and key from supabase.com->project->connect to .env.local
- Install Supabase Server-Side Auth package `npm install @supabase/ssr`
- Create Supabase Client Component Client (CCC) and Server Component Client (SCC) utilities in `lib/supabase/[client.ts, server.ts]`
- Create Next.js proxy to be able to refresh auth tokens from Server Components.
  - create `proxy.ts` and `lib/supabase/proxy.ts`
- Create login form page `app/login/page.tsx`
- Create login/signup functions in `app/login/actions.ts` to hook up the form
- Create error page `app/error/page.tsx`
- Change Email template to support server-side authntication flow
  - Go to the [Auth templates](https://supabase.com/dashboard/project/_/auth/templates) page in your dashboard.
  - Select the Confirm signup template
  - Change `{{ .ConfirmationURL }}` to `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email`.
- Setup Custom SMTP for override email rate limit
  - Create a free account on Resend and verify your custom domain.
  - Generate an API key.
  - In your Supabase Dashboard, navigate to Authentication > SMTP Provider.
  - Fill in the required SMTP connection details provided in the Resend Supabase Integration Docs:
    0. Sender email address: onboarding@resend.dev
    1. SMTP Host: smtp.resend.com
    2. Port: 465 (or 587)SMTP
    3. Username: resend
    4. SMTP Password: Your Resend API key
- Create confirmation endpoint in `app/auth/confirm/route.ts`
- Create User Account Form `app/account/account-form.tsx`
- Create Account page `app/account/page.tsx`
- Create Sign out route handler in `app/auth/signout/route.ts`
- Create profile photo uplod widget in `app/account/avatar.tsx`
- Run `npm run dev` and go to `localhost:3000/login`
- After entering email and password you'll receive a confirmation email

- Debug `over_email_send_rate_limit` server error on "sign up" action
